**프로젝트 설명** : [README](https://github.com/kureung/good-price-good-product)<br>

**참여인원** : 2명 <br>
**나의 역할** : 백엔드 <br>

**기여 부분** 

[⤴️ #247 배송원 기능 추가 `Merged`](https://github.com/kureung/good-price-good-product/pull/247)<br>
[⤴️ #232 배송 기능 추가  `Merged`](https://github.com/kureung/good-price-good-product/pull/232)<br>
[⤴️ #174 판매원 배송 기능 `Merged`](https://github.com/kureung/good-price-good-product/pull/174)<br>
[⤴️ #141 ♻️ 배송 상태 리팩토링  `Closed`](https://github.com/kureung/good-price-good-product/commit/eacb6dc416f639b05283e94e74463c634d22bee9)<br>
[⤴️ #184 Oauth2 기능 추가  `Merged`](https://github.com/kureung/good-price-good-product/pull/184)<br>
<br>
[ⓥ #30  ✅  TDD 테스트 `Closed`](https://github.com/kureung/good-price-good-product/issues/30)<br>
[ⓥ #34  🐛 yaml 파일 에러 해결   `Closed`](https://github.com/kureung/good-price-good-product/issues/34)<br>

**배운 점** 

- 효율적인 협업 방식을 위해 Git의 Issues, PR 및 코드 컨벤션을 선택하여 팀원과 실시간 채팅,
Issues방식을 활용해 소통하여 프로젝트의 전반적인 진행 상황을 알 수 있는 것이 좋았습니다.
- DB, 비즈니스 관점에 따라 SQL 이 달라질 수 있다는 걸 알게 되었습니다. ERD 설계를 할 때 DB 관점에서 만 생각했던 것이 이제는 비즈니스 관점에서 해결할 수 있는 부분은 의존 관계를 최소화하여 설계할 수 있습니다.
- GC는 너무 잘 작동된다는 것을 알게 되었습니다. EnumMap의 초기화를 어떤 방식으로 만들까 고민하며 테스트로 같은 값으로 무수히 많은 객체를 만들어서 메모리 체크 하였는데 어느 시점부터는 메모리가 감소하거나 일정 부분부터 증가하지 않아 GC의 존재감이 느껴졌습니다.
- 빌더패턴 과 정적 팩토리패턴은 상황에 맞게 쓰여야 한다. 이 두개는 객체 생성할 때 사용을 하여 무엇이 더 좋은 코드 일까 고민을 하였으나 결국 상황에 맞게 써야 하는 트레이드 오프라는 것을 느꼈습니다.

**어려웠던 점**

- 멘토와 함께 실제 협업 개발 방식을 경험하며 규칙이 많아 혼자 개발하는 것보다 어려웠지만, 협업에서 가장 중요한 것은 실시간으로 상황을 공유하고 프로젝트 규격을 일치 시켜 개발하는 것이라고 생각합니다. 이는 팀원들과의 일관성과 유지보수를 위해 꼭 필요한 과정입니다. 따라서 이 과정은 필수적이며, 지금은 개선할 수 있는 방법도 함께 찾아보고 있습니다.

