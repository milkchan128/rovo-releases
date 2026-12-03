# Rovo 배포 채널

Rovo(로보) Windows 게임 녹화 앱의 설치 파일과 자동 업데이트가 이 저장소의 **Releases**를 씁니다.
소스 코드는 비공개 저장소에 있습니다.

## 설치

1. [최신 릴리스](../../releases/latest)에서 **`rovo-<버전>-setup.exe`**를 받아 실행합니다.
2. 관리자 권한 없이 `%LOCALAPPDATA%\Programs\Rovo`에 설치되고 시작 메뉴에 Rovo가 생깁니다.

처음 실행할 때 Windows SmartScreen 경고가 뜨면 **추가 정보 → 실행**을 눌러 주세요.
지우려면 Windows 설정 > 앱 > 설치된 앱에서 Rovo를 제거합니다.

영상·클립은 `동영상\Rovo`, 설정과 보관함 DB는 `%APPDATA%\Rovo`에 저장되어 업데이트하거나 앱을 지워도 남습니다.
설치 없이 쓰고 싶으면 `rovo-<버전>-win64.zip`을 원하는 폴더에 풀고 `rovo.exe`를 실행해도 됩니다.

## 자동 업데이트와 서명

- 앱은 켤 때와 6시간마다 최신 릴리스를 확인하고, 새 버전이 있으면 왼쪽 메뉴에 "새로운 업데이트가 있습니다!" 버튼을 띄웁니다. 누르면 바로 받아 설치하고 다시 켜집니다. 녹화 중에는 설치하지 않습니다.
- 업데이트 패키지(`.zip`)는 배포자 ed25519 키로 서명되어 있고(`.zip.sig`), 앱에 들어 있는 공개키로 확인되지 않으면 설치하지 않습니다.

공개키: `c8b7e408623bf0731d7a8c4e6eb05dbfebccaff3bfe8494fc0ca1d2c6f29d6eb`

## 함께 배포하는 구성 요소

- FFmpeg (LGPL v3) — https://ffmpeg.org · 빌드: https://github.com/BtbN/FFmpeg-Builds
- Pretendard (SIL OFL 1.1), Lucide 아이콘 (ISC)

powered by mlkc-studio
