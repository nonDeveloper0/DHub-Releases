# DHub | 설치 및 업데이트

[처음 설치](#처음-설치) · [업데이트](#업데이트) · [릴리스 종류](#릴리스-종류) · [관리자 권한 요청](#관리자-권한-요청) · [전체 릴리스](https://github.com/nonDeveloper0/DHub-Releases/releases)

> [!NOTE]
> DHub-Releases는 공개 저장소입니다. 게시된 릴리스와 설치 파일은 GitHub 로그인 없이 내려받을 수 있습니다. DHub 0.2.6에서는 GitHub CLI를 설치할 필요가 없습니다.

## 처음 설치

회사 소프트웨어 배포 플랫폼에 DHub가 있으면 해당 플랫폼에서 먼저 설치하세요. 제공되지 않으면 [DHub 0.2.6 Windows x64 설치기 다운로드](https://github.com/nonDeveloper0/DHub-Releases/releases/download/dhub-v0.2.6/DHub_0.2.6_x64-setup.exe)를 선택하세요.

[0.2.6 릴리스](https://github.com/nonDeveloper0/DHub-Releases/releases/tag/dhub-v0.2.6)에서 설치기와 업데이트 서명 파일을 확인할 수 있습니다. 설치할 때는 `DHub_0.2.6_x64-setup.exe`만 실행하세요.

## 업데이트

- **0.2.4 사용자**는 설정에서 DHub 업데이트를 확인하고 **설치 후 다시 시작**을 선택하세요.
- **0.2.5부터** 새 버전이 있으면 상단에 **DHub 업데이트** 버튼이 표시됩니다. 개별 제품은 제품 목록에서 업데이트하세요.
- **0.2.6부터** 설치 시 현재 DHub를 가리키는 기존 바탕화면·시작 메뉴·작업 표시줄 바로 가기의 아이콘을 갱신합니다. 업데이트 버튼이 표시되지 않으면 위의 설치 파일을 실행하세요.

## 창 닫기와 종료

메인 창의 **X**를 누르면 DHub와 열려 있던 배포 관리 창이 Windows 알림 영역에 숨겨집니다. 트레이에서 DHub 아이콘을 클릭하거나 바로가기를 다시 실행하면 이전 창이 열립니다. 완전히 종료하려면 아이콘을 오른쪽 클릭하고 **DHub 종료**를 선택하세요.

## 설치 파일 찾기

DHub 설치 파일을 직접 받아야 하면 [버전별 릴리스](https://github.com/nonDeveloper0/DHub-Releases/releases)에서 필요한 `dhub-v*` 릴리스의 **Assets**를 확인하세요.

## 릴리스 종류

| 릴리스 | 내용 | 용도 |
| --- | --- | --- |
| `dhub-v*` | DHub 설치 파일 | DHub 설치 및 업데이트 |
| `feed-*` | 서명된 제품 카탈로그와 제품 설치 파일 | DHub 앱의 제품 목록, 제품 설치 및 업데이트 |

## 관리자 권한 요청

새 프로그램의 배포를 요청하려면 **설정 → 배포 요청**에서 로그인 없이 NSIS 설치기 또는 단독 MSI 파일을 제출하세요. 소유자가 승인하면 파일과 제품 정보가 공개됩니다.

DHub 설정 → 배포 관리에서 GitHub 계정으로 로그인해 게시합니다. 로그인만으로 게시할 수 있는 것은 아니며, 저장소 write permission을 승인받은 사용자만 게시할 수 있습니다. 권한이 필요하면 [@nonDeveloper0](https://github.com/nonDeveloper0)에게 사내 메신저로 GitHub ID, 담당 제품, 요청 사유를 보내세요.

> 예시: @example-user — 담당 제품 NXKit — 요청 사유: NXKit 릴리스 게시 업무
>
> 비밀번호, 액세스 토큰, 인증 코드 등 비밀 정보는 보내지 마세요.
