# DC_RING-Releases

DC Ring 프로젝트의 공식 배포 저장소이다.

이 저장소는 DC Ring 관련 Android 앱, 링 펌웨어, 매뉴얼 및 기타 배포 파일을 공개적으로 제공하기 위해 사용한다.

소스 코드는 별도의 비공개 저장소에서 관리하며, 이 저장소에는 사용자가 직접 설치하거나 업데이트하는 데 필요한 배포 파일만 제공한다.

---

## Available Releases

현재 다음과 같은 파일을 배포할 수 있다.

- PPG-HRV Android App
- ECG Android App
- GSR-ACC Logger App
- Health Tracker App
- DC Ring Firmware
- OTA Firmware Package
- User Manual
- Release Notes
- Compatibility Information

실제 지원 범위는 각 Release에 따라 다를 수 있다.

---

## Repository Purpose

이 저장소의 주요 목적은 다음과 같다.

1. Android APK 공개 배포
2. DC Ring 펌웨어 공개 배포
3. 앱과 호환되는 펌웨어 제공
4. 개발 버전과 정식 버전 구분
5. 팀원 및 외부 테스트 사용자의 간편한 다운로드 지원
6. 향후 앱 내 자동 업데이트 및 펌웨어 OTA 업데이트를 위한 배포 기반 제공

---

## Release Types

### Development Release

개발 및 테스트 목적으로 사용하는 버전이다.

GitHub에서는 `Pre-release`로 등록한다.

예:

```text
PPG-HRV Dev v0.1.0+1
```

Application ID 예:

```text
com.dcircle.dcring.ppghrv.dev
```

Development Release는 기능 검증, 팀 내부 테스트 및 연구용 데이터 수집에 사용할 수 있다.

안정성이 충분히 검증되지 않았을 수 있으므로 일반 사용자용 정식 버전과 구분한다.

---

### Production Release

정식 사용을 목적으로 배포하는 안정 버전이다.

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

## Application and Firmware Pairing

DC Ring 프로젝트의 일부 앱은 특정 펌웨어와 함께 사용해야 한다.

예:

```text
PPG-HRV Dev App
Version: 0.1.0+1

Recommended Firmware
Version: 0.5.2
```

각 Release에는 해당 앱과 호환되는 권장 펌웨어 정보를 명시한다.

필요한 경우 APK와 OTA 펌웨어 ZIP 파일을 같은 Release에 함께 제공한다.

예:

```text
DC_RING_PPG_HRV_DEV-v0.1.0+1.apk

DC_RING_FW_PPG_HRV-v0.5.2-dfu_application.zip
```

앱과 펌웨어의 버전 번호는 서로 독립적으로 관리한다.

---

## Version Format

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

새로운 APK를 배포할 때는 기존 배포 APK보다 큰 build 번호를 사용한다.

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

### PPG-HRV Firmware

```text
DC_RING_FW_PPG_HRV-v0.5.2-dfu_application.zip
```

### ECG Firmware

```text
DC_RING_FW_ECG-v0.3.0-dfu_application.zip
```

파일 이름에는 가능하면 제품 종류, 앱 또는 펌웨어 종류, 버전을 명확히 포함한다.

---

## Release Tag Convention

권장 Git tag 형식은 다음과 같다.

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

### Health Tracker Development

```text
healthtracker-dev-v0.1.0-b1
```

---

## Installation Notes

Android 앱을 업데이트할 때 기존 앱 내부 데이터를 유지하려면 다음 조건을 만족해야 한다.

```text
동일한 application ID
동일한 signing key
기존 앱을 삭제하지 않고 업데이트 설치
```

기존 앱을 삭제한 후 다시 설치하면 앱 내부 데이터가 제거될 수 있다.

측정 데이터와 연구 데이터는 필요한 경우 별도로 백업하는 것을 권장한다.

---

## Important Notice

이 저장소에 공개된 파일은 DC Ring 프로젝트의 배포용 결과물이다.

Development Release는 테스트 목적이며 기능 변경, 데이터 형식 변경, 호환성 변경이 발생할 수 있다.

Production Release는 안정성을 검증한 후 배포한다.

앱과 펌웨어를 함께 사용할 때는 반드시 해당 Release에 명시된 호환성 정보를 확인한다.

---

## Release Policy

상세한 버전 관리, 파일명, 태그, 앱-펌웨어 호환성 및 배포 규칙은 다음 문서를 따른다.

```text
docs/release-policy.md
```
