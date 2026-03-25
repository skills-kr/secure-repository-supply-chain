## 3단계: Dependabot 보안 업데이트 활성화 및 트리거

_Dependabot 경고를 활성화, 확인, 생성하는 훌륭한 작업이었습니다 :sparkles:_

저장소에서 Dependabot 경고를 활성화한 것은 코드 보안을 개선하기 위한 훌륭한 첫걸음이었지만, 여전히 수동으로 경고를 선택하고 Pull Request를 생성하는 옵션을 선택해야 했습니다. 의존성의 자동화와 유지보수를 더욱 개선할 수 있다면 좋겠죠! Dependabot 보안 업데이트를 사용하면 바로 그렇게 할 수 있습니다.

**Dependabot 보안 업데이트란?**

이 기능이 활성화되면, Dependabot은 취약한 의존성을 *감지*하고 Pull Request를 자동으로 열어 Dependabot 경고를 해결하여 *수정*합니다.

"Prototype Pollution in minimist" 경고를 수정하기 위해 수동으로 Pull Request를 생성했지만, Dependabot 보안 업데이트를 활성화하여 향후 경고에 대해 이 과정을 자동화해 봅시다!

### :keyboard: 활동 3.1: Dependabot 보안 업데이트 활성화 및 트리거

1. **Settings** 탭으로 이동하여 **Advanced Security**를 선택합니다.
1. **Dependabot security updates**를 활성화합니다. 새 Pull Request가 표시되기까지 30-60초 기다려야 할 수 있습니다.
1. **Pull requests** 저장소 탭으로 이동하여 Dependabot이 발견한 내용을 확인합니다.
1. **axios** 의존성을 패치하도록 요청하는 새 Pull Request를 찾습니다.
1. Pull Request를 검토하고 머지합니다.
1. Pull Request가 머지되면, Mona가 이미 작업을 확인하고 있을 것입니다. 잠시 기다리며 댓글을 지켜보세요. 진행 상황과 다음 레슨을 안내받을 수 있습니다.