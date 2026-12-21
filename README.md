# 미니 스크럼 보드 — 261221 퀘스트 웹사이트 만들기

학원생·모바일 워커를 위한 쉬운 스크럼 보드입니다. 이메일로 가입·로그인하면
내 카드만 보이는 3칸 보드(할 일 / 하는 중 / 끝났어요)를 쓸 수 있고,
카드를 꾹 눌러 손으로 끌어 옮길 수 있습니다.

- 배포 주소: https://elegant-brigadeiros-43f544.netlify.app
- 저장소: https://github.com/BaehooChoi/1221-Choi-dong-bin-Homework
- 구성: `index.html` 한 파일 + Supabase (로그인·DB, RLS로 본인 카드만 접근)
- 배포: Netlify Drop → 계정 연결(claim) → Public 전환

## 실행 방법
배포 주소로 접속해 회원가입(이메일 확인) 후 로그인합니다.

## 오늘 한 일 (2026-12-21)
1. PRD로 범위 자르기 (Must / Won't)
2. 학원생 기준 화면 설계 (쉬운 말, 큰 버튼, 손으로 카드 이동)
3. Supabase에 `scrum_cards` 테이블 + RLS 보안 규칙 추가
4. 이메일 회원가입·로그인과 카드 추가·이동·삭제 연결
5. Netlify 배포, 공개 전환, 휴대폰 접속 확인
