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

### Android Applications

- PPG-HRV Android APK
- ECG Android APK
- GSR-ACC Logger APK
- Health Tracker APK

### Firmware

- PPG-HRV Firmware
- ECG Firmware
- GSR-ACC Firmware
- 기타 DC Ring Firmware
- MCUboot / MCUmgr OTA Package

### Documentation and Metadata

- User Manual
- Release Notes
- Compatibility Metadata
- Checksums
- 기타 배포 관련 문서

소스 코드 전체는 이 저장소에 포함하지 않는다.

APK, firmware ZIP 등의 바이너리 파일은 Git repository에 직접 commit하지 않고 GitHub Release Asset으로 배포하는 것을 원칙으로 한다.

---

## 3. Core Release Principle

DC Ring 프로젝트의 앱과 펌웨어는 서로 독립적인 Release 단위로 관리한다.

다음 두 Release는 별개이다.

```text
PPG-HRV Dev App v0.2.0+3
```

```text
PPG-HRV Firmware v0.5.2
```

앱 버전과 펌웨어 버전은 독립적으로 증가한다.

따라서 다음 상황이 모두 가능하다.

### Firmware Only Update

```text
Before:
App      0.2.0+3
Firmware 0.5.2

After:
App      0.2.0+3
Firmware 0.5.3
```

이 경우 앱 Release를 다시 만들지 않는다.

새로운 펌웨어 Release만 생성한다.

### Application Only Update

```text
Before:
App      0.2.0+3
Firmware 0.5.3

After:
App      0.2.1+4
Firmware 0.5.3
```

이 경우 펌웨어 Release를 다시 만들지 않는다.

새로운 앱 Release만 생성한다.

### Both Updated

```text
Before:
App      0.2.0+3
Firmware 0.5.3

After:
App      0.3.0+4
Firmware 0.6.0
```

이 경우 각각 독립적인 앱 Release와 펌웨어 Release를 생성한다.

---

## 4. Release Categories

### 4.1 Application Development Release

개발, 내부 테스트, 연구 및 기능 검증 목적으로 사용하는 Android 앱 버전이다.

GitHub에서 `Pre-release`로 표시한다.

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

### 4.2 Application Production Release

정식 사용자 사용을 목적으로 배포하는 안정된 Android 앱 버전이다.

GitHub에서 일반 `Release`로 등록한다.

예:

```text
PPG-HRV v1.0.0+21
```

Production Release는 다음 조건을 만족한 후 배포하는 것을 권장한다.

- 주요 기능 검증 완료
- 앱 서명 확인 완료
- 앱 업데이트 설치 확인 완료
- 데이터 저장 및 기존 데이터 호환성 확인 완료
- 주요 BLE 연결 및 재연결 동작 확인 완료
- 권장 펌웨어 호환성 확인 완료

---

### 4.3 Firmware Release

펌웨어는 Android 앱과 별개의 독립 Release로 관리한다.

예:

```text
PPG-HRV Firmware v0.5.2
```

Firmware Release는 다음과 같은 변경 시 생성할 수 있다.

- 센서 동작 변경
- BLE 프로토콜 변경
- 데이터 패킷 변경
- 샘플링 설정 변경
- 전력 소비 개선
- 버그 수정
- OTA 관련 변경
- MCUboot / SMP 관련 변경
- 안정성 개선

Firmware Release는 앱 버전 변경 여부와 관계없이 독립적으로 생성할 수 있다.

---

## 5. Application ID Policy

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

## 6. Application Versioning Policy

Flutter 앱의 버전은 각 앱의 `pubspec.yaml` 한 곳에서 관리한다.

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

### 6.1 Version Components

`major.minor.patch`는 사용자에게 표시되는 앱 버전이다.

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

### 6.2 Single Source of Version Truth

동일 앱의 dev와 prod flavor가 분리되어 있어도 버전 원본은 하나만 관리한다.

PPG-HRV 앱의 버전 정보는 다음 파일에서 관리한다.

```text
DC_RING-APP/pubspec.yaml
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

## 7. Application Version Increment Rules

### 7.1 Patch Version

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

### 7.2 Minor Version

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

### 7.3 Major Version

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

## 8. Application Build Number Policy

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

## 9. Firmware Versioning Policy

펌웨어 버전은 앱 버전과 독립적으로 관리한다.

권장 버전 형식은 다음과 같다.

```text
major.minor.patch
```

예:

```text
0.1.0
0.1.1
0.2.0
1.0.0
```

펌웨어 버전은 해당 펌웨어 소스 저장소를 기준으로 관리한다.

앱 버전이 변경되지 않았더라도 펌웨어가 변경되면 새로운 펌웨어 버전을 부여할 수 있다.

예:

```text
PPG-HRV App:
0.2.0+3

PPG-HRV Firmware:
0.5.2 → 0.5.3
```

---

## 10. Application and Firmware Version Independence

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

두 버전은 서로 일치할 필요가 없다.

앱과 펌웨어 중 어느 한쪽만 변경될 수 있으며, 변경된 구성요소만 새로운 Release를 생성한다.

---

## 11. Application and Firmware Compatibility

앱과 펌웨어는 독립적으로 배포하지만 서로 호환 관계를 가질 수 있다.

앱 Release에는 필요에 따라 다음 정보를 기록한다.

```text
Application Name
Application Version
Application ID
Recommended Firmware
Minimum Supported Firmware
Protocol Version
Known Compatibility Issues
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
0.5.3

Minimum Supported Firmware:
0.5.1
```

펌웨어 Release에도 필요에 따라 다음 정보를 기록할 수 있다.

```text
Firmware Name
Firmware Version
Compatible Applications
Minimum Application Version
Protocol Version
Known Compatibility Issues
```

초기 단계에서 호환 범위가 명확하지 않은 경우 일부 항목은 생략할 수 있다.

---

## 12. Compatibility Metadata

향후 앱과 펌웨어의 호환 관계를 자동으로 확인해야 할 경우 `compatibility.json`을 사용할 수 있다.

예:

```json
{
  "product": "ppg-hrv",
  "app": {
    "recommendedVersion": "0.2.0+3"
  },
  "firmware": {
    "recommendedVersion": "0.5.3",
    "minimumVersion": "0.5.1"
  }
}
```

초기 수동 배포 단계에서는 Release description만으로 호환성을 관리할 수 있다.

자동 업데이트 및 OTA 자동 확인 기능을 구현할 때 구조화된 metadata 도입을 검토한다.

---

## 13. Release Unit Policy

앱과 펌웨어를 각각 독립적인 Release 단위로 관리한다.

### Application Release

예:

```text
Release:
PPG-HRV Dev v0.2.0+3
```

Assets:

```text
DC_RING_PPG_HRV_DEV-v0.2.0+3.apk
```

### Firmware Release

예:

```text
Release:
PPG-HRV Firmware v0.5.3
```

Assets:

```text
DC_RING_FW_PPG_HRV-v0.5.3-dfu_application.zip
```

앱과 펌웨어를 하나의 Release에 필수적으로 함께 첨부하지 않는다.

각각의 변경 주기와 버전에 따라 독립적으로 Release를 생성한다.

---

## 14. File Naming Convention

파일 이름에는 다음 정보를 가능한 한 포함한다.

- 프로젝트
- 앱 또는 펌웨어 종류
- development 여부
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

## 15. Git Tag Convention

### PPG-HRV Development App

```text
ppg-hrv-app-dev-v0.1.0-b1
```

### PPG-HRV Production App

```text
ppg-hrv-app-v1.0.0-b21
```

### PPG-HRV Firmware

```text
ppg-hrv-fw-v0.5.2
```

### ECG Development App

```text
ecg-app-dev-v0.1.0-b1
```

### ECG Production App

```text
ecg-app-v1.0.0-b10
```

### ECG Firmware

```text
ecg-fw-v0.3.0
```

### Health Tracker Development App

```text
healthtracker-app-dev-v0.1.0-b1
```

태그에는 가능한 한 제품 종류, 배포 대상, 버전 및 필요한 경우 build 번호를 포함한다.

---

## 16. GitHub Release Title Convention

### PPG-HRV Development App

```text
PPG-HRV Dev v0.1.0+1
```

### PPG-HRV Production App

```text
PPG-HRV v1.0.0+21
```

### PPG-HRV Firmware

```text
PPG-HRV Firmware v0.5.2
```

### ECG Development App

```text
ECG Dev v0.1.0+1
```

### ECG Firmware

```text
ECG Firmware v0.3.0
```

---

## 17. Release Asset Policy

배포 파일은 GitHub Release Asset으로 첨부한다.

### App Release Example

```text
PPG-HRV Dev v0.1.0+1

Assets:
- DC_RING_PPG_HRV_DEV-v0.1.0+1.apk
```

### Firmware Release Example

```text
PPG-HRV Firmware v0.5.2

Assets:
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

## 18. APK Signing Policy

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

## 19. Internal Data Preservation Policy

Android 앱을 기존 앱 위에 업데이트 설치할 경우 일반적으로 기존 내부 데이터는 유지된다.

다음 조건이 필요하다.

```text
동일한 application ID
동일한 signing key
더 큰 versionCode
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

## 20. Application Release Description Template

각 앱 Release에는 최소한 다음 정보를 작성한다.

```text
Release Name
Application Version
Application ID
Recommended Firmware
Minimum Supported Firmware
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

## Firmware Compatibility

Recommended Firmware:
0.5.2

Minimum Supported Firmware:
Not specified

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

## 21. Firmware Release Description Template

각 펌웨어 Release에는 최소한 다음 정보를 작성한다.

```text
Release Name
Firmware Version
Firmware Type
Compatible Applications
Minimum Application Version
Protocol Changes
Changes
OTA File
Known Issues
```

예:

```markdown
# PPG-HRV Firmware v0.5.2

## Firmware

Firmware Name:
DC Ring PPG-HRV Firmware

Version:
0.5.2

OTA File:
DC_RING_FW_PPG_HRV-v0.5.2-dfu_application.zip

## Application Compatibility

Recommended Application:
PPG-HRV Dev v0.1.0+1

Minimum Application Version:
Not specified

## Changes

- Initial public firmware release
- MCUboot / MCUmgr OTA support
- PPG and ACC data streaming support

## Notes

Use this firmware with a compatible PPG-HRV application.
```

---

## 22. Development Application Release Policy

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

## 23. Production Application Release Policy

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

## 24. Firmware Release Policy

펌웨어 Release 전에는 다음 사항을 확인한다.

- 펌웨어 version 확인
- 대상 링 하드웨어 확인
- OTA ZIP 파일 검증
- MCUboot / MCUmgr 업데이트 가능 여부
- 주요 센서 동작 확인
- BLE 연결 및 데이터 전송 확인
- 호환 앱 확인
- 프로토콜 변경 여부 확인

펌웨어가 앱과 독립적으로 변경된 경우 펌웨어 Release만 생성한다.

앱 버전이 변경되지 않았다는 이유로 펌웨어 Release를 생략하지 않는다.

---

## 25. First Planned Application Release

현재 첫 PPG-HRV Development App Release의 기준은 다음과 같다.

```text
Release Title:
PPG-HRV Dev v0.1.0+1
```

```text
Tag:
ppg-hrv-app-dev-v0.1.0-b1
```

```text
Application ID:
com.dcircle.dcring.ppghrv.dev
```

```text
APK:
DC_RING_PPG_HRV_DEV-v0.1.0+1.apk
```

---

## 26. First Planned Firmware Release

첫 PPG-HRV Firmware Release는 실제 펌웨어 version을 기준으로 생성한다.

예:

```text
Release Title:
PPG-HRV Firmware v0.5.2
```

```text
Tag:
ppg-hrv-fw-v0.5.2
```

```text
OTA File:
DC_RING_FW_PPG_HRV-v0.5.2-dfu_application.zip
```

실제 버전 번호는 펌웨어 소스와 빌드 결과를 기준으로 확정한다.

---

## 27. Summary

DC Ring Release 운영의 기본 원칙은 다음과 같다.

```text
소스 저장소는 private으로 유지한다.
```

```text
배포 파일은 DC_RING-Releases public 저장소에서 제공한다.
```

```text
앱과 펌웨어는 독립적인 Release 단위로 관리한다.
```

```text
앱 버전과 펌웨어 버전은 독립적으로 증가한다.
```

```text
Development APK는 Pre-release로 배포한다.
```

```text
Production APK는 일반 Release로 배포한다.
```

```text
펌웨어는 앱 버전 변경 여부와 관계없이 독립적으로 Release할 수 있다.
```

```text
각 Release에는 필요한 경우 앱과 펌웨어의 호환 관계를 기록한다.
```

```text
Flutter 앱 버전은 각 앱의 pubspec.yaml에서 관리한다.
```

```text
새로운 APK 배포 시 build 번호를 증가시킨다.
```

```text
APK 업데이트를 위해 application ID와 signing key를 유지한다.
```
