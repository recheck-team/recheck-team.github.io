# 리체크 계정 삭제 안내

<div id="deletion-result" hidden style="border:1px solid #d0d7de;border-radius:8px;padding:12px 16px;margin:16px 0;background:#f6f8fa">
<p id="deletion-result-title" style="font-weight:700;margin:0 0 6px"></p>
<p id="deletion-result-body" style="margin:0"></p>
</div>
<script>
(function () {
  var messages = {
    deleted: ["계정을 지웠습니다", "리체크 계정과 서버에 있던 정보를 지웠고, 카카오나 네이버와 리체크의 연결도 끊었습니다. 정해진 기간 동안 남는 정보는 아래 「지우는 정보와 남는 정보」에서 볼 수 있습니다."],
    not_found: ["지울 계정을 찾지 못했습니다", "로그인한 계정으로 가입한 리체크 계정이 없습니다. 이미 지웠거나 다른 계정으로 가입했을 수 있습니다. 가입할 때 쓴 카카오나 네이버 계정으로 다시 로그인해 주세요."],
    failed: ["계정을 지우지 못했습니다", "잠시 뒤 다시 시도해 주세요. 계속 되지 않으면 recheck.help@gmail.com으로 문의해 주세요. 받은 날부터 10일 안에 답합니다."],
    cancelled: ["계정을 지우지 않았습니다", "로그인을 마치지 않아 아무것도 지우지 않았습니다. 계정을 지우려면 아래에서 다시 로그인해 주세요."]
  };
  var result = new URLSearchParams(window.location.search).get("result");
  if (!result || !Object.prototype.hasOwnProperty.call(messages, result)) return;
  document.getElementById("deletion-result-title").textContent = messages[result][0];
  document.getElementById("deletion-result-body").textContent = messages[result][1];
  var box = document.getElementById("deletion-result");
  box.hidden = false;
  box.setAttribute("role", "status");
})();
</script>


리체크(Google Play 개발자 계정: 소솔빈(Solbeen So), 운영자: 이근원) 계정과 서버에 있는 정보를 지우는 방법을 안내합니다.

## 앱이 휴대폰에 있을 때

앱의 「마이페이지」에서 「계정 삭제」를 누릅니다.

- 서버의 정보와 이 휴대폰에 있는 리체크 기록을 함께 지웁니다.
- 지운 뒤에는 시작 화면으로 돌아갑니다.

## 앱을 이미 지웠을 때

가입할 때 쓴 카카오나 네이버 계정으로 아래에서 로그인해 주세요. 로그인으로 본인임을 확인하면 바로 계정을 지우고, 카카오나 네이버와 리체크의 연결도 끊습니다.

- [카카오로 로그인해 계정 삭제](https://15-165-213-13.sslip.io/api/v1/web-deletion/kakao)
- [네이버로 로그인해 계정 삭제](https://15-165-213-13.sslip.io/api/v1/web-deletion/naver)

로그인이 되지 않으면 recheck.help@gmail.com으로 문의해 주세요. 받은 날부터 10일 안에 답합니다.

## 지우는 정보와 남는 정보

**바로 지우는 정보**

- 계정 정보(카카오 또는 네이버 회원번호를 되돌릴 수 없게 바꾼 값)
- 로그인 정보
- 약관 동의 기록
- 거래 확인 결과와 설명 문장

**정해진 기간 동안 남는 정보**

- 계정과 잇지 않은 운영 기록: 서버가 받은 때부터 180일 뒤 지웁니다. 계정과 이어지지 않아 특정 이용자의 기록으로 찾을 수 없습니다.
- 탈퇴 확인 번호: 7일 뒤 지웁니다.
- 서버 백업: 지운 정보도 백업에는 최대 14일 남았다가 백업과 함께 지워집니다.

**휴대폰에 있는 기록**

거래 기록, 받은 내용에서 읽은 값, 문의 기록은 서버에 없고 이용자 휴대폰에만 있습니다. 앱 안에서 「계정 삭제」를 하거나 앱을 지우면 휴대폰에서 함께 지워집니다. 이 페이지에서 탈퇴해도 휴대폰의 기록은 지울 수 없습니다.

## 더 알아보기

- 개인정보 처리방침: https://recheck-team.github.io/privacy/
- 문의: recheck.help@gmail.com
