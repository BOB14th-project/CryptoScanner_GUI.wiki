# CryptoScanner: Non-PQC Detection Tool (GUI)

CryptoScanner는 실행파일/소스코드/키·인증서 등을 대상으로 **PQC 전환이 필요한 암호 알고리즘 사용 흔적을 탐지·분석**하는 도구입니다.

## What you can do
- Quick Scan: 파일/폴더 단위 스캔(짧게 확인)
- Full Scan: 시스템 전체 스캔(시간 오래 걸림)
- Result/Analyze: 날짜별 기록 조회, CSV 다운로드, 통계 차트(Overview/Algorithm Type)

## Quick navigation
- 처음 실행: [Getting Started](Getting-Started)
- 설치: [Installation](Installation)
- API 키 설정: [Configuration](Configuration)
- 구조/설계: [Architecture](Architecture)

## Repo components (high-level)
- CryptoScanner: C++ 정적 분석 백엔드
- DynamicAnalysis: C++ 동적 분석 백엔드
- crypto-scanner-gui: React + Electron GUI
- LLM-Report: LLM 리포트/오케스트레이션 포맷(준비중)
