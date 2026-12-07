# 개인 작업 지침

- 이 저장소는 개인용 VS Code 테마 확장이며 배포할 목적이 없습니다.
- 이 저장소를 원본으로 사용합니다. `~/.vscode/extensions/mjy.vscode-custom-themes-0.4.3`을 이 저장소에 심볼릭 링크로 연결해 두고, 설치된 사본을 직접 수정하지 않습니다.
- 테마 변경 사항은 **Developer: Reload Window**로 적용합니다. 필요하면 테마를 다시 선택합니다.
- `workbench.colorCustomizations`에 테마 색상을 중복 설정하지 않습니다. 해당 설정은 테마 파일보다 우선합니다.
- VS Code의 기본 모던 UI와 연결된 탭 설정을 유지합니다. 설치된 워크벤치 파일을 수정하지 않습니다.
- 명시적인 요청이 없는 한 VSIX 패키지를 빌드하거나 마켓플레이스 및 릴리스 워크플로를 추가하지 않습니다.
- 심볼릭 링크가 없다면 `ln -sfn "$(pwd)" "$HOME/.vscode/extensions/mjy.vscode-custom-themes-0.4.3"`으로 다시 만듭니다.
