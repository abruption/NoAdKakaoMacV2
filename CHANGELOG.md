# 변경 내역

## 0.1.6 진단 개선

- 준비 단계의 앱 확인 실패 범주 세분화
- 안전하게 관측 가능한 카카오톡 버전·빌드 기록 및 신고 JSON 스키마 3 지원
- 앱 빌드 13, 배포 파일 `NoAdKakaoMacV2-0.1.6-universal.dmg`

[0.1.6 릴리즈 노트](https://github.com/abruption/NoAdKakaoMacV2/releases/tag/v0.1.6)

## 0.1.5 유지보수 업데이트

- 준비 중 종료 요청에 따른 정상 취소와 설치 실패 구분
- 준비 실패 진단 세분화, 문제 신고용 JSON 상세 코드 추가
- 앱 빌드 12, 배포 파일 `NoAdKakaoMacV2-0.1.5-universal.dmg`

[0.1.5 릴리즈 노트](https://github.com/abruption/NoAdKakaoMacV2/releases/tag/v0.1.5)

## 0.1.4 보안 업데이트

- Go 1.26.12로 빌드해 표준 라이브러리의 보안 수정 3건(`GO-2026-7049`, `GO-2026-7051`, `GO-2026-7052`) 반영
- 로그인 연결 도우미 종료 시 마지막 진단 안내를 보존하고, 연결 해제 후 진행 상태가 연결 정리 안내를 덮는 문제 수정
- 앱 빌드 11, 배포 파일 `NoAdKakaoMacV2-0.1.4-universal.dmg`

[0.1.4 릴리즈 노트](https://github.com/abruption/NoAdKakaoMacV2/releases/tag/v0.1.4)

## 0.1.3 보안 업데이트

- Go 1.26.11로 빌드해 Go 표준 라이브러리의 [GO-2026-6859](https://pkg.go.dev/vuln/GO-2026-6859) 수정분 반영
- 앱 빌드 10, 배포 파일 `NoAdKakaoMacV2-0.1.3-universal.dmg`

## 0.1.2 정식 릴리즈

- 내부 Go 실행 파일을 Go 1.26.10으로 빌드해 표준라이브러리 보안 패치 반영
- 배포 전 검사 절차 보완
- 앱 빌드 9, 배포 파일 `NoAdKakaoMacV2-0.1.2-universal.dmg`
- 사용 메뉴와 로그인 연결 흐름은 이전 버전과 동일

### 검증 상태

0.1.2 유니버설 앱은 Apple Silicon(macOS 26)과 Intel(macOS 15)의 자동 시험과 동일 앱 기본 실행을 통과했습니다. 실제 패키지에 포함된 양쪽 Go 실행 파일의 알려진 취약점 검사, 서명과 내부 해시, DMG 체크섬·이미지 무결성도 확인했습니다.

로그인 연결 도우미는 최대 5분 동안 실행됩니다. 실제 로그인·설치·복구 전반과 다른 macOS 버전의 호환성은 추가 검증이 필요합니다.

## 0.1.1 정식 릴리즈

- Apple Silicon·Intel을 함께 포함하는 유니버설 앱과 DMG 구성
- 메뉴에서 로그인 연결 준비·연결 해제·연결 복구 제공
- 문제 신고용 JSON 파일 저장
- 메뉴·안내 문구 정리와 독자 앱 아이콘 적용
- 연결 해제 후 보안 설정 정리가 끝나지 않던 오류 수정

### 확인한 범위

Apple Silicon(macOS 26)과 Intel(macOS 15)에서 자동 시험과 기본 실행을 확인했습니다. Intel 검증에는 Apple Silicon에서 만든 동일한 유니버설 앱을 사용했습니다.

로그인 연결 도우미는 최대 5분 동안 실행되며, 로그인 후에는 연결을 해제하거나 V2를 종료할 수 있습니다. 실제 로그인·설치·복구 전반과 다른 macOS 버전의 호환성은 추가 검증이 필요합니다.
