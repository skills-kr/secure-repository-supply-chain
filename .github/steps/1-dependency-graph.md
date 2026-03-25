## 1단계: 의존성 그래프를 사용하여 의존성 검토 및 추가

**저장소 공급망 보안이 왜 중요한가요?**: 오픈 소스의 사용이 가속화됨에 따라, 대부분의 프로젝트는 수백 개의 오픈 소스 의존성에 의존합니다. 이는 보안 문제를 야기합니다: 사용 중인 의존성에 취약점이 있다면? 공급망 공격의 위험에 사용자를 노출시킬 수 있습니다. 공급망을 보호하기 위해 할 수 있는 가장 중요한 일 중 하나는 취약한 의존성을 패치하고 멀웨어를 대체하는 것입니다.

GitHub는 환경의 의존성을 이해하고, 해당 의존성의 취약점을 파악하고, 패치하는 데 도움이 되는 다양한 기능을 제공합니다. GitHub의 공급망 기능은 다음과 같습니다:

- 의존성 그래프
- 의존성 검토
- Dependabot 경고
- Dependabot 업데이트
  - Dependabot 보안 업데이트
  - Dependabot 버전 업데이트

**의존성 그래프란?**: 의존성 그래프는 저장소에 저장된 매니페스트 및 잠금 파일과 의존성 제출 API(베타)를 사용하여 저장소에 제출된 모든 의존성의 요약입니다. 각 저장소에 대해 다음을 보여줍니다:

- 의존성(Dependencies): 저장소가 의존하는 생태계와 패키지
- 의존 대상(Dependents): 해당 저장소에 의존하는 저장소와 패키지

### :keyboard: 활동 1.1: 의존성 그래프가 활성화되었는지 확인

**다음 활동을 수행하기 위해 별도의 브라우저 탭을 여는 것을 권장합니다. 이 안내를 참조용으로 계속 열어둘 수 있습니다.**

>[!NOTE]
> 의존성 그래프는 모든 새 공개 저장소에 기본적으로 활성화되어 있습니다.

1. **Settings** 탭으로 이동합니다.
1. **Advanced Security**를 클릭합니다.
1. **Dependency Graph**가 **Enabled** 상태인지 확인합니다.

### :keyboard: 활동 1.2: 새 의존성 추가 및 의존성 그래프 확인

1. **Code** 탭으로 이동하여 `code/src/AttendeeSite` 폴더를 찾습니다.
1. `main` 브랜치의 `package-lock.json` 파일에서 `dependencies` 맵의 마지막 항목으로 다음 콘텐츠를 커밋합니다 _(세 번째에서 마지막 닫는 괄호 `}` 뒤, 마지막 두 괄호 앞)_

    > 🪧 **참고:** github.com에서 직접 파일을 편집하고 커밋하거나, `.` 키를 눌러 경량 편집기를 열어 변경사항을 편집하고 커밋할 수 있습니다.

    ```json
    ,
    "follow-redirects": {
      "version": "1.14.1",
      "resolved": "https://registry.npmjs.org/follow-redirects/-/follow-redirects-1.14.1.tgz",
      "integrity": "sha512-HWqDgT7ZEkqRzBvc2s64vSZ/hfOceEol3ac/7tKwzuvEyWx3/4UegXh5oBOIotkGsObyk3xznnSRVADBgWSQVg=="
    }
    ```

1. **Insights** 탭으로 이동합니다.
1. 사이드 탐색바에서 **Dependency graph**를 선택합니다.
1. **Dependencies** 탭에서 모든 의존성을 확인합니다.
1. `follow-redirects`를 검색하고 방금 추가한 새 의존성을 확인합니다.
   ![follow-redirects 의존성을 보여주는 스크린샷](https://user-images.githubusercontent.com/6351798/196288729-734e3319-c5d7-4f35-a19c-676c12f0e27d.png)
1. 새 의존성이 추가되면, Mona가 이미 작업을 확인하고 있을 것입니다. 잠시 기다리며 댓글을 지켜보세요. 진행 상황과 다음 레슨을 안내받을 수 있습니다.
