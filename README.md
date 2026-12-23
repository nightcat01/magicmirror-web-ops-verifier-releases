# 사이트 점검 공식 설치 파일

이 저장소는 MagicMirror 사이트 점검(웹 운영 검증) 플러그인의 공식 설치 파일과 배포 이력을 제공합니다.

## 현재 공개된 제한 베타

- 버전: [0.1.9](https://github.com/nightcat01/magicmirror-web-ops-verifier-releases/releases/tag/v0.1.9) (Pre-release)
- 지원 환경: Windows x64 · Codex
- Node.js: `>=22.13.0 <23` 또는 `>=23.4.0`
- 소스 커밋: `db372b30cd5cc2962a9685f23069655d4a76f0d6`
- 코드 서명: 없음

[다운로드 및 설치 안내](https://magicmirror-platform.vercel.app/downloads#web-ops-verifier)에서 설치 파일과 주의사항을 확인하세요. 기존 설치본의 갱신은 해당 버전의 배포 안내를 따르세요.

실제 호스트·계정·실사이트 보고서 검증은 별도 확인 대상이며, 이 배포는 정식 출시를 의미하지 않습니다.

## 파일 검증

설치 전 해당 릴리스에서 제공되는 `.sha256` 파일과 다운로드한 파일의 SHA-256을 비교하세요. Windows PowerShell에서는 `Get-FileHash -Algorithm SHA256 <다운로드한 파일>`로 확인할 수 있습니다. 값이 다르면 설치하지 마세요.

[전체 배포 이력](https://github.com/nightcat01/magicmirror-web-ops-verifier-releases/releases)
