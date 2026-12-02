# Rovo 배포 채널

Rovo(로보) Windows 게임 녹화 앱의 설치 파일과 자동 업데이트가 이 저장소의 **Releases**를 씁니다.
소스 코드는 비공개 저장소에 있습니다.

## 설치

1. [Releases](../../releases/latest)에서 `rovo-<버전>-win64.zip`을 받습니다.
2. 원하는 폴더(예: `%LOCALAPPDATA%\Programs\Rovo`)에 풀고 `rovo.exe`를 실행합니다.

영상·클립은 `동영상\Rovo`, 설정과 보관함 DB는 `%APPDATA%\Rovo`에 저장되어 업데이트해도 바뀌지 않습니다.

## 자동 업데이트와 서명

- 앱은 하루 한 번 최신 릴리스를 확인해 받아 두고, 다음에 실행할 때 적용합니다. 녹화·저장 중에는 설치하거나 재시작하지 않습니다.
- 모든 패키지는 배포자 ed25519 키로 서명되어 있고(`.zip.sig`), 앱에 들어 있는 공개키로 확인되지 않으면 설치하지 않습니다.

공개키: `c8b7e408623bf0731d7a8c4e6eb05dbfebccaff3bfe8494fc0ca1d2c6f29d6eb`

## 함께 배포하는 구성 요소

- FFmpeg (LGPL v3) — https://ffmpeg.org · 빌드: https://github.com/BtbN/FFmpeg-Builds
- Pretendard (SIL OFL 1.1), Lucide 아이콘 (ISC)

powered by mlkc-studio
