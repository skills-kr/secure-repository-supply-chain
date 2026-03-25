## 2단계: Dependabot 경고 활성화 및 확인

_잘하셨습니다! :tada: 의존성 그래프를 사용하여 의존성을 추가하고 확인했습니다!_

우리 저장소가 얼마나 많은 의존성을 사용하는지를 고려하면, 이를 관리하는 것은 자동화된 작업이 되어야 합니다. 코드 보안은 최우선 과제이므로, 가장 먼저 해야 할 일은 사용 중인 의존성이 취약하거나 멀웨어인 경우 알림을 받을 수 있는 방법을 설정하는 것입니다. Dependabot 경고를 활성화하면 이를 수행할 수 있습니다.

**Dependabot 경고란?**

Dependabot 경고는 코드가 안전하지 않은 패키지에 의존하고 있음을 알려줍니다. 이 Dependabot 경고는 [GitHub Advisory Database](https://github.com/advisories)를 참조하며, **GitHub 검토 권고(GitHub reviewed advisories)**와 **미검토 권고(unreviewed advisories)**의 두 가지 카테고리로 분류된 알려진 보안 취약점 및 멀웨어 목록을 포함합니다.

코드가 보안 취약점이 있는 패키지에 의존하는 경우, 프로젝트나 사용자에게 다양한 문제를 일으킬 수 있습니다. 가능한 빨리 안전한 버전의 패키지로 업그레이드해야 합니다. 코드가 멀웨어를 사용하는 경우, 안전한 대안으로 패키지를 교체해야 합니다.

새로 추가한 `follow-redirects` 의존성으로 이를 시도해 봅시다!

### :keyboard: 활동 2.1: GitHub Advisory Database에서 보안 권고 확인

1. [GitHub Advisory Database](https://github.com/advisories)로 이동합니다.
1. 권고 검색창에 `follow-redirects`를 입력하거나 붙여넣습니다.
1. 발견된 권고 중 하나를 클릭하여 자세한 정보를 확인합니다.
1. 권고의 패키지, 영향, 패치, 해결 방법 및 참조를 확인할 수 있습니다.

의존성에 대한 긴 권고 목록이 보일 것입니다! 무서워 보일 수 있지만 사실 좋은 신호입니다. 의존성이 적극적으로 유지보수되고 있으며 취약점을 제거하기 위한 패치가 푸시되고 있다는 의미입니다. Dependabot 경고를 활성화했다면, 의존성 업데이트가 필요할 때 알림을 받아 신속하게 보안 조치를 취할 수 있습니다.

저장소에서 Dependabot 경고를 활성화해 봅시다!

### :keyboard: 활동 2.2: Dependabot 경고 활성화

1. **Settings** 탭으로 이동합니다.
1. **Advanced Security** 설정을 표시합니다.
1. Dependabot 경고를 **Enable**합니다.
1. **Dependabot이 경고를 확인할 때까지 약 60초 기다립니다.**
1. **Security** 탭으로 이동합니다.
1. 사이드바의 "Vulnerability alerts" 아래에서 **Dependabot**을 선택하여 기본 브랜치의 Dependabot 경고 목록을 확인합니다.

Dependabot이 사용 중인 의존성의 취약점을 알려주었습니다. Dependabot을 사용하여 의존성을 안전한 버전으로 업데이트하는 Pull Request를 생성하여 이러한 취약점을 해결할 수도 있습니다.

Dependabot을 사용하여 경고 중 하나에 대한 Pull Request를 생성하는 방법을 살펴봅시다!

### :keyboard: 활동 2.3: Dependabot 경고를 기반으로 Pull Request 생성

1. Dependabot 경고 목록에서 "Prototype Pollution in minimist"를 클릭하여 자세한 정보를 표시합니다.
1. **Create Dependabot security update** 버튼을 클릭하여 의존성을 업데이트하는 Pull Request를 생성합니다. 이 작업은 최대 2분이 소요될 수 있습니다.
1. Pull Request가 열리면, 경고 페이지가 **Review security update** 버튼을 표시하도록 업데이트됩니다.
1. **Review security update** 버튼을 클릭하여 Pull Request를 표시합니다.
   - Pull Request와 **Files changed** 탭에서 업데이트를 검토할 수 있습니다.
1. **Conversation** 탭으로 돌아가 Pull Request를 머지합니다.
1. Pull Request가 머지되면, Mona가 이미 작업을 확인하고 있을 것입니다. 잠시 기다리며 댓글을 지켜보세요. 진행 상황과 다음 레슨을 안내받을 수 있습니다.