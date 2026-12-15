# <img src="docs/images/assistant.png" width="48" height="48" alt=""> AI PC Launcher

**AMD PC에서 로컬 AI를 설치하고 Hermes로 대화하는 Windows 런처입니다.** 기존 AI One-touch **v3.6 일반용**과 **v3.7 초보자용**을 하나로 합쳤습니다. 어느 버전을 쓰셨든 설치 파일은 같습니다.

[**Windows x64 설치 파일 받기 (MSI · 219MB)**](https://github.com/iamchobosalsal/ai_agent/releases/download/v3.6.177/AI_Agent_3.6.177_x64.msi)　·　[**설치·사용 가이드 보기**](docs/README.md)　·　[사진 포함 가이드 받기 (HTML)](https://github.com/iamchobosalsal/ai_agent/releases/download/v3.6.177/AI_PC_Launcher_3.6.177_Guide.ko.html)

**`AI_Agent_3.6.177_x64.msi`**를 실행한 뒤 시작 메뉴에서 비서 아이콘이 있는 **AI Agent**를 여세요. 압축을 풀 필요는 없습니다.

**설치가 중간에 멈췄나요?** 먼저 [설치 이어하기](docs/README.md#resume)를 확인하세요. 이전 설정을 보관하고 새로 시작하려면 [처음부터 다시 설치](docs/README.md#fresh)를 선택하세요.

[**복구 ZIP 받기**](https://github.com/iamchobosalsal/ai_agent/releases/download/v3.6.177/AI_Agent_3.6.177_Recovery.zip) · 위와 **같은 MSI**에 한글 복구 안내문과 검증값을 넣었습니다. 설치 파일은 둘 중 하나만 받으세요.

[GitHub Releases](https://github.com/iamchobosalsal/ai_agent/releases/tag/v3.6.177)　·　[SHA-256 확인](downloads/SHA256SUMS.txt)　·　[3.6.177 변경 사항](docs/releases/v3.6.177.md)　·　[전체 변경 내역](CHANGELOG.md)

> **3.6.177 · 통합 테스트 버전** | Windows x64 · AMD CPU용 · 서명되지 않은 MSI입니다. 조직이나 Windows가 차단하면 보안 설정을 바꾸지 마세요. 오른쪽 **Code → Download ZIP**은 설치 파일이 아닙니다.

![AI PC Launcher 홈 — 현재 모델과 실행 상태, AI 켜기, Hermes 열기](docs/images/home.png)

## 어디서 시작하면 되나요?

| 내 상황 | 따라 할 순서 |
| --- | --- |
| 새 PC에 처음 설치 | MSI 실행 → 시작 메뉴에서 **AI Agent** 열기 → **처음 설치 → 설치 시작** → **홈 → AI 켜기**. [화면 보며 설치하기](docs/README.md#new) |
| 3.6 또는 3.7 사용 중 | 작업 저장 → 기존 **AI 끄기** → 트레이 앱 종료 → 새 MSI 설치 → **기존 데이터 유지하고 업데이트**. [이전 설정 이어 쓰기](docs/README.md#upgrade) |
| 모델은 있지만 Hermes가 없음 | **처음 설치하기 → 설치 상태**에서 **Hermes만 설치**가 보이면 선택하세요. |
| 모델과 Hermes 모두 준비됨 | **홈 → AI 켜기**. 대화 창을 닫았으면 오른쪽 위 **Hermes 열기**. [첫 대화 해 보기](docs/README.md#start) |

> **기존 런처를 먼저 지우지 마세요.** 통합되는 것은 프로그램입니다. 같은 Windows 계정에서 이전 폴더 하나를 선택하며, 3.6과 3.7의 데이터를 합치거나 새 위치로 복사하지 않습니다. 특히 예전 MSIX 앱의 저장 폴더를 쓰는 동안 그 앱을 삭제하거나 초기화하지 마세요.

## 내 그래픽카드에서는 어떻게 실행되나요?

두 예시 모두 **Qwen4 35B-A3B**를 사용합니다. 그래픽카드와 시스템 메모리에 따라 모델 파일과 실행 방식이 달라집니다.

| 예시 | 추천 파일 | 실행 방식 | 첫 모델 다운로드 |
| --- | --- | --- | ---: |
| **16GB** · Radeon RX 9070 XT + 시스템 RAM 24GB급 이상 | UD-IQ4_XS | **Strata**로 VRAM과 시스템 RAM을 함께 사용 | 약 33GB |
| **32GB** · Radeon AI PRO R9700 | IQ4_XS | **LM Studio**에서 바로 실행, Strata 불필요 | 약 32GB |

- **16GB:** 지원되는 Radeon에서만 Strata가 자동 추천됩니다. RX 9070 XT의 지원 환경에서는 WMMA 가속도 자동으로 켜집니다. VRAM 용량만 같다고 모두 같은 방식으로 실행되는 것은 아닙니다.
- **컨텍스트:** 기본은 **64K**입니다. 지원되는 PC는 AI를 끈 뒤 **홈 → 실행 세부 정보 → 컨텍스트 길이**에서 **128K**를 선택할 수 있습니다. 위 화면은 128K 선택 예시입니다.
- **저장 공간:** 다운로드 용량은 디스크에 저장하는 파일 크기입니다. MSI에는 모델이 포함되지 않습니다. 첫 설치 시 인터넷 연결과 모델 외에 엔진·변환 파일을 위한 여유 공간도 필요합니다.

## 설치 후 자주 쓰는 기능

| 할 일 | 메뉴 |
| --- | --- |
| 대화 시작·종료 | **홈 → AI 켜기**. Hermes 창만 닫아도 모델은 남을 수 있습니다. 끝낼 때는 **AI 끄기**를 누르세요. |
| 문서 내용으로 답변 받기 | [문서 → 문서 추가](docs/README.md#docs) 또는 파일을 끌어 놓은 다음 Hermes에서 파일명을 알려 주고 질문합니다. |
| 모델 검색·교체 | [모델 → 로컬](docs/README.md#models)에서 보유 모델을 고르거나 검색합니다. **내 파일**에서 GGUF도 지정할 수 있습니다. |
| 외부 모델 연결 | **모델 → Cloud API**에서 주소·모델·키를 입력하고 연결을 확인합니다. |
| 한국어·추론·팬 설정 | **홈 → 언어 · 추론 설정**에서 한국어 우선과 지원 모델의 혼용 보정을, **실행 세부 정보**에서 팬 소음 옵션을 확인합니다. |
| 메신저·스킬 | **연결 · 도구**에서 Telegram, Discord, Slack 또는 웹 검색·문서 도구와 스킬을 설정합니다. |

## 다운로드가 느린가요?

**처음 설치하기 → 설치 상태**에서 **받은 용량**이 늘고 있으면 그대로 두세요. LM Studio의 **전송 대기 중**은 취소가 아닙니다. 3.6.176부터는 다운로드 시간이 길다는 이유로 중단하지 않습니다. [대기 화면과 해결 방법](docs/README.md#download)

## 설치가 막혔나요?

[문제 해결 표](docs/README.md#help)에서 증상을 먼저 찾아보세요. 해결되지 않으면 [Issues](https://github.com/iamchobosalsal/ai_agent/issues)에 **런처 버전, GPU와 VRAM, 선택 모델, 마지막으로 누른 버튼, 오류 문구**를 알려 주세요. 개인 경로, 대화, 문서 내용, API 키와 봇 토큰은 가려 주세요. [보안 안내](SECURITY.md)

## 개인정보와 네트워크 사용

로컬 AI를 선택하면 언어모델 추론과 등록 문서 처리는 기본적으로 사용자의 PC에서 수행됩니다. Cloud API를 선택하면 질문과 RAG가 검색한 근거 일부가 선택한 외부 공급자로 전송될 수 있습니다. 원본 문서와 임베딩 DB는 PC에 남습니다. 다음 기능은 인터넷 연결 또는 외부 서비스 통신이 필요합니다.

- LM Studio, Hermes Agent와 언어모델 다운로드
- 웹 검색과 URL 내용 확인
- Telegram·Discord·Slack 메시지 송수신
- 사용자가 별도로 연결한 외부 API 및 스킬

외부 서비스에는 각 서비스의 개인정보 처리방침과 이용약관이 적용됩니다.

## Third-Party Software Notice

본 런처는 LM Studio, Hermes Agent, 제3자 LLM 모델, Telegram·Discord·Slack 등 제3자가 제공하는 소프트웨어, 오픈소스 구성 요소, 모델 및 서비스를 쉽게 설치하고 연동할 수 있도록 지원하는 독립적인 도구입니다.

LM Studio 데스크톱 앱과 언어모델 파일은 본 저장소에 포함하거나 재배포하지 않으며, 사용자의 PC에서 각 제공자가 안내하는 공식 배포 경로를 통해 내려받습니다. 각 구성 요소의 사용, 수정, 상업적 이용 및 재배포에는 해당 제공자의 라이선스와 이용 조건이 적용됩니다.

본 프로젝트는 LM Studio, Element Labs, Nous Research, AMD, Telegram, Discord, Slack 또는 각 언어모델 제공자의 공식 제품이나 공식 배포판이 아니며, 별도의 명시가 없는 한 해당 업체 및 프로젝트와의 제휴·보증·승인·후원을 의미하지 않습니다.

자세한 내용은 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)를 확인해 주세요.

## 라이선스 및 재배포

본 런처 자체의 실행 파일, 설치 구성, 사용자 인터페이스, 문서 및 제작자가 직접 작성한 구성 요소의 권리는 제작자에게 있습니다.

공식 배포본을 정상적으로 내려받아 설치하고 사용하는 데 필요한 범위를 제외하고, 사전 서면 허가 없이 이를 수정·판매·재패키징하거나 수정된 버전을 공식 배포본인 것처럼 표시하여 배포하는 행위를 금지합니다.

저장소가 공개되어 있다는 사실만으로 오픈소스 라이선스 또는 별도의 재배포 권한이 부여되는 것은 아닙니다. 자세한 이용 조건은 [LICENSE.md](LICENSE.md)를 확인해 주세요.

Copyright © 2026 [iamchobosalsal](https://github.com/iamchobosalsal). All rights reserved.

## 관련 프로젝트

- [Strata](https://github.com/Niko1221/Strata)
- [LM Studio](https://lmstudio.ai/)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)
- [Telegram Bots](https://core.telegram.org/bots)
- [Discord Developer Portal](https://discord.com/developers/applications)
- [Slack API](https://api.slack.com/)
