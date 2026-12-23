# dabid_prompts

자주 쓰는 지침과 프롬프트를 작업별로 관리합니다. 각 폴더의 `prompt.md`가 최신 버전입니다.

| 지침 | 입력 | 결과 |
| --- | --- | --- |
| [미팅·세미나 요약](summarize_meetings/prompt.md) | 회의나 강연 녹취록, 참석 메모 | 핵심 내용과 사례를 담은 사내 공유문 |
| [블로그 문체 가이드](write_blog_posts/prompt.md) | 글 초안이나 메모 | 구체적인 장면으로 시작하는 짧은 평어체 글 |
| [HTML 한 페이지 시각화](create_html_infographics/prompt.md) | 책 발췌문, 이미지, 메모, 데이터 | 슬라이드 한 장처럼 캡처할 수 있는 HTML 인포그래픽 |

## 사용 예시

GitHub를 읽을 수 있는 AI 도구에 아래 문장과 작업할 자료를 함께 전달합니다.

> Hanalia/dabid_prompts의 main 브랜치에서 write_blog_posts/prompt.md를 읽고 아래 초안을 다듬어 줘. 원래 글의 문제의식과 사례는 유지해 줘.

> Hanalia/dabid_prompts의 main 브랜치에서 create_html_infographics/prompt.md를 읽고 아래 내용을 한 페이지짜리 HTML 파일로 만들어 줘.

두 작업을 연결할 때는 먼저 글을 다듬고, 완성된 글에서 독자가 한눈에 이해해야 할 대목을 골라 시각화합니다.

## 업데이트

새 작업은 `동사_대상/prompt.md` 경로에 추가하고 위 목록에 연결합니다. 지침을 수정할 때는 변경 이유를 커밋 메시지에 남깁니다. 이전 버전은 각 파일의 **History**에서 확인할 수 있습니다.
