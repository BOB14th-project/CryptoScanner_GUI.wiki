# Troublesbleshooting

이 문서는 **CryptoScanner_GUI 프로젝트를 빌드/실행/스캔**할 때 자주 막히는 지점만 모았습니다.  
(위키/깃헙 UI 관련 내용은 제외)

---

## 1) 빌드 순서가 꼬였을 때 (가장 흔함)

**정상 흐름(요약)**

1. `CryptoScanner/`에서 백엔드 빌드  
2. 레포 루트에서 통합 빌드 스크립트 실행  
3. `crypto-scanner-gui/`에서 `npm install` → `npm run build`  
4. **꼭** `npm run copy-backend` (GUI에 백엔드 실행파일 복사)  
5. `npm run dist:<platform>` 후, 산출물 폴더에서 실행

> “GUI는 뜨는데 스캔이 실패한다 / 결과가 비어있다”는 대부분 **4번(copy-backend)** 누락이 원인입니다.

---

## 2) `.env` 설정이 안 됐을 때

**증상**
- LLM/리포트 관련 기능이 동작 안 함
- 키가 없다는 에러/로그가 뜸

**체크**
- `.env` 위치: `CryptoScanner_GUI/.env`
- 키 이름(대소문자 포함):
```env
OPENAI_API_KEY=YOUR_KEY
Google_API_KEY=YOUR_KEY
```

**주의**
- `.env`는 커밋 금지(키 유출)

---

## 3) Linux (Debian/Ubuntu)

### 3.1 의존성 누락
**증상**
- `cmake: command not found`
- Qt/OpenSSL 관련 include/link 에러
- Electron 실행 시 NSS/NSPR 관련 라이브러리 에러

**해결(README 기준 설치)**
```bash
sudo apt update
sudo apt install build-essential qtbase5-dev libssl-dev pkg-config nodejs clang cmake   libnss3-dev libnspr4-dev libp11-kit-dev
```

### 3.2 실행 파일 권한 문제
**증상**
- `Permission denied`로 실행이 안 됨

**해결**
```bash
chmod +x ./crypto-scanner-gui
```

---

## 4) Windows (AMD)

### 4.1 Qt 설치/구성 문제
**증상**
- 빌드 단계에서 Qt 관련 에러
- 실행 시 DLL 누락/앱이 안 뜸

**포인트**
- README 흐름대로라면 Qt 설치 시 **Qt 5 Compatibility module**이 필요합니다.
- PowerShell은 관리자 권한 권장

### 4.2 README에서 경로 복붙했는데 이상해요
**증상**
- `CryptoScanner_GUI\C ryptoScanner` 처럼 공백이 섞여서 실패
- `win-amd` 폴더 진입/실행 경로가 틀어짐

**해결**
- 공백 제거해서 아래처럼 “정상 경로”로 다시 입력:
```powershell
cd CryptoScanner_GUI\CryptoScanner
.\windows_amd.bat

cd ..
.\build_integrated_windows.bat
```

---

## 5) macOS (Apple Silicon)

### 5.1 objdump 관련 오류
**증상**
- 분석 단계에서 `objdump`가 없거나 동작이 다르게 나옴

**해결(README 기준)**
```bash
brew install node qt@5 openssl llvm
sudo ln -sf /opt/homebrew/bin/llvm-objdump /opt/homebrew/bin/objdump
```

---

## 6) 스캔이 오래 걸리거나 실패해요

### 6.1 Quick Scan / Full Scan 시간 감각
- **Quick Scan**: 파일/폴더 단위 (README에 “최대 5분”으로 안내)
- **Full Scan**: 시스템 전체 (README에 “약 3시간”으로 안내)

> 처음 설치 확인은 **Quick Scan(작은 폴더/파일)**로 성공 여부부터 보세요.

### 6.2 Full Scan에서 실패/멈춤
**가능 원인(환경 요인)**
- 권한이 필요한 경로 접근
- 보안 제품/EDR이 파일 접근을 차단
- 너무 큰 경로를 한 번에 스캔

**권장**
- Full Scan 전에 Quick Scan으로 정상 동작을 확인
- 스캔 대상을 단계적으로 늘리기

---

## 7) 결과(RESULT/Analyze)가 비어있어요

**체크리스트**
1. `npm run copy-backend`를 했는지 확인  
2. `dist` 후 생성된 폴더(`linux-amd`, `linux-arm`, `win-amd`, `mac-arm64`)에서 실행했는지 확인  
3. Quick Scan 1개 파일로 재현 테스트

---

## Appendix) 빠른 진단 커맨드

```bash
node -v
npm -v
cmake --version
```
