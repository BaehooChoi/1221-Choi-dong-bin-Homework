# 미니 스크럼 보드 (261221 퀘스트 웹사이트 만들기)

학원생·모바일 워커를 위한 쉬운 스크럼 보드. 이메일로 가입·로그인하면
내 카드만 보이는 3칸 보드(할 일 / 하는 중 / 끝났어요)를 쓸 수 있고,
카드를 꾹 눌러 손으로 끌어 옮길 수 있습니다.

- 배포 주소: https://elegant-brigadeiros-43f544.netlify.app
- 구성: `index.html` 한 파일 (HTML/CSS/JS) + Supabase (로그인·DB)
- DB: Supabase `scrum_cards` 테이블, RLS로 본인 카드만 조회·수정 가능
- 배포: Netlify Drop

## 실행 방법
`index.html`을 브라우저로 열거나 배포 주소로 접속해 회원가입 후 로그인.
