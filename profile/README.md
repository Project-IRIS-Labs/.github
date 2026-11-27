<p align="center">
  <img src="./assets/iris-cover.png" width="100%" alt="IRIS Windows SIEM Investigation Platform">
</p>

<p align="center">
  <a href="https://project-iris-labs.github.io/"><strong>Live Demo</strong></a>
  ·
  <a href="https://github.com/Project-IRIS-Labs/IRIS"><strong>Source Code</strong></a>
  ·
  <a href="https://github.com/Project-IRIS-Labs/eval-bench"><strong>Evaluation Benchmark</strong></a>
  ·
  <a href="https://github.com/Project-IRIS-Labs/eval-bench/releases/tag/eval-v1.0.0"><strong>Dataset Release</strong></a>
</p>

## IRIS

IRIS는 Windows 로그에서 Sigma 룰로 조사 대상을 찾고, Local LLM이 Elasticsearch MCP를 이용해 관련 로그와 프로세스 트리를 반복 조회한 뒤 보안 담당자가 검토할 수 있는 사건 보고서와 관제 화면을 제공하는 SIEM 조사 보조 플랫폼입니다.

룰이 Alert를 만드는 데서 끝내지 않고, **어떤 전후 행위가 있었는지**, **같은 프로세스 계열에서 무엇이 실행됐는지**, **실제로 대응이 필요한 사건인지**를 원본 로그 근거와 함께 정리하는 것을 목표로 합니다.

## Demo

<p align="center">
  <img src="./assets/iris-demo.gif" width="100%" alt="IRIS 개요, Alert, AI 조사 보고서와 원본 로그 확인 흐름">
</p>

공개 데모는 외부 Elasticsearch나 Local LLM에 연결하지 않은 정적 버전입니다. DEDALE SET01 평가 결과를 비식별 데이터로 재구성했으며, Alert 선택부터 AI 분석 결과, 관련 로그 타임라인, 원본 Alert와 HTML 보고서 내보내기까지 확인할 수 있습니다.

## Architecture

<p align="center">
  <img src="./assets/iris-architecture.png" width="100%" alt="IRIS 조사 아키텍처">
</p>

- Windows Event Log와 Sysmon을 Winlogbeat/ECS 형태로 Elasticsearch에 적재
- Windows Sigma 룰 54개로 1차 조사 후보 Alert 생성
- Qwen3.6 27B 조사 하네스가 최대 10단계까지 추가 조사 여부 결정
- 읽기 전용 Elasticsearch MCP로 관련 로그와 프로세스 트리 반복 조회
- 사건별 HTML 보고서 생성과 IRIS 플랫폼을 통한 보안 담당자 검토

## Interface

| 보안 운영 개요 | 사건 조사 보고서 |
| --- | --- |
| <img src="./assets/iris-overview.png" width="100%" alt="IRIS 보안 운영 개요"> | <img src="./assets/iris-incident.png" width="100%" alt="IRIS 사건 조사 보고서"> |

## Evaluation

DEDALE Windows 로그 기반 6개 평가 세트를 사용했습니다. 각 세트는 정상 PC 10대와 침해 PC 1대의 5시간 구간으로 구성되며, 전체 10,831,041개 이벤트와 Ground Truth 악성 프로세스 83개를 포함합니다.

| 지표 | 룰 단독 | 룰 + Local LLM |
| --- | ---: | ---: |
| 최초 프로세스 Recall | 66.27% | 66.27% |
| 관련 증거 프로세스 범위 | 66.27% | 100.00% |
| 분류 커버리지 | 해당 없음 | 92.16% |
| 조사 오류 | 해당 없음 | 0건 |

`100%`는 새로운 악성 Alert를 독립적으로 추가 탐지했다는 의미가 아닙니다. Sigma가 시작점을 제공한 사건에서 Local LLM이 부모·자식 프로세스와 주변 로그를 조회해 Ground Truth 관련 증거 범위를 확장한 결과입니다.

## Repositories

| 저장소 | 내용 |
| --- | --- |
| [IRIS](https://github.com/Project-IRIS-Labs/IRIS) | Sigma 탐지, 로그 재생, Qwen 조사 하네스, 프롬프트, HTML 보고서와 관제 플랫폼 |
| [eval-bench](https://github.com/Project-IRIS-Labs/eval-bench) | 평가 시나리오, Ground Truth 정책, 성능 결과, 데이터셋 Release와 재현 스크립트 |
| [project-iris-labs.github.io](https://github.com/Project-IRIS-Labs/project-iris-labs.github.io) | 외부 서비스 연결 없이 실행되는 IRIS 공개 정적 데모 |

## Security Principles

- Ground Truth와 평가용 라벨을 탐지·조사 입력에서 분리
- Elasticsearch 접근을 읽기 전용 API Key와 지정 인덱스로 제한
- MCP 조회 시간과 인덱스 범위를 Python 하네스에서 검증
- 로그 문자열을 모델 지시가 아닌 신뢰할 수 없는 데이터로 처리
- 모델 판단만으로 사고를 확정하지 않고 원본 로그와 담당자 검토 보존

## Dataset

평가 자료는 [DEDALE dataset](https://dedale.inria.fr/download.html)을 기반으로 합니다. 재현용 평가 데이터와 해시는 [IRIS Evaluation Dataset v1.0.0](https://github.com/Project-IRIS-Labs/eval-bench/releases/tag/eval-v1.0.0)에서 제공합니다.

## Contributors
- YoungJin Ban ([amier_ge](https://amier.ge/about))
- JaeYoon Lee (l2e.ajyoon@gmail.com)
