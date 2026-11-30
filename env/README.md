# Anaconda 가상환경 `glasses` 설정 방법

AI 안경 탐지 시스템(`code/yolo`)을 실행하기 위한 Anaconda 가상환경입니다.

| 파일 | 언제 사용 |
|---|---|
| `environment.yml` | GPU가 없는 컴퓨터, 또는 웹 GUI로 판정만 할 때 (CPU 버전) |
| `environment-gpu.yml` | NVIDIA 그래픽카드로 학습까지 할 때 (CUDA 13.0 버전) |

두 파일 모두 환경 이름은 `glasses`입니다. 한 컴퓨터에는 둘 중 **하나만** 만들면 됩니다.

---

## 1. 준비
- [Anaconda](https://www.anaconda.com/download) 또는 Miniconda 설치
- 시작 메뉴에서 **Anaconda Prompt** 실행 (아래 명령은 모두 여기서 입력)
- GPU 버전을 쓸 경우: `nvidia-smi` 를 입력해 오른쪽 위 `CUDA Version` 이 13.0 이상인지 확인
  (낮으면 NVIDIA 드라이버를 업데이트하거나 CPU 버전 사용)

## 2. 가상환경 만들기 (처음 한 번)
프로젝트 폴더(`PROJECT`)로 이동한 뒤 실행합니다.

```bash
cd "C:\...\PROJECT"

# CPU 버전
conda env create -f env/environment.yml

# 또는 GPU 버전
conda env create -f env/environment-gpu.yml
```

torch 등을 받느라 몇 분~수십 분 걸립니다 (GPU 버전은 약 3GB).

## 3. 가상환경 적용(활성화)
```bash
conda activate glasses
```
프롬프트 앞이 `(base)` → `(glasses)` 로 바뀌면 적용된 것입니다.
**Anaconda Prompt를 새로 열 때마다** 이 명령을 다시 입력해야 합니다.

설치 확인:
```bash
python -c "import torch, ultralytics; print(torch.__version__, torch.cuda.is_available(), ultralytics.__version__)"
```
- CPU 버전: `2.14.1 False 8.4.216`
- GPU 버전: `2.14.1+cu130 True 8.4.216` (`True` 여야 GPU 사용)

## 4. 실행
```bash
cd code/yolo

# 웹 GUI (브라우저에서 http://localhost:8080 접속)
streamlit run app.py --server.port 8080

# 명령줄 판정
python predict.py 정면.png 측면.png

# 다시 학습 (GPU 버전 권장)
python prepare_data.py
python train.py
python optimize_decision.py
python evaluate.py test
```
> Windows에서는 8364~8763 포트가 예약되어 있어 Streamlit 기본 포트(8501)가 막힐 수 있습니다.
> 그래서 `--server.port 8080` 을 붙입니다. 8080도 사용 중이면 8090 등 다른 번호를 쓰세요.

## 5. VS Code / Jupyter 에서 사용
- **VS Code**: `Ctrl+Shift+P` → `Python: Select Interpreter` → `glasses` 선택
- **Jupyter 커널로 등록** (처음 한 번):
  ```bash
  python -m ipykernel install --user --name glasses --display-name "Python (glasses)"
  ```
  이후 Jupyter에서 커널 `Python (glasses)` 선택

## 6. 관리 명령
```bash
conda env list                                    # 가상환경 목록 / 위치 확인
conda deactivate                                  # 가상환경 끄기
conda env update -n glasses -f env/environment.yml --prune   # yml 바뀌었을 때 갱신
conda env remove -n glasses                       # 가상환경 삭제 (다시 만들 때)
```
- 이미 `glasses` 환경이 있으면 `conda env create` 가 오류를 냅니다.
  이때는 위의 `update` 명령을 쓰거나, `remove` 후 다시 만드세요.
- 가상환경 위치: 보통 `C:\Users\<사용자>\anaconda3\envs\glasses`

## 문제 해결
| 증상 | 해결 |
|---|---|
| `'streamlit'은(는) ... 인식되지 않습니다` | `conda activate glasses` 를 안 했거나 다른 창에서 실행함 |
| `ModuleNotFoundError: No module named 'cv2'` 등 | 위와 같음. `(glasses)` 표시 확인 |
| `PermissionError: [WinError 10013]` | 포트가 막힘 → `--server.port 8080` 사용 |
| `Port 8080 is not available` | 이미 실행 중인 앱이 있음 → 그 창을 `Ctrl+C`로 끄거나 다른 포트 사용 |
| `torch.cuda.is_available()` 가 `False` (GPU 버전) | 드라이버 업데이트 후 `nvidia-smi` 확인, 안 되면 CPU 버전 사용 |
