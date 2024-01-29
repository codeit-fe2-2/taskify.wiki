# Code Convention
- 함수 컨벤션
  1. 컴포넌트는 함수 선언문으로 작성
  2. 그 외에는 화살표 함수로 작성
- 절대 경로로 통일
- export rule?

# Branch naming rule
[label]/[github id]/[issue number]

ex) feature/ckswnskfk/15, bugfix/ckswnskfk/76

# Commit Convention
- push 할 때 lable, id, issue번호를 기재하기
- 제목과 본문을 빈 행으로 분리
  - 제목: [type]: 작업 사항 서술
  - 본문: 자세한 작업/변경 사항 서술  
- Type
  - feat: 새로운 기능 추가
  - fix: 버그 수정
  - docs: 문서 수정(보통 README.md)
  - style: 코드 스타일 변경(코드 포맷팅, 세미콜론 누락 등), 기능 수정이 없는 경우
  - design: 사용자 UI 디자인 변경 (CSS 등)
  - refactor: 코드 리팩토링(기능 변경이 없어야 함)
  - chore: 빌드 업무 수정, 패키지 매니저 수정 (gitignore 등)

# Team Data
- 테스트 계정
  > email: test@codeit.com <br>
  > password: codeit123