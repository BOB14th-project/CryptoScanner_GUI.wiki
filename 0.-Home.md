# CryptoScanner Wiki

CryptoScanner는 **MacOS / Linux / Windows**에서 동작하는 CryptoScanner의 GUI 애플리케이션입니다.  
실행파일·소스코드·키/인증서 등을 대상으로 **PQC(양자내성암호) 전환이 필요한(= Non‑PQC) 암호 알고리즘 사용 흔적을 탐지하고 분석**하는 것을 목표로 합니다.

이 프로젝트는 크게 세 가지 분석 방식을 결합합니다.

- **정적 분석(Static Analysis)**: 코드/바이너리에서 암호 관련 흔적(알고리즘, 라이브러리 사용 등)을 찾아 “어디에 무엇이 쓰였는지”를 인벤토리 형태로 정리합니다.
- **동적 분석(Dynamic Analysis)**: 프로그램 실행 중에 발생하는 암호 연산/라이브러리 호출 정보를 수집해, 정적 분석만으로 놓치기 쉬운 런타임 사용을 보완합니다.
- **AI 분석**: 이전의 분석 과정에서 찾아내지 못한 연산을 LLM을 이용하여 분석하고, PQC migration 가이드를 제공합니다

레포지토리(코드/빌드/실행 안내 포함):
- [BOB14th-project/CryptoScanner_GUI](https://github.com/BOB14th-project/CryptoScanner_GUI)
