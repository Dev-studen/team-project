# 적응형 비디오 스트리밍(ABR) 시뮬레이터 (데이터 통신 12팀)

실시간 네트워크 대역폭 변동, 패킷 손실률, RTT 지연 환경에서 비디오 화질(Bitrate)과 버퍼 상태를 동적으로 제어하는 Python 기반 적응형 비디오 스트리밍(Adaptive Bitrate Streaming, ABR) 시뮬레이터입니다.

## 1. 주요 기능
- **가상 네트워크 채널 모사 (`src/network_channel.py`)**: 대역폭(`0.0 ~ 20.0 Mbps`), 패킷 손실률(`0 ~ 50%`, 단절 시 `100%`), RTT 지연(`20 ~ 500 ms`) 및 채널 미세 요동(Fluctuation)을 반영해 TCP Mathis 방정식 기반 유효 처리량(Throughput)을 연산합니다.
- **ABR 제어 엔진 (`src/abr_engine.py`)**: 유효 처리량과 잔여 버퍼 레벨(Target Buffer: `10 ~ 30초`)을 기반으로 **4단계 화질(`360p / 480p / 720p / 1080p`)**을 자동 전환하며, 급격한 화질 변동을 막는 단계적 상향(Smoothing) 및 재생 상태 머신(`PLAYING`, `REBUFFERING`, `DROP`)을 제어합니다.
- **실시간 시각화 대시보드 (`src/app_ui.py`)**: Streamlit 기반으로 수동 파라미터 조절 슬라이더, **7종 대표 네트워크 시나리오 자동 시연**, 1초 주기 비트레이트·유효 처리량·버퍼 변동 동적 그래프 및 실시간 이벤트 로그 테이블을 제공합니다.
- **이벤트 로깅 및 통합 검증 (`src/logger.py`, `src/test_scenarios.py`)**: 세그먼트 요청/응답 시각과 화질 전환 이벤트를 CSV로 자동 저장하며, 7개 네트워크 시나리오에 대한 CLI 단위·통합 검증을 수행합니다.

## 2. 프로젝트 폴더 구조
```text
team-project/
├── ai/
│   └── ai_usage_log.md          # 생성형 AI 활용 기록
├── data/                        # 시뮬레이션 입력 및 테스트 데이터
├── docs/                        # 수행계획서, 중간/최종 보고서, 시연 시나리오
├── results/
│   ├── simulation_log_*.csv     # 대시보드 실시간 시뮬레이션 이벤트 로그
│   └── week11_scenario_logs.csv # 7종 통합 시나리오 CLI 검증 로그
├── src/
│   ├── abr_engine.py            # ABR 제어 알고리즘 및 버퍼 상태 머신
│   ├── app_ui.py                # Streamlit 실시간 모니터링 대시보드 UI
│   ├── logger.py                # 이벤트 로깅 및 CSV 저장 모듈
│   ├── network_channel.py       # 가상 네트워크 채널 및 Mathis 수식 연산 모듈
│   └── test_scenarios.py        # 7종 네트워크 환경 통합 시나리오 검증 스크립트
├── main.py                      # 로컬 시연 모드(--mode demo) 실행 진입점
├── requirements.txt             # 필수 Python 라이브러리 목록
└── README.md                    # 실행 매뉴얼
```

## 3. 개발 및 실행 환경
- **OS**: Windows 11 또는 Ubuntu 22.04
- **Python**: 3.11 권장
- **주요 라이브러리**: `streamlit`, `pandas`, `numpy` (상세 목록은 `requirements.txt` 참조)

## 4. 설치 방법
1. 저장소를 클론(복제)하고 프로젝트 폴더로 이동합니다.
```bash
git clone https://github.com/Dev-studen/team-project.git
cd team-project
```

2. (권장) Python 가상환경을 생성하고 활성화합니다.
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS / Linux
python3 -m venv venv
source venv/bin/activate
```

3. 필수 패키지를 일괄 설치합니다.
```bash
pip install -r requirements.txt
```

## 5. 실행 방법 (100% 로컬 독립 구동)
외부 서버나 인터넷 연결 없이 로컬 환경에서 즉시 실행할 수 있습니다.

### 방법 A: 로컬 시연 모드 실행 (발표 및 라이브 데모용)
```bash
python main.py --mode demo
```

### 방법 B: Streamlit 웹 대시보드 단독 실행
```bash
python -m streamlit run src/app_ui.py
```
실행 후 웹 브라우저(`http://localhost:8501`)에서 좌측 사이드바의 **수동 제어 슬라이더** 또는 **11주차 시나리오 자동 시연(7종)**을 선택해 화질 전환 및 버퍼 방어 동작을 확인할 수 있습니다.

### 방법 C: 7종 네트워크 통합 시나리오 CLI 검증 실행
```bash
python src/test_scenarios.py
```
터미널에서 7개 시나리오(대역폭 급락·급상승, 패킷 손실 증가, 버퍼 고갈 위기, 네트워크 요동, 지연 증가, 완전 단절)의 단계별 판정 결과와 전체 안정성 방어율을 출력하고 `results/week11_scenario_logs.csv`에 저장합니다.

## 6. 오류 대응 및 트러블슈팅
- **`'streamlit' 용어가 인식되지 않습니다` 오류 발생 시**: 환경 변수(PATH)에 스크립트 경로가 등록되지 않은 경우이므로 `streamlit run ...` 대신 `python -m streamlit run src/app_ui.py`로 실행합니다.
- **기본 포트(`8501`) 충돌 시**: 다른 포트 번호를 지정해 실행합니다.
  ```bash
  python -m streamlit run src/app_ui.py --server.port 8502
  ```
- **극한값 입력 테스트 시**: 대역폭 `0.0 Mbps` 또는 패킷 손실률 `100%` 입력 시 프로그램이 비정상 종료(Crash)되지 않고 `DROP` / `REBUFFERING` 상태 및 `360p` 최소 화질 방어 모드로 자동 전환됩니다.

## 7. 팀원 및 역할 분담 (데이터통신 12팀)
| 역할 | 이름 | 담당 업무 |
| :--- | :--- | :--- |
| 팀장 (백엔드) | 나승주 | ABR 제어 엔진, 버퍼 상태 머신, GitHub 관리 및 시연 CLI 구축 |
| 팀원 (통신/보고서) | 허재민 | 가상 네트워크 채널 수식 연산, 예외 처리 가드, 최종 보고서 작성 |
| 팀원 (UI/매뉴얼) | 신승준 | Streamlit 대시보드 UI, 실시간 동적 그래프, `README.md` 및 `requirements.txt` 작성 |
| 팀원 (테스터/시연) | 정희영 | 이벤트 로깅 모듈, 7종 통합 시나리오 검증, 시연 시나리오 및 OBS 백업 영상 제작 |