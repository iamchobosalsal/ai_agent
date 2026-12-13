# AI PC Launcher v3.6.174 · 3.6 / 3.7 통합 테스트 버전

**설치 파일은 하나입니다.** 3.6 일반용과 3.7 초보자용 모두 아래 Windows x64 MSI를 사용하세요. 설치 후 시작 메뉴의 **AI Agent**를 엽니다.

[Windows x64 MSI 설치 파일](https://github.com/iamchobosalsal/ai_agent/releases/download/v3.6.174/AI_Agent_3.6.174_x64.msi) · [사진 포함 가이드 다운로드](https://github.com/iamchobosalsal/ai_agent/releases/download/v3.6.174/AI_PC_Launcher_3.6.174_Guide.ko.html) · [가이드 바로 보기](https://github.com/iamchobosalsal/ai_agent/blob/v3.6.174/docs/README.md)

## 달라진 점

- 16GB Radeon RX 9070 XT(시스템 RAM 24GB급 이상)에서는 **Strata + Qwen4 35B-A3B UD-IQ4_XS**, 32GB Radeon AI PRO R9700에서는 **LM Studio + IQ4_XS**를 추천합니다. 다른 PC는 처음 설치 화면에서 사양과 추천 모델을 확인하세요.
- 기본 컨텍스트는 **64K**이며, 지원되는 환경에서는 **128K**를 선택할 수 있습니다. RX 9070 XT의 지원 환경에서는 WMMA 가속을 자동으로 사용합니다.
- 모델 실행 상태와 Hermes 창 상태를 분리했습니다. 창만 닫았을 때는 오른쪽 위 **Hermes 열기**를 누르세요.
- 홈에서 한국어 우선 답변 및 지원 모델의 혼용 보정 설정을 확인할 수 있습니다. 문서, 로컬 모델 검색, Cloud API, 메신저와 스킬 기능을 한 런처에서 제공합니다.

## 업데이트하기 전에

작업을 저장하고 중요한 자료는 따로 백업하세요. 이전 AI와 트레이 앱을 종료한 뒤 새 MSI를 설치합니다. **기존 데이터 유지하고 업데이트**에서 실제로 쓰던 폴더 하나를 연결하세요. 3.6과 3.7의 데이터를 병합하지 않습니다.

런처가 백업하는 것은 설정과 폴더 선택 정보입니다. 기존 대화·문서·모델은 원래 위치에 남습니다. **이전 MSIX의 앱 저장 폴더를 쓰는 동안 이전 앱을 제거하거나 초기화하지 마세요.** 파일 잠금 안내가 계속 뜨면 작업을 저장하고 재부팅한 뒤 새 AI Agent만 여세요.

## 파일 확인

- AMD CPU용 Windows x64 빌드입니다. 모델은 첫 설치 때 별도로 받습니다.
- **서명되지 않은 테스트용 MSI**입니다. 보안 정책에서 차단하면 설정을 변경하지 마세요. 이전 버전용 인증서와 설치 배치 파일은 필요하지 않습니다.
- `AI_Agent_3.6.174_x64.msi` SHA-256: `678A8F18B3C6FDE5CC821DBC89027E43D6F92B6AF2614EBC5869578A2CACC379`
- `Source code` 압축 파일은 설치 프로그램이 아닙니다.
