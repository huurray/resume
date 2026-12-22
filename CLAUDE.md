# resume

HTML/CSS 이력서. Chrome 인쇄로 A4 PDF 를 만든다. PDF 안에서 링크가 눌리도록 표준 `<a href>` 만 쓴다.

- **페이지 나눔(`break-*`, `page-break-*`)은 `print.css` 에만 둔다.** `main.css` 에 두면 화면과 인쇄 양쪽에 걸려 큰 덩어리가 통째로 다음 쪽으로 밀리고 빈 공간이 생긴다.
  페이지를 꽉 채우는 것이 먼저다. `break-inside: avoid` 는 작은 단위(`.psr li`, `.project-meta`, `table.simple tr`)에만, `break-after: avoid` 는 제목과 `.topic-title` 에만 건다.
- **PDF 는 `npm run build && npm run preview`(4173)에서 확인한다.** 개발 서버는 `print.css` 변경을 반영하지 않을 때가 있다.
- 인쇄 설정: A4, 여백 기본값, 배율 100%, **배경 그래픽 켜기**(끄면 형광펜·로고 배경·메타박스 회색이 빠진다), 머리글·바닥글 끄기.
- 톤: 흑백 위주의 미니멀. 형광펜(`<mark>`)은 토픽 제목에만 쓴다. 어두운 로고에는 `.org-logo--dark` 를 붙인다.
- 새 프로젝트는 기존 `.project-block` 과 같은 틀(설명·기간·기술 스택 → 토픽마다 문제점·해결 과정·결과)로 쓴다.
- "컨텐츠"가 아니라 "콘텐츠"로 쓴다.
