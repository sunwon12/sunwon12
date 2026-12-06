### 정순원

29CM(무신사)에서 백엔드를 개발합니다. 원인을 가려내고, 팀이 다시 쓸 수 있는 검사와 템플릿을 만듭니다.

- 운영 요청을 녹화해 같은 간격으로 다시 보내는 전사 E2E 부하테스트 플랫폼을 개발해, 할인 행사 전에 서비스 병목을 찾는 데 썼습니다.
- 캐시가 맞는데도 Valkey가 송신 대역폭 한도에 걸린 원인이 요청마다 1.39MB 목록을 받아 오는 전송이라는 걸 찾고, Pod 내부 캐시를 더해 송신량을 93% 줄였습니다.
- AI에게 맡긴 작업의 완료 조건을 `validation.yml`에 먼저 적고 빌드에서 검사하는 개발 방식을 만들어 테크톡으로 공유했습니다.

**오픈소스와 공개 작업**

- [spring-framework #35593](https://github.com/spring-projects/spring-framework/issues/35593): Spring JDBC가 MySQL 생성키 메타데이터를 드라이버와 다르게 판단하는 문제를 Connector/J 코드로 짚어 제안했고, 6.2.12에 반영됐습니다.
- [vibe-coding-curriculum](https://github.com/sunwon12/vibe-coding-curriculum): 비개발자 7명에게 AI 업무 자동화를 가르치며 만든 12단계 커리큘럼입니다. 레포를 열면 AI가 진도를 확인하고 실습을 이끕니다.

**글과 연락처**

[기술 블로그](https://jsw5913.tistory.com), jsw5913@gmail.com
