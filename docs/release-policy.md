# DC Ring Release Policy

## 1. Purpose

본 문서는 DC Ring 프로젝트의 Android 앱, 펌웨어, OTA 패키지, 매뉴얼 및 기타 배포 파일의 버전 관리와 GitHub Release 운영 규칙을 정의한다.

적용 대상 저장소는 다음과 같다.

```text
DC_RING-Releases
```

이 저장소는 공개 배포 전용 저장소이며, 소스 코드는 별도의 비공개 저장소에서 관리한다.

---

## 2. Release Repository Scope

`DC_RING-Releases`에서는 다음과 같은 파일을 배포할 수 있다.

- PPG-HRV Android APK
- ECG Android APK
- GSR-ACC Logger APK
- Health Tracker APK
- DC Ring Firmware
- MCUboot / MCUmgr OTA Package
- User Manual
- Release Notes
- Compatibility Metadata

소스 코드 전체는 이 저장소에 포함하지 않는다.

APK, firmware ZIP 등의 바이너리 파일은 Git repository에 직접 commit하지 않고 GitHub Release Asset으로 배포하는 것을 원칙으로 한다.

---

## 3. Release Categories

### 3.1 Development Release

개발, 내부 테스트, 연구 및 기능 검증 목적으로 사용하는 버전이다.

GitHub에서 반드시 `Pre-release`로 표시한다.

예:

```text
PPG-HRV Dev v0.1.0+1
```

Development Release는 다음 용도로 사용할 수 있다.

- 팀 내부 테스트
- 기능 검증
- 연구 데이터 수집
- 센서 알고리즘 평가
- BLE 및 OTA 동작 검증
- 앱-펌웨어 호환성 검증

Development Release는 정식 안정성을 보장하지 않는다.

---

### 3.2 Production Release

정식 사용자 사용을 목적으로 배포하는 안정 버전이다.

GitHub에서 일반 Release로 등록한다.

예:

```text
PPG-HRV v1.0.0+21
```

Production Release는 다음 조건을 만족한 후 배포하는 것을 권장한다.

- 주요 기능 검증 완료
- 앱 서명 확인 완료
- 앱 업데이트 설치 확인 완료
- 권장 펌웨어 호환성 확인 완료
- 데이터 저장 및 기존 데이터 호환성 확인 완료
- 주요 BLE 연결 및 재연결 동작 확인 완료

---

## 4. Application ID Policy

dev와 prod는 버전 번호로 구분하지 않는다.

앱 이름과 application ID를 통해 구분한다.

### PPG-HRV

Development:

```text
App Name:
DC Ring PPG-HRV Dev

Application ID:
com.dcircle.dcring.ppghrv.dev
```

Production:

```text
App Name:
DC Ring PPG-HRV

Application ID:
com.dcircle.dcring.ppghrv
```

### Future Applications

ECG:

```text
com.dcircle.dcring.ecg.dev
com.dcircle.dcring.ecg
```

Health Tracker:

```text
com.dcircle.dcring.healthtracker.dev
com.dcircle.dcring.healthtracker
```

---

## 5. Versioning Policy

Flutter 앱의 버전은 `pubspec.yaml` 한 곳에서만 관리한다.

버전 형식은 다음과 같다.

```text
major.minor.patch+build
```

예:

```text
0.1.0+1
0.1.1+2
0.2.0+3
1.0.0+21
```

---

### 5.1 Version Components

`major.minor.patch`는 사용자에게 표시되는 버전이다.

`build`는 Android의 `versionCode`에 대응하는 내부 빌드 번호이다.

예:

```text
version: 0.2.0+3
```

의미:

```text
versionName: 0.2.0
versionCode: 3
```

---

### 5.2 Single Source of Version Truth

dev와 prod flavor가 분리되어 있어도 버전 원본은 하나만 관리한다.

버전 정보는 다음 파일에서만 관리한다.

```text
pubspec.yaml
```

예:

```yaml
version: 0.2.0+3
```

dev와 prod는 동일한 버전을 사용할 수 있다.

예:

```text
DC Ring PPG-HRV Dev
com.dcircle.dcring.ppghrv.dev
0.2.0+3
```

```text
DC Ring PPG-HRV
com.dcircle.dcring.ppghrv
0.2.0+3
```

두 앱은 서로 다른 application ID를 사용하므로 동일한 Android 기기에 함께 설치할 수 있다.

---

## 6. Version Increment Rules

### 6.1 Patch Version

다음과 같은 변경에 사용한다.

- 버그 수정
- 작은 UI 수정
- 기존 기능 개선
- BLE 예외 처리 개선
- 경미한 성능 개선

예:

```text
0.1.0+1 → 0.1.1+2
```

---

### 6.2 Minor Version

의미 있는 기능 추가에 사용한다.

예:

- CSV/JSON 실시간 데이터 저장
- 펌웨어 OTA 기능
- BIOPAC reference 동기화
- GitHub 기반 앱 업데이트
- 새로운 측정 모드
- 새로운 분석 기능

예:

```text
0.1.1+2 → 0.2.0+3
```

---

### 6.3 Major Version

다음과 같은 경우 사용한다.

- 정식 1.0 출시
- 주요 제품 구조 변경
- 사용자 경험의 큰 변화
- 기존 버전과 호환되지 않는 큰 변경
- 제품 수준의 주요 Release

예:

```text
0.9.5+20 → 1.0.0+21
```

---

## 7. Build Number Policy

build 번호는 Android의 `versionCode`에 대응한다.

새로운 APK를 기존 앱 위에 업데이트 설치하려면 새로운 APK의 build 번호가 이전 설치 버전보다 커야 한다.

따라서 다음 원칙을 적용한다.

```text
새로운 APK를 배포할 때마다 build 번호를 증가시킨다.
```

다만 매 commit마다 증가시킬 필요는 없다.

예:

```text
코드 수정만 수행
→ 증가 불필요

로컬 테스트만 수행
→ 증가 불필요

팀원에게 APK 배포
→ 증가 필요

GitHub Release APK 업로드
→ 증가 필요

Production APK 배포
→ 증가 필요
```

---

## 8. Application and Firmware Version Independence

앱 버전과 펌웨어 버전은 독립적으로 관리한다.

예:

```text
PPG-HRV App
Version: 0.2.0+3
```

```text
PPG-HRV Firmware
Version: 0.5.2
```

두 버전이 일치할 필요는 없다.

다만 각 Release에서는 반드시 해당 앱과 권장 펌웨어의 관계를 명시한다.

---

## 9. Application and Firmware Compatibility

DC Ring 앱은 특정 펌웨어와 함께 사용될 수 있으므로 각 Release에 다음 정보를 기록한다.

```text
Application Name
Application Version
Application ID
Recommended Firmware
Minimum Supported Firmware
Firmware Version
Firmware File Name
```

예:

```text
Application:
DC Ring PPG-HRV Dev

Application Version:
0.2.0+3

Application ID:
com.dcircle.dcring.ppghrv.dev

Recommended Firmware:
0.5.2

Minimum Supported Firmware:
0.5.0
```

펌웨어 요구사항이 명확하지 않은 초기 단계에서는 최소 지원 버전을 생략할 수 있다.

---

## 10. Release Unit Policy

기본 Release 단위는 앱 중심으로 구성한다.

예:

```text
Release:
PPG-HRV Dev v0.2.0+3
```

Assets:

```text
DC_RING_PPG_HRV_DEV-v0.2.0+3.apk

DC_RING_FW_PPG_HRV-v0.5.2-dfu_application.zip
```

하나의 앱 Release에 해당 앱과 함께 사용하도록 권장되는 펌웨어를 함께 첨부할 수 있다.

펌웨어가 여러 앱에서 공통으로 사용되거나 독립적으로 배포될 필요가 있는 경우 별도 펌웨어 Release를 만들 수 있다.

---

## 11. File Naming Convention

파일 이름에는 다음 정보를 가능한 한 포함한다.

- 프로젝트
- 앱 또는 펌웨어 종류
- dev 여부
- 버전
- 파일 역할

### PPG-HRV Development APK

```text
DC_RING_PPG_HRV_DEV-v0.1.0+1.apk
```

### PPG-HRV Production APK

```text
DC_RING_PPG_HRV-v1.0.0+21.apk
```

### ECG Development APK

```text
DC_RING_ECG_DEV-v0.1.0+1.apk
```

### PPG-HRV OTA Firmware

```text
DC_RING_FW_PPG_HRV-v0.5.2-dfu_application.zip
```

### ECG OTA Firmware

```text
DC_RING_FW_ECG-v0.3.0-dfu_application.zip
```

---

## 12. Git Tag Convention

### PPG-HRV Development

```text
ppg-hrv-dev-v0.1.0-b1
```

### PPG-HRV Production

```text
ppg-hrv-v1.0.0-b21
```

### ECG Development

```text
ecg-dev-v0.1.0-b1
```

### ECG Production

```text
ecg-v1.0.0-b10
```

### Health Tracker Development

```text
healthtracker-dev-v0.1.0-b1
```

태그에는 가능한 한 앱 종류, dev 여부, 사용자 버전 및 build 번호를 포함한다.

---

## 13. GitHub Release Title Convention

Development Release:

```text
PPG-HRV Dev v0.1.0+1
```

Production Release:

```text
PPG-HRV v1.0.0+21
```

ECG Development Release:

```text
ECG Dev v0.1.0+1
```

---

## 14. Release Asset Policy

배포 파일은 GitHub Release Asset으로 첨부한다.

예:

```text
PPG-HRV Dev v0.1.0+1

Assets:
- DC_RING_PPG_HRV_DEV-v0.1.0+1.apk
- DC_RING_FW_PPG_HRV-v0.5.2-dfu_application.zip
```

필요한 경우 다음 파일도 추가할 수 있다.

```text
compatibility.json
user-manual.pdf
release-notes.pdf
checksums.txt
```

---

## 15. APK Signing Policy

APK 업데이트를 위해 다음 조건이 유지되어야 한다.

```text
동일한 application ID
동일한 signing key
더 큰 versionCode
```

Development APK는 고정된 개발용 signing key로 서명한다.

Production APK는 해당 앱의 고정된 production signing key로 서명한다.

PPG-HRV 예:

```text
Development:
dc_ring_ppghrv_debug.jks
```

```text
Production:
dc_ring_ppghrv_release.jks
```

Production signing key는 앱의 전체 수명 동안 유지해야 한다.

---

## 16. Internal Data Preservation Policy

Android 앱을 기존 앱 위에 업데이트 설치할 경우 일반적으로 기존 내부 데이터는 유지된다.

다음 조건이 필요하다.

```text
동일한 application ID
동일한 signing key
기존 앱을 삭제하지 않음
```

다음 경우 내부 데이터가 제거되거나 접근할 수 없게 될 수 있다.

- 앱 삭제 후 재설치
- application ID 변경
- signing key 변경
- 앱 데이터 초기화
- 저장 구조 변경
- 데이터 migration 오류

측정 데이터와 연구 데이터는 앱 내부 저장소만을 유일한 저장 위치로 사용하지 않는 것을 권장한다.

---

## 17. Release Description Template

각 Release에는 최소한 다음 정보를 작성한다.

```text
Release Name
App Version
Application ID
Recommended Firmware
Changes
Installation Notes
Known Issues
```

예:

```markdown
# PPG-HRV Dev v0.1.0+1

## Application

App Name:
DC Ring PPG-HRV Dev

Application ID:
com.dcircle.dcring.ppghrv.dev

Version:
0.1.0+1

## Compatible Firmware

Firmware:
DC Ring PPG-HRV Firmware

Version:
0.5.2

## Changes

- Initial development release
- Dev and production flavors separated
- Development signing key applied

## Installation

기존 내부 데이터를 유지하려면 기존 앱을 삭제하지 않고 APK를 업데이트 설치한다.

## Notes

This is a development pre-release for testing purposes.
```

---

## 18. Development Release Policy

Development APK는 GitHub `Pre-release`로 배포한다.

Development Release에는 다음 사항을 명확히 표시한다.

```text
Development
Pre-release
Testing purpose
Not guaranteed stable
```

필요한 경우 팀원, 연구 참여자 또는 외부 테스트 사용자에게 직접 Release 링크를 제공할 수 있다.

---

## 19. Production Release Policy

Production APK는 GitHub 일반 Release로 배포한다.

Production Release 전에는 다음을 확인한다.

- production signing key 사용 여부
- application ID 확인
- versionCode 증가 여부
- 기존 버전 업데이트 설치 가능 여부
- 앱 내부 데이터 유지 여부
- 권장 펌웨어 호환성
- 주요 BLE 기능
- 주요 데이터 저장 기능

---

## 20. First Planned Release

현재 첫 PPG-HRV Development Release의 기준은 다음과 같다.

```text
Release Title:
PPG-HRV Dev v0.1.0+1
```

```text
Tag:
ppg-hrv-dev-v0.1.0-b1
```

```text
Application ID:
com.dcircle.dcring.ppghrv.dev
```

```text
APK:
DC_RING_PPG_HRV_DEV-v0.1.0+1.apk
```

펌웨어 파일은 실제 호환 펌웨어 버전을 확인한 후 다음 형식으로 추가한다.

```text
DC_RING_FW_PPG_HRV-vX.Y.Z-dfu_application.zip
```

---

## 21. Summary

DC Ring Release 운영의 기본 원칙은 다음과 같다.

```text
소스 저장소는 private으로 유지한다.
```

```text
배포 파일은 DC_RING-Releases public 저장소에서 제공한다.
```

```text
Development APK는 Pre-release로 배포한다.
```

```text
Production APK는 일반 Release로 배포한다.
```

```text
앱 버전과 펌웨어 버전은 독립적으로 관리한다.
```

```text
각 Release에서는 앱과 권장 펌웨어의 매칭 관계를 명시한다.
```

```text
Flutter 앱 버전은 pubspec.yaml 하나에서 관리한다.
```

```text
새로운 APK 배포 시 build 번호를 증가시킨다.
```

```text
APK 업데이트를 위해 application ID와 signing key를 유지한다.
```
