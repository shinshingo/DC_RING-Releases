# DC_RING-Releases

DC Ring 프로젝트의 공식 공개 배포 저장소이다.

이 저장소는 DC Ring 관련 Android 앱, 링 펌웨어, OTA 패키지, 사용자 매뉴얼 및 기타 배포 파일을 공개적으로 제공하기 위해 사용한다.

소스 코드는 별도의 비공개 저장소에서 관리하며, 이 저장소에는 사용자가 직접 설치하거나 업데이트하는 데 필요한 배포 결과물만 제공한다.

---

## Available Releases

현재 다음과 같은 배포 파일을 제공할 수 있다.

### Android Applications

- PPG-HRV Android App
- ECG Android App
- GSR-ACC Logger App
- Health Tracker App

### Ring Firmware

- PPG-HRV Firmware
- ECG Firmware
- GSR-ACC Firmware
- 기타 DC Ring 전용 Firmware
- MCUboot / MCUmgr OTA Package

### Documentation and Metadata

- User Manual
- Release Notes
- Compatibility Information
- Checksums
- Compatibility Metadata

실제 지원 범위는 각 Release에 따라 다를 수 있다.

---

## Repository Purpose

이 저장소의 주요 목적은 다음과 같다.

1. Android APK 공개 배포
2. DC Ring 펌웨어 및 OTA 패키지 공개 배포
3. 앱과 펌웨어를 독립적으로 버전 관리
4. 앱과 펌웨어의 호환 관계 기록
5. 개발 버전과 정식 버전 구분
6. 팀원 및 외부 테스트 사용자의 간편한 다운로드 지원
7. 향후 앱 자동 업데이트 및 펌웨어 OTA 업데이트를 위한 배포 기반 제공

---

## Independent App and Firmware Releases

DC Ring 프로젝트에서는 앱과 펌웨어를 각각 독립적인 Release 단위로 관리한다.

예를 들어 다음과 같은 상황이 가능하다.

```text
App:
PPG-HRV Dev v0.2.0+3

Firmware:
PPG-HRV Firmware v0.5.2
```

이후 앱은 그대로 유지하면서 펌웨어만 업데이트할 수 있다.

```text
App:
PPG-HRV Dev v0.2.0+3

Firmware:
PPG-HRV Firmware v0.5.3
```

반대로 펌웨어는 그대로 유지하면서 앱만 업데이트할 수도 있다.

```text
App:
PPG-HRV Dev v0.2.1+4

Firmware:
PPG-HRV Firmware v0.5.3
```

따라서 앱 버전과 펌웨어 버전은 서로 독립적으로 증가한다.

---

## Release Types

### Application Development Release

개발 및 테스트 목적으로 사용하는 Android 앱 버전이다.

GitHub에서는 `Pre-release`로 등록한다.

예:

```text
PPG-HRV Dev v0.1.0+1
```

Application ID 예:

```text
com.dcircle.dcring.ppghrv.dev
```

Development Release는 다음 목적으로 사용할 수 있다.

- 기능 검증
- 팀 내부 테스트
- 연구 데이터 수집
- 센서 알고리즘 평가
- BLE 연결 및 재연결 검증
- OTA 동작 검증
- 앱-펌웨어 호환성 검증

Development Release는 정식 안정성을 보장하지 않는다.

---

### Application Production Release

정식 사용을 목적으로 배포하는 안정된 Android 앱 버전이다.

GitHub에서는 일반 `Release`로 등록한다.

예:

```text
PPG-HRV v1.0.0+21
```

Application ID 예:

```text
com.dcircle.dcring.ppghrv
```

Production Release는 충분한 기능 검증과 호환성 확인 후 배포한다.

---

### Firmware Release

펌웨어는 Android 앱과 별개의 독립 Release로 관리한다.

예:

```text
PPG-HRV Firmware v0.5.2
```

Release asset 예:

```text
DC_RING_FW_PPG_HRV-v0.5.2-dfu_application.zip
```

펌웨어만 변경된 경우 앱 버전을 변경하지 않고 새로운 펌웨어 Release를 생성할 수 있다.

---

## Application and Firmware Compatibility

앱과 펌웨어는 독립적으로 배포하지만, 일부 앱은 특정 펌웨어 버전과 함께 사용해야 할 수 있다.

예:

```text
Application:
PPG-HRV Dev v0.2.0+3

Recommended Firmware:
PPG-HRV Firmware v0.5.3

Minimum Supported Firmware:
PPG-HRV Firmware v0.5.1
```

앱 Release에는 권장 또는 최소 지원 펌웨어 정보를 기록할 수 있다.

펌웨어 Release에는 호환되는 앱 또는 프로토콜 변경 사항을 기록할 수 있다.

향후 필요하면 `compatibility.json`을 통해 앱과 펌웨어의 호환 관계를 구조화하여 관리할 수 있다.

---

## Application Version Format

Flutter 앱 버전은 다음 형식을 사용한다.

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

의미:

```text
major.minor.patch
```

사용자에게 표시되는 앱 버전이다.

```text
+build
```

Android의 `versionCode`에 대응하는 내부 빌드 번호이다.

새로운 APK를 배포할 때는 이전 배포 APK보다 큰 build 번호를 사용한다.

---

## Firmware Version Format

펌웨어 버전은 앱과 독립적으로 관리한다.

권장 형식:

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

펌웨어 버전 증가 규칙은 해당 펌웨어 소스 저장소에서 관리한다.

---

## File Naming Convention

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

파일 이름에는 가능한 한 다음 정보를 포함한다.

- 프로젝트
- 앱 또는 펌웨어 종류
- development 여부
- 버전
- 파일 역할

---

## Release Tag Convention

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

---

## Example Release History

다음과 같은 Release 이력이 가능하다.

```text
PPG-HRV Dev v0.1.0+1
Tag: ppg-hrv-app-dev-v0.1.0-b1

PPG-HRV Firmware v0.5.2
Tag: ppg-hrv-fw-v0.5.2

PPG-HRV Firmware v0.5.3
Tag: ppg-hrv-fw-v0.5.3

PPG-HRV Dev v0.1.1+2
Tag: ppg-hrv-app-dev-v0.1.1-b2
```

앱과 펌웨어는 서로 독립적으로 변경되고 Release된다.

---

## Installation Notes

Android 앱을 업데이트할 때 기존 앱 내부 데이터를 유지하려면 다음 조건을 만족해야 한다.

```text
동일한 application ID
동일한 signing key
더 큰 versionCode
기존 앱을 삭제하지 않고 업데이트 설치
```

기존 앱을 삭제한 후 다시 설치하면 앱 내부 데이터가 제거될 수 있다.

측정 데이터와 연구 데이터는 필요한 경우 별도로 백업하는 것을 권장한다.

---

## Firmware Update Notes

펌웨어 업데이트 전에는 해당 펌웨어가 현재 사용 중인 앱 및 링 하드웨어와 호환되는지 확인한다.

OTA 펌웨어는 일반적으로 다음과 같은 형식으로 제공한다.

```text
DC_RING_FW_PPG_HRV-v0.5.2-dfu_application.zip
```

앱 내 MCUboot / MCUmgr OTA 기능을 사용하는 경우 Release에 제공된 OTA ZIP 파일을 사용한다.

---

## Important Notice

이 저장소에 공개된 파일은 DC Ring 프로젝트의 배포용 결과물이다.

Development App Release는 테스트 목적이며 다음 변경이 발생할 수 있다.

- 기능 변경
- 데이터 형식 변경
- BLE 프로토콜 변경
- 저장 구조 변경
- 펌웨어 호환성 변경

Production App Release는 안정성을 검증한 후 배포한다.

Firmware Release를 사용할 때는 해당 Release에 명시된 호환성 정보를 확인한다.

---

## Release Policy

상세한 버전 관리, 파일명, 태그, 앱-펌웨어 독립 배포, 호환성 및 배포 규칙은 다음 문서를 따른다.

```text
docs/release-policy.md
```
