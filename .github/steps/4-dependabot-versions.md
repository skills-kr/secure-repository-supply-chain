## 4단계: Dependabot 버전 업데이트 활성화 및 트리거

_훌륭합니다!_ :partying_face:

이제 Dependabot이 의존성의 취약점을 알리고 안전한 버전으로 업데이트하는 Pull Request를 생성하는 프로세스를 자동화했습니다! 이 시점에서는 Pull Request를 검토하고 머지하기만 하면 의존성 보안 문제를 해결할 수 있습니다.

> [!NOTE]  
> Dependabot이 여러 개의 Pull Request를 제안한 것을 눈치채셨나요? **axios** 의존성과 관련된 PR만 머지했는데, 나머지는 **Pull requests** 패널에서 사라졌습니다. 이는 axios 의존성의 업그레이드가 다른 전이적 의존성의 변경을 트리거하여, 다른 버전으로 제거되거나 업데이트될 수 있기 때문입니다. 의존성 그래프에 변경이 있을 때마다, Dependabot은 자동으로 기존 Pull Request를 검토하고 더 이상 관련 없는 것들을 닫습니다. 한꺼번에 모든 것을 머지하지 마세요, Dependabot이 대신 처리합니다!
<img width="955" alt="axios PR이 머지되고 나머지 2개가 닫힌 것을 보여주는 스크린샷" src="https://raw.githubusercontent.com/skills-kr/secure-repository-supply-chain/main/.github/images/axios-pr-merged-others-closed.png" />


보안 업데이트 기능은 경고를 해결하는 프로세스를 자동화하는 데 도움이 되지만, 단순히 버전 업데이트를 최신 상태로 유지하는 것은 어떨까요? Dependabot 버전 업데이트 기능을 사용하여 의존성의 업데이트된 버전에 대한 Pull Request 생성을 자동화할 수도 있습니다.

**Dependabot 버전 업데이트란?**: 보안 경고 외에도, Dependabot은 의존성 유지보수의 수고를 덜어줄 수 있습니다. 저장소가 의존하는 패키지 및 애플리케이션의 최신 릴리스를 자동으로 유지하도록 사용할 수 있습니다. 보안 경고와 유사하게, Dependabot은 오래된 의존성을 식별하고 매니페스트를 의존성의 최신 버전으로 업데이트하는 Pull Request를 생성합니다.

어떻게 작동하는지 살펴봅시다!

### :keyboard: 활동 4.1: Dependabot 버전 업데이트 활성화 및 트리거

1. **Settings** 탭으로 이동하여 **Advanced Security**를 선택합니다.
1. **Dependabot version updates**를 찾아 **Configure**를 클릭하여 미리 채워진 내용의 새 파일 편집기를 엽니다. 파일 이름은 `dependabot.yml`입니다.
1. 파일이 저장소의 GitHub Actions를 업데이트하도록 미리 채워져 있음을 확인합니다 - `github-actions` 패키지 생태계.
1. `dependabot.yml` 설정 파일을 편집하여 다른 항목을 포함합니다. 다음과 같아야 합니다:

   ```yaml
   version: 2
   updates:
     - package-ecosystem: "github-actions"
       directory: "/"
       schedule:
         interval: "monthly"
     - package-ecosystem: "nuget"
       directory: "/code/"
       schedule:
         interval: "weekly"
   ```
  
   > 💡 **팁:** github.com에서 직접 파일을 편집하고 커밋할 수 있지만, 마침표 키 `.`를 눌러 브라우저에서 직접 경량 VS Code 편집기를 열 수도 있습니다.

1. `main` 브랜치에 직접 변경사항을 커밋합니다.
1. 설정 파일이 업데이트되면, Mona가 이미 작업을 확인하고 있을 것입니다. 잠시 기다리며 댓글을 지켜보세요. 진행 상황과 다음 레슨을 안내받을 수 있습니다.

이제 Dependabot 버전 업데이트가 다음과 같이 실행되고 업데이트를 확인하도록 설정했습니다:

- 매월 한 번 GitHub Actions의 업데이트를 확인하고, 오래된 것이 있으면 업데이트하는 Pull Request를 생성합니다.
- 매주 한 번 .NET 패키지의 업데이트를 확인하고, 오래된 것이 있으면 업데이트하는 Pull Request를 생성합니다. 기본적으로 이 확인은 월요일에 실행되며, 다른 요일에 실행하려면 [schedule.day](https://docs.github.com/en/code-security/dependabot/dependabot-version-updates/configuration-options-for-the-dependabot.yml-file#scheduleday)를 참조하세요.
