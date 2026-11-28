# 삼뚝 (Samtuk) — Apple Silicon Mac · Android 무서버 로컬 연속성 소프트웨어

[English README](README.md)

**Apple Silicon macOS와 Android를 클라우드 서버 없이 같은 Wi-Fi에서 종단간 암호화로 연결하는 로컬 연속성 제품입니다. 전체 제품·기술·소스코드 통매각 협의를 진행하고 있습니다.**

- **매각 희망가**: **$2,900 USD (협상 가능)**
- **현재 단계**: 출시 전(Pre-launch) 실기기 검증 완료 (**실사용자 0명 · 매출 $0 · 고정 서버비 $0**)
- **공개 저장소 범위**: 본 저장소는 매각 홍보용 제품 소개, 검증된 성능 수치, 실제 설치본 UI 스크린샷 및 85초 1080p 실기기 기능 시연 영상만 공개합니다. **전체 소스코드, 설치 파일(APK·DMG), 인계 ZIP, 암호화·통신 프로토콜 상세 구현, 내부 권리 검증 보고서 및 오픈소스 라이선스는 공개하지 않습니다.**

---

## 1080p 실제 기능 작동 시연 영상 (85초 · Mac ↔ Galaxy 동시 촬영)

**Apple Silicon macOS**와 **Samsung Galaxy `SM-F971N` (Android 17)** 실제 설치본을 나란히 배치하여 촬영한 **85초 1080p 실제 기능 시연 영상**입니다(영문 자막, 클릭·터치 표시, 테스트 더미 데이터만 사용):

[![삼뚝 1080p 실제 기능 시연 영상 보기](screenshots/00_demo_poster.png)](media/samtuk_demo_1080p.mp4)

- **시연 영상 파일**: [`media/samtuk_demo_1080p.mp4`](media/samtuk_demo_1080p.mp4) *(1920×1080 · 30 fps · H.264 MP4)*
- **구간별 실제 시연 내용**:
  - `0:00 – 0:05` — Samtuk 제품 소개
  - `0:05 – 0:15` — QR 코드 페어링, 양쪽 기기 6자리 확인 코드 승인 및 암호화 연결 완료
  - `0:15 – 0:30` — Galaxy 복사 → Mac 붙여넣기 및 Mac 복사 → Galaxy 붙여넣기 양방향 클립보드
  - `0:30 – 0:45` — 드롭존(Drop Zone)을 통한 원본 이미지 및 파일 양방향 전송
  - `0:45 – 0:55` — Android 백그라운드 자동 클립보드 동기화 (수동 전송 버튼 없이 즉시 Mac 붙여넣기)
  - `0:55 – 1:10` — 다중 기기 관리, 전송 대상 선택 및 실시간 알림 연동(Notification Sync)
  - `1:10 – 1:25` — 신규 네이티브 UI, 라이트·다크 모드 즉시 전환 및 주요 제품 강점

---

## 실제 설치본 UI 스크린샷 (영문 · 라이트/다크 모드 · Mac 수신기 UI 포함)

아래 모든 스크린샷은 최신 패치가 적용된 **Apple Silicon macOS (`v1.0.0-rc2`)** 및 **Samsung Galaxy `SM-F971N` (Android 17, `v1.0.0-rc2`)** 실제 연결 환경에서 직접 촬영했습니다. 디자인 시안이나 가짜 데이터를 사용하지 않았습니다.

### Apple Silicon macOS — 제어 센터 (라이트 · 다크 모드)

| 홈 (라이트 · 연결됨) | 홈 (다크 · 연결됨) |
|---|---|
| ![macOS Home Light](screenshots/01_macos_home_light_en.png) | ![macOS Home Dark](screenshots/02_macos_home_dark_en.png) |

| 기기 관리 (라이트) | 파일 전송 · 드롭존 · 드라이브 (라이트) |
|---|---|
| ![macOS Devices Light](screenshots/03_macos_devices_light_en.png) | ![macOS Transfer Light](screenshots/04_macos_transfer_light_en.png) |

| 설정 (라이트) | 설정 (다크) |
|---|---|
| ![macOS Settings Light](screenshots/05_macos_settings_light_en.png) | ![macOS Settings Dark](screenshots/06_macos_settings_dark_en.png) |

### Apple Silicon macOS — 수신기 UI (메뉴 막대 · 드롭존 · 알림 연동 센터)

| 메뉴 막대 수신기 UI | 드롭존 수신기 (실제 수신 파일) | 알림 연동 수신기 센터 |
|---|---|---|
| ![macOS Menu Bar Receiver](screenshots/07_macos_receiver_menubar_light_en.png) | ![macOS Drop Zone Receiver](screenshots/08_macos_receiver_dropzone_light_en.png) | ![macOS Notifications Receiver](screenshots/09_macos_receiver_notices_light_en.png) |

### Android (`SM-F971N` · Android 17) — One UI 스타일 네이티브 화면 (라이트 · 다크)

| 홈 (라이트) | 홈 (다크) | 전송 | 드롭존 (실시간 연결) |
|---|---|---|---|
| ![Android Home Light](screenshots/11_android_home_light_en.png) | ![Android Home Dark](screenshots/12_android_home_dark_en.png) | ![Android Transfer Light](screenshots/13_android_transfer_light_en.png) | ![Android Drop Zone Light](screenshots/14_android_dropzone_light_en.png) |

| 기기 관리 · 자동 동기화 | 설정 (라이트) | 설정 (다크) |
|---|---|---|
| ![Android Devices & Sync](screenshots/15_android_devices_sync_light_en.png) | ![Android Settings Light](screenshots/16_android_settings_light_en.png) | ![Android Settings Dark](screenshots/17_android_settings_dark_en.png) |

---

## 주요 기능

- **IP·키 입력 없는 간편 최초 연결**: 같은 Wi-Fi에서 QR 코드 스캔 또는 주변 Mac 자동 찾기 + 6자리 일회용 인증번호와 양쪽 기기 6자리 확인 코드 승인으로 암호화 키를 자동 생성·저장합니다.
- **로컬 Wi-Fi 종단간 암호화 클립보드 동기화**: ADB·루팅·Shizuku·외부 클라우드 서버 없이 텍스트와 원본 이미지를 양방향 동기화합니다. macOS Keychain·Android Keystore 하드웨어 보호 및 은행·결제·인증·비밀번호 앱과 민감 클립보드 자동 차단 기능을 포함합니다.
- **다중 기기 연결 및 격리**:
  - **7일 평가 체험 모드** (결제 불필요): **스마트폰 최대 2대 · Mac 최대 3대** 동시 연결, 기기별 독립 암호화 및 데이터 격리, 전송 대상 선택, 개별 기기 연결 해제, 중복 전송 방지, 자동 재연결을 지원합니다.
  - **정식 Plus 기기 등록 정책 유지**: 구성원당 스마트폰 최대 2대 · 태블릿/Mac 최대 4대.
- **대용량 파일·폴더 드롭존 및 Finder 드라이브**: 중단 재개와 무결성 검증을 지원하는 대용량 파일·폴더 전송 및 macOS Finder(`File Provider`) ↔ Android 폴더(SAF) 양방향 읽기·쓰기.
- **원격 카메라 / PDF 스캔 및 알림 답장**: 스마트폰 승인 후 사진 촬영·PDF 문서 스캔, 웹페이지·파일 이어보기, 알림 연동 및 빠른 답장(Direct 빌드).
- **3개 언어 현지화 및 클린 배포 구조**:
  - 한국어·영어·일본어(`KO / EN / JA`) 완전 지원 및 모든 언어에서 `Language` 고정 명칭(`System Default / 한국어 / English / 日本語`) 유지.
  - **Google Play 정책 준수 빌드**(API 36, 접근성·알림 리스너 물리적 제외)와 **직접 배포용 Direct 빌드** 분리.
  - 오프라인 라이선스 검증·7일 체험·서명 업데이트 검증 구조 내장.
  - **GPL / AGPL / LGPL / MPL / SSPL 의존성 0건**, Android 제3자 Java 라이브러리 0건, 외부 폰트·아이콘·이미지 0건.

---

## 검증된 성능 및 자원 사용량

**Samsung Galaxy `SM-F971N` (Android 17)** ↔ **Apple Silicon macOS** 로컬 Wi-Fi 실기기 측정 및 Mac 3대·스마트폰 2대 격리 다중 인스턴스 검증 결과입니다:

| 항목 | 측정 결과 |
|---|---|
| QR 간편 페어링 완료 (실기기) | **2.39초** |
| 6자리 코드 페어링 완료 (실기기) | **7.04초** |
| 연결 끊김 후 자동 재연결 (실기기) | **1.90초** |
| 암호화 클립보드 실시간 전송 지연 (20회 연속) | **p50 0.2 ms · p95 7.9 ms** |
| 드롭존 폴더 전송 (실기기) | **29.7 ms** |
| 다중 원본 이미지 일괄 전송 (실기기) | **132.6 ms** |
| macOS 전체 프로세스 트리 유휴·연결 평균 CPU / RSS | **0.22% CPU · 118.96 MB RSS** |
| Android 백그라운드 유휴 CPU / 메모리(PSS) | **0.0% CPU · 25.3~34.5 MB PSS** |
| 연속 전송 20회 + 재연결 3회 전후 메모리 변화 | **Android -324 KB · macOS +64 KB** (누수 미관측) |
| Android APK 크기 (외부 Java 라이브러리 0건) | **약 267 KB** (Direct) · **약 231 KB** (Google Play API 36) |
| Mac 3대 · 스마트폰 2대 다중 연결 검증 *(격리 다중 인스턴스)* | **9 / 9 항목 통과** (키 격리·대상 선택·중복 방지·개별 해제·재연결) |

---

## 지원 플랫폼

| 플랫폼 | 요구 사항 |
|---|---|
| **macOS** | Apple Silicon (M1 / M2 / M3 / M4), macOS 14 이상 |
| **Android** | Android 10 ~ 17 (API 29 ~ 37), 일반 스마트폰 및 Galaxy 폴더블 |
| **네트워크** | 동일 로컬 Wi-Fi (고정 클라우드 서버 비용 $0) |

---

## 매각 조건 및 문의 안내

- **매각 희망가**: **$2,900 USD (협상 가능)**
- **비공개 평가판 제공**: 진지한 인수 검토 시 별도 협의 하에 바이너리 전용 7일 테스트 패키지(macOS DMG + Android Direct APK + 한·영·일 안내서)를 비공개로 제공할 수 있습니다.
- **인수 시 비공개 인계 범위**: 클린 소스코드 스냅샷(Android Direct/Play, Apple Silicon macOS 앱·확장·헬퍼, 선택형 릴레이 참조 구현, 빌드 스크립트, 자동화 테스트 스위트), 무서명 검증 빌드, 아키텍처·운영 인계 문서, SBOM·제3자 고지 및 실사 문서.
- **투명 고지**: 출시 전 기술 자산으로 실사용자 0명·매출 $0·등록 특허/상표 0건이며, Apple Developer ID 서명/공증 및 Google Play Console 계정·패키지 ID는 매수인이 준비해야 합니다. AS-IS 조건 및 매도인 비상업적 개인 사용 권리 유보 조건을 포함한 투명한 고지 기반으로 협의합니다.
- **매각 문의**: 본 GitHub 저장소의 Issues 또는 연결된 매각 등록 페이지를 통해 문의해 주세요.

---

## 저작권 안내

**Copyright © 2026 Samtuk. All Rights Reserved.**  
본 저장소의 어떠한 내용도 오픈소스 라이선스로 배포되지 않습니다. 자세한 내용은 [`LICENSE`](LICENSE)를 참고하세요.
