# Setup

이 문서는 CryptoScanner_GUI를 **설치 → 설정(.env) → 실행/첫 스캔**까지 한 번에 끝내는 통합 가이드입니다.

---

## 1) Configuration (.env)

### 1.1 `.env` 파일 위치
레포 **루트 디렉토리**(= `CryptoScanner_GUI/`)에 `.env` 파일을 생성합니다.

예시:

```env
OPENAI_API_KEY=YOUR_KEY_HERE
Google_API_KEY=YOUR_KEY_HERE
```

### 1.2 주의사항
- `.env`는 **절대 커밋하지 마세요** (API 키 유출 위험)
- 팀 작업 시 각자 로컬에만 설정하는 방식이 안전합니다.

---

## 2) Installation & Build

### 2.A Linux (Debian/Ubuntu)

#### 2.A.1 Dependencies

```bash
sudo apt update
sudo apt install build-essential qtbase5-dev libssl-dev pkg-config nodejs clang cmake \
  libnss3-dev libnspr4-dev libp11-kit-dev
```

#### 2.A.2 Clone

```bash
git clone https://github.com/BOB14th-project/CryptoScanner_GUI.git
cd CryptoScanner_GUI
```

#### 2.A.3 Build backend + integrated build

```bash
cd CryptoScanner
./mac_linux_amd_arm.sh

cd ..
./build_integrated.sh
```

#### 2.A.4 Build GUI + copy backend

```bash
cd crypto-scanner-gui
npm install
npm run build
npm run copy-backend
```

#### 2.A.5 Run (AMD)

```bash
npm run dist:linux-amd
cd ../linux-amd
./crypto-scanner-gui
```

#### 2.A.6 Run (ARM)

```bash
npm run dist:linux-arm
cd ../linux-arm
./crypto-scanner-gui
```

---

### 2.B Windows (AMD)

#### 2.B.1 Dependencies (요약)
- PowerShell **관리자 권한** 권장
- Chocolatey로 필수 패키지 설치
- Qt 설치 (경로 예: `C:\Qt`)
- (권장) Qt 설치 시 **Qt 5 Compatibility module** 포함

Chocolatey 설치/업데이트 + 필수 패키지:

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; `
  [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; `
  iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))

choco upgrade chocolatey
choco install nodejs git llvm -y
```

#### 2.B.2 Clone

```powershell
cd C:\
git clone https://github.com/BOB14th-project/CryptoScanner_GUI.git
cd CryptoScanner_GUI
```

#### 2.B.3 Build backend + integrated build

```powershell
cd CryptoScanner
.\windows_amd.bat

cd ..
.\build_integrated_windows.bat
```

#### 2.B.4 Build GUI + copy backend + dist + run

```powershell
cd crypto-scanner-gui
npm install
npm run build
npm run copy-backend
npm run dist:win-amd

cd ..\win-amd
.\CryptoScanner.exe
```

---

### 2.C macOS (Apple Silicon)

#### 2.C.1 Dependencies

```bash
# Homebrew 설치
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 필요한 패키지 설치
brew install node qt@5 openssl llvm

# LLVM objdump 심볼릭 링크 생성
sudo ln -sf /opt/homebrew/bin/llvm-objdump /opt/homebrew/bin/objdump
```

#### 2.C.2 Clone

```bash
git clone https://github.com/BOB14th-project/CryptoScanner_GUI.git
cd CryptoScanner_GUI
```

#### 2.C.3 Build backend + integrated build

```bash
cd CryptoScanner
./mac_linux_amd_arm.sh

cd ..
./build_integrated.sh
```

#### 2.C.4 Build GUI + copy backend + run

```bash
cd crypto-scanner-gui
npm install
npm run build
npm run copy-backend

cd ../mac-arm64
open CryptoScanner.app
```

---

## 3) Getting Started (첫 실행 / 첫 스캔)

### 3.1 앱 실행 확인
OS별로 앱이 정상 실행되는지 확인합니다.

- Linux: `linux-amd/crypto-scanner-gui` 또는 `linux-arm/crypto-scanner-gui`
- Windows: `win-amd/CryptoScanner.exe`
- macOS: `mac-arm64/CryptoScanner.app`

### 3.2 첫 스캔은 Quick Scan 추천
Main Page에서 **QUICK SCAN** 선택:

1. Folder Scan 또는 File Scan 선택  
2. 대상 선택  
3. Scan Start

> Full Scan은 시간이 오래 걸릴 수 있고(수 시간 단위), 권한/보안 SW 영향도 받을 수 있어 환경이 안정화된 뒤 진행을 권장합니다.

### 3.3 결과 확인
- `RESULT` 메뉴에서 날짜별 스캔 기록 확인
- Result Page에서 상세 결과(View Detailed Results) 확인
- 필요하면 CSV 다운로드
