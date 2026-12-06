<<<<<<< HEAD
# TCP 혼잡 제어 시뮬레이터

데이터통신 팀 프로젝트
=======
# 실시간 TCP 혼잡 제어 및 패킷 손실 시각화 시뮬레이터

데이터통신 3팀 프로젝트 — 로컬 UDP 소켓(`127.0.0.1:9999`) 기반 가상 장애 주입(손실·지연)과 Streamlit을 활용한 TCP Tahoe / Reno 혼잡 제어 상태 전이 시각화 및 정량 벤치마크 도구입니다[cite: 5, 11, 14].

## 실행 환경 및 패키지 설치
- Python 3.10 이상 권장 (3.13 / 3.14 환경 테스트)
- 필수 패키지 설치:
  ```bash
  pip install streamlit pandas

  
  실행 방법
1) 실시간 시각화 대시보드 실행
Bash
python -m streamlit run app.py
브라우저에서 http://localhost:8501 접속 후 알고리즘, 패킷 손실률(0~20%), RTT(0~500ms), 라운드 수(1~100)를 설정하고 시뮬레이션 실행을 클릭합니다. 실행 시 cwnd_data_*.csv와 packet_dump_*.log가 자동 생성됩니다(둘 다 .gitignore에 등록됨).

2) 정량 벤치마크 실행
Bash
python benchmark.py
손실률 조건별(0%, 5%, 8%, 15%) 30회 쌍체 반복 실험을 수행하고 아래 3개 CSV를 생성합니다:

benchmark_raw_trials.csv

benchmark_summary.csv

benchmark_tahoe_vs_reno.csv

주요 파일 구성
app.py: Streamlit UI, 장애 주입 함수 연결, 세션 상태 유지 및 단계별 그래프 재생

tcp_algorithm.py: TCP Tahoe / Reno 상태 머신 및 Cwnd·ssthresh 계산

socket_module.py: UDP 소켓 송수신, 장애 주입 적용, 패킷 덤프 및 CSV 수집·통계 산출

benchmark.py: 30회 쌍체 반복 실험 및 Tahoe vs Reno 비교표 생성

.gitignore: 캐시 및 임시 로그/CSV 제외 설정
>>>>>>> 8d593af (Finalize TCP congestion control simulator and benchmark)
