# omok

Streamlit으로 만든 15×15 오목 게임 (SW 개발도구및환경 기말프로젝트)

- 배포 주소: https://oheunmin-omok.streamlit.app/
- GitHub: https://github.com/oheunmin08/omok

## 게임 규칙
- 15×15 판에 흑과 백이 번갈아 한 개씩 돌을 놓는다.
- 가로 · 세로 · 대각선으로 5개를 먼저 이으면 승리한다.
- 흑 : 정확히 5개일 때만 승리, 3-3 금지, 장목(6개 이상) 금지
- 백 : 5개 이상이면 승리(6목도 승리), 3-3 허용
- 흑 차례에 둘 수 없는 자리(3-3 · 장목)는 ❌로 표시되고 누를 수 없음
- [새 게임] : 전적 유지 / [처음으로 돌아가기] : 전적 0부터

## 파일
- `omok_utils.py` : 블록 1~10 (판정 규칙)
- `omok_main.py` : 콘솔 게임
- `app.py` : 웹 게임 (`python -m streamlit run app.py`)
