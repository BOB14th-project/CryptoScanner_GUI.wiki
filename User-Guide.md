# User Guide

이 문서는 CryptoScanner_GUI를 **사용자 입장**에서 빠르게 쓰기 위한 안내서입니다.  

---

## 1. 화면 구성 (요약)

- **Start Page**
  - 앱 시작 화면
  - **Get Started** 버튼으로 메인으로 이동

- **Main Page**
  - **RESULT**: 과거 스캔 기록 조회(날짜별) + CSV 다운로드
  - **QUICK SCAN**: 파일/폴더 단위 스캔 (**최대 5분**)
  - **FULL SCAN**: 시스템 전체 스캔 (**약 3시간**)

---

## 2. 추천 사용 흐름

처음부터 Full Scan을 돌리기보다, 아래 순서가 실패 확률이 낮습니다.

1. **QUICK SCAN**으로 먼저 실행 확인  
2. 스캔 대상은 **작은 폴더/단일 파일**로 시작  
3. 결과가 정상적으로 생성/표시되는지 확인  
4. 필요할 때만 **FULL SCAN**으로 확장

> Full Scan은 시간이 오래 걸 수 있고 환경(권한/보안 제품 등)에 영향을 받을 수 있으니, Quick Scan으로 성공 여부를 먼저 확인하는 것을 권장합니다.

---

## 3. Quick Scan 사용법

- Quick Scan Page에서 **Folder Scan / File Scan** 선택
- 대상 선택 → **Scan Start**

---

## 4. Full Scan 사용법

- Full Scan Page에서 시스템 전체 스캔 실행
- 스캔 시작 버튼으로 진행

---

## 5. 스캔 중 화면

- **Loading Pages**
  - 실시간 진행률 표시
  - 현재 스캔 중인 파일명 표시
  - 진행률 바 + 시간 정보(경과/예상)

---

## 6. 결과 확인

- **Result Page**
  - 좌측: 날짜별 스캔 기록 목록(내림차순)
  - 우측: 선택 날짜의 스캔 결과 목록
  - 각 결과마다 **View Detailed Results** 제공
  - 필요 시 CSV 다운로드로 외부 공유/후처리 가능

---

## 7. 분석(시각화) 화면

- **Analyze Pages**
  - **Overview**: 원형 차트로 알고리즘별 통계
  - **Algorithm Type**: 막대 그래프로 타입별 개수
  - **Details**: 파일별 상세 탐지 결과
  - **LLM Orchestration**: 준비중

---

## 8. 자주 쓰는 팁

- “잘 되는지 확인”은 **Quick Scan → 작은 대상**이 정답
- 팀 공유/보고는 RESULT의 **CSV 다운로드**를 기준으로 잡으면 편합니다.
