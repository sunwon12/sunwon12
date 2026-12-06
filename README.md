### 정순원

무신사(29CM)에서 백엔드를 개발합니다. AI가 매번 다르게 일해도 결과가 같도록 기준과 절차를 만들고, 지켜졌는지는 빌드에서 검사합니다.

**팀에서**

- AI에게 맡길 작업의 완료 조건을 코드보다 먼저 `validation.yml`에 적고, 조건과 테스트가 빠짐없이 이어졌는지 양방향으로 대조합니다. 이 방식을 사내 테크톡에서 발표했습니다.
- 사람이 눈으로 잡던 리뷰 항목은 ArchUnit 규칙 47종과 N+1 회귀 테스트 100개로 옮겨 빌드에서 막았습니다.
- 검증한 규칙과 게이트를 템플릿 레포에 실어, 신규 서비스 세팅을 반나절에서 5~10분으로 줄였습니다.

**팀 밖에서**

- [vibe-coding-curriculum](https://github.com/sunwon12/vibe-coding-curriculum): 비개발자 7명에게 AI 업무 자동화를 가르친 커리큘럼. 레포를 AI에게 열어 주면 AI가 코치가 되어 진도를 확인하고 실습을 이끈다.
- [vibe-sprint](https://github.com/sunwon12/vibe-sprint): 해커톤에서 아이디어부터 MVP까지 15단계를 AI 에이전트와 함께 밟도록 만든 문서 템플릿.
- [mimesis](https://github.com/sunwon12/mimesis): 거장의 사고방식을 Claude Code 스킬로 옮겨, 일이나 글이 막힐 때 불러 쓰는 개인 저장소.

**오픈소스 기여**

- [spring-framework #35593](https://github.com/spring-projects/spring-framework/issues/35593): Spring JDBC가 MySQL 생성키 메타데이터를 드라이버와 다르게 판단하는 문제를 Connector/J 코드로 짚어 제안했고, 6.2.12에 반영됐다.

**글과 연락처**

[기술 블로그](https://jsw5913.tistory.com), jsw5913@gmail.com
