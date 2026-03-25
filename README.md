# 저장소 공급망 보안

_공급망을 보호하고, 환경의 의존성을 이해하고, 해당 의존성의 취약점을 파악하여 패치하세요._

## 환영합니다

GitHub는 환경의 의존성을 이해하는 것부터 해당 의존성의 취약점을 파악하고 패치하는 것까지, 공급망 보안을 도와줍니다.

- **대상**: 개발자, DevOps 엔지니어, 사이트 신뢰성 엔지니어, 보안 전문가
- **학습 내용**: 저장소 의존성 확인, Dependabot 경고 확인, Dependabot 보안 업데이트 및 버전 업데이트 활성화 방법
- **실습 결과물**: 저장소 의존성, Dependabot 경고, 의존성 수정 및 버전 업데이트를 위한 Pull Request
- **사전 요구사항**: 없음
- **소요 시간**: 1시간 이내

이 실습에서는 다음을 탐색합니다:

1. 의존성 그래프
2. 의존성 경고
3. 의존성 보안 업데이트
4. 의존성 버전 업데이트

### 실습 시작 방법

실습을 자신의 계정으로 복사한 다음, 좋아하는 Octocat(Mona)이 첫 번째 레슨을 준비할 때까지 **약 20초** 기다린 후 **페이지를 새로고침**하세요.

[![](https://img.shields.io/badge/실습%20복사-%E2%86%92-1f883d?style=for-the-badge&logo=github&labelColor=197935)](https://github.com/new?template_owner=skills-kr&template_name=secure-repository-supply-chain&owner=%40me&name=skills-secure-repository-supply-chain&description=Exercise:+Secure+your+Repository+Supply+Chain&visibility=public)

<details>
<summary>문제가 있나요? 🤷</summary><br/>

실습을 복사할 때 다음 설정을 권장합니다:

- 소유자(owner)는 개인 계정 또는 조직을 선택하세요.

- 비공개 저장소는 Actions 사용 시간을 소비하므로 공개 저장소를 권장합니다.

20초 후에도 실습이 준비되지 않으면 [Actions](../../actions) 탭을 확인하세요.

- 작업이 실행 중인지 확인하세요. 때로는 시간이 좀 더 걸릴 수 있습니다.

- 실패한 작업이 표시되면 이슈를 제출해 주세요. 버그를 발견하셨네요! 🐛

</details>

---

> **참고**: 이 실습은 [skills/secure-repository-supply-chain](https://github.com/skills/secure-repository-supply-chain)를 기반으로 한글화하고, [🏆 GitHub Skills Workshop Dashboard](https://github-skills.studydev.com)와 연계되어 있습니다.

&copy; 2025 GitHub &bull; [Code of Conduct](https://www.contributor-covenant.org/version/2/1/code_of_conduct/code_of_conduct.md) &bull; [MIT License](https://gh.io/mit)
