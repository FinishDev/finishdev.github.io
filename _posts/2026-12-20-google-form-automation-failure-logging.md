---
layout: post
title: "구글 폼 접수 자동화: 실패했을 때 바로 알 수 있게 만들기"
tags: [apps-script, google-sheets, automation, logging]
---

자동화는 잘 돌아갈 때보다 **멈췄을 때 그걸 누가, 언제 알게 되느냐**가 문제입니다.

그래서 구글 폼 접수 자동화 예제를 만들면서 실행 로그와 실패 알림을 함께 넣었습니다. 이 글에서는 무엇을 만들었는지, 실패를 어떻게 드러나게 했는지, 실제 코드와 한계까지 정리합니다.

## 결과: 무엇이 자동으로 돌아가나

가상의 소규모 공방이 예약·신청을 받는 상황을 가정한 예제입니다. 실제 고객 프로젝트는 아닙니다.

1. 신청자가 구글 폼을 제출하면
2. 시트 대장에 접수번호와 함께 한 줄이 기록되고
3. 신청자에게 자동으로 회신 메일이 가고
4. 매일 아침 기한이 다가온 건을 모아 담당자에게 메일 1통이 갑니다.

**Apps Script만** 썼습니다. 서버나 유료 도구는 쓰지 않았습니다.

그리고 위의 모든 작업은 성공하든 실패하든 **"실행 로그" 시트에 한 줄씩 기록**됩니다. 실패하면 담당자에게 알림 메일도 갑니다.

## 방법: 모든 작업을 `runJob_` 하나로 감싼다

자동화가 실행되는 길은 여러 가지입니다. 폼 제출, 예약 실행(매일 아침), 시트의 버튼, 메뉴가 있습니다. 이 네 가지가 **모두 `runJob_(작업 이름, 실행 방식, 실제 할 일)`을 거치도록** 만들었습니다.

`runJob_`이 하는 일은 세 가지입니다.

**1. 결과와 상관없이 로그를 남긴다**

"실행 로그" 시트에 다음 항목을 한 줄로 기록합니다.

| 항목 | 예시 의미 |
|---|---|
| 실행 시각 | 언제 돌았나 |
| 작업 | 어떤 작업인가 (예: 기한 임박 알림) |
| 실행 방식 | 폼 제출 / 예약 / 버튼 / 메뉴 |
| 결과 | 성공 / 실패 |
| 처리 건수 | 몇 건을 처리했나 |
| 걸린 시간 | 초 단위 |
| 남은 메일 한도 | 오늘 더 보낼 수 있는 양 |
| 메시지 | 오류 내용이나 참고 문구 |

**2. 실패하면 담당자에게 메일을 보낸다**

메일에는 작업 이름, 시각, 오류, 그리고 해야 할 일 3단계를 적습니다.

**3. 할 일이 없던 날도 기록한다**

알릴 건이 하나도 없는 날에도 "0건, 알릴 건 없음"으로 로그가 남습니다. 이게 생각보다 중요합니다. 로그가 비어 있으면 **"할 일이 없었다"인지 "아예 안 돌았다"인지** 구분할 수 없기 때문입니다. 매일 한 줄씩 쌓이면 빠진 날이 바로 보입니다.

## 코드

아래는 줄인 코드입니다. 실제 코드는 저장소의 `src/RunLog.gs`에 있습니다.

```javascript
function runJob_(job, runBy, work) {
  var started = new Date();
  var result = '성공', count = 0, message = '', failure = null;
  try {
    var out = work() || {};
    count = out.count || 0;
    message = out.message || '';
  } catch (err) {
    failure = err;
    result = '실패';
    message = String(err && err.message || err);
  }
  var quota = '';
  try { quota = MailApp.getRemainingDailyQuota(); } catch (ignored) { /* 조회 실패는 빈칸으로 */ }
  if (failure) {
    var mailed = notifyFailure_(job, runBy, started, failure);
    if (!mailed) message += ' / 실패 알림 메일도 보내지 못함';
  }
  appendLog_([started, job, runBy, result, count, (new Date() - started) / 1000, quota, message]);
  return !failure;
}
```

코드를 처음 보는 분을 위해 흐름만 풀어 보면 이렇습니다.

- `work()`가 실제 할 일입니다. 처리 건수(`count`)와 메시지(`message`)를 돌려주면 그대로 로그에 적힙니다.
- `try … catch`로 감싸서, 중간에 오류가 나도 스크립트가 그냥 멈추지 않고 `'실패'`로 기록되게 합니다.
- `MailApp.getRemainingDailyQuota()`로 오늘 남은 메일 한도를 함께 적습니다.
- 실패했는데 알림 메일까지 못 보냈다면, 그 사실도 메시지에 덧붙입니다.
- 마지막에 성공·실패와 관계없이 `appendLog_`로 로그 한 줄을 남깁니다.

쓰는 쪽은 한 줄이면 됩니다.

```javascript
function dailyReminder() {
  runJob_('기한 임박 알림', '예약', remindDue_);
}
```

새 작업을 추가할 때도 `runJob_`으로 감싸기만 하면 로그와 실패 알림이 자동으로 따라옵니다.

## 한계와 주의할 점

**실패 알림도 결국 메일이다**

메일 한도를 다 쓴 날에는 실패 알림도 보내지 못합니다. 그때도 로그에는 "실패 알림 메일도 보내지 못함"이 남습니다. 그래서 알림만 믿지 말고 **주 1회는 실행 로그 시트를 직접 확인**하기를 권합니다.

<figure><img src="https://finishdev.github.io/assets/images/2026-12-20-duck-empty-mailbox-480.jpg" alt="텅 빈 우편함 앞에 굳어 있는 지친 표정의 오리"><figcaption>실패했다는 메일을 기다리는 중. 그 메일도 실패했다.</figcaption></figure>

**메일 한도**

- 일반 Gmail 계정: 하루 받는 사람 100명
- Google Workspace: 하루 받는 사람 1,500명

2026년 12월 기준 구글 공개 값이고, 바뀔 수 있습니다. [공식 한도표](https://developers.google.com/apps-script/guides/services/quotas)에서 확인할 수 있습니다.

**동시 접수**

두 건이 동시에 들어와도 접수번호가 겹치지 않도록 `LockService`로 잠급니다.

**실제 계정에서 해 보고 고친 것**

`appendRow`로 행을 추가하면 날짜 칸 서식이 지역 기본값으로 덮어써졌습니다. 그래서 행을 추가한 뒤 서식을 다시 지정하도록 고쳤습니다.

## 정리

- 폼 제출 → 시트 기록 → 자동 회신 → 매일 아침 기한 알림을 **Apps Script만으로** 만들었습니다.
- 모든 실행을 `runJob_` 하나로 감싸서 **성공·실패·0건 모두 로그에 남깁니다.**
- 실패하면 담당자에게 메일이 가고, 메일조차 못 보낸 경우도 로그로 확인할 수 있습니다.
- 메일 한도라는 한계가 있으니 **주 1회 로그 확인**을 함께 하는 것이 좋습니다.

자동화는 "돌아간다"보다 **"멈추면 바로 안다"**가 더 중요하다고 생각합니다.

예제 코드와 시트 사본 만들기 링크는 [저장소 README](https://github.com/FinishDev/sheets-form-automation-example)에 있습니다.

구글 시트·폼·Gmail 업무 자동화가 필요하시면 [Fiverr 서비스](https://www.fiverr.com/finishdev/automate-google-sheets-with-apps-script-gmail-and-forms)에서 문의해 주세요.