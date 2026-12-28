<a id="korean"></a>

# 웹캠 시선 추적 마우스

**딥러닝영상처리**　2025년　2인 팀　[코드](#코드-따라-읽기)　[English](#english)

노트북 웹캠으로 눈을 촬영해 **바라보는 곳으로 마우스 포인터를 움직이는 프로그램**을 만들었습니다. 원하는 글자에 시선을 고정한 뒤 두 눈을 깜박이면 화면 키보드에서 글자가 입력됩니다.

<a href="https://www.youtube.com/watch?v=VR9T6X-zanU"><picture><source media="(max-width: 700px) and (prefers-reduced-motion: no-preference)" srcset="docs/results/mouse-mobile.webp"><source media="(min-width: 701px) and (prefers-reduced-motion: no-preference)" srcset="docs/results/mouse.webp"><source media="(max-width: 700px)" srcset="docs/results/mouse-mobile.png"><img src="docs/results/mouse.png" width="100%" alt="시연 영상의 눈 움직임과 실제 포인터 경로를 바탕으로 D와 L을 입력하는 과정을 재구성한 화면"></picture></a>

<sub>시연 영상에서 눈 움직임과 포인터 경로를 추출해 D와 L을 입력하는 장면을 재구성했습니다.</sub>

[시연 원본](https://www.youtube.com/watch?v=VR9T6X-zanU) &nbsp; / &nbsp; [모델 구조](fginet.py) &nbsp; / &nbsp; [실행 방법](#사용법-튜토리얼)

## 눈 이미지에서 화면 좌표까지

저는 눈 이미지 수집과 전처리, 시선 추정 모델의 구현과 학습, 평가를 맡았습니다. 김선우는 클릭 기능과 화면 키보드를 구현했고, 추정 좌표를 사용자별로 보정해 포인터에 연결하는 작업은 함께 했습니다.

화면에 점을 띄우고 참가자가 그 점을 바라볼 때 촬영한 눈 이미지에 점의 좌표를 붙였습니다. [Zhang과 Wang의 FGI-Net 연구(2024)](https://arxiv.org/abs/2411.18064v1)를 참고해 EfficientNet과 Swin Transformer에서 뽑은 특징을 결합했습니다. 구현 과정에서 세 단계의 특징을 이어 붙여 화면 좌표 두 개를 예측하도록 구조를 바꿨습니다.

사람마다 앉는 위치와 카메라 각도가 달라 그대로 쓰면 포인터가 시선에서 벗어날 수 있습니다. 사용자가 몇 개의 기준점을 바라볼 때 예측값과 실제 위치를 짝지어 보정하고, 연속된 프레임의 예측값을 섞어 포인터의 흔들림을 줄였습니다.

<details><summary><b>촬영에 사용한 목표점과 처리 흐름</b></summary>

![눈 이미지 수집 때 제시한 화면 좌표](docs/results/target-grid.svg)

![시선으로 제어하는 마우스](docs/flowcharts/gaze.png)

<sub>구성도 · <a href="docs/flowcharts/gaze.svg">SVG</a></sub>

</details>

## 결과

보고서에 기록한 화면 좌표의 평균 절대 오차(MAE)는 **테스트 데이터에서 67.71 px**, 검증 데이터에서 66.77 px였습니다. 실시간 처리 속도는 약 22~24 FPS였습니다.

이미지 단위로 데이터를 나눠서 같은 사람이 연속으로 찍은 프레임이 학습용과 테스트용에 각각 들어갔을 수 있습니다. 처음 보는 사용자를 대상으로 한 성능은 따로 측정하지 않았습니다.

### 코드 따라 읽기

| 순서 | 파일 | 역할과 다음 단계 |
|---|---|---|
| 1 | [make_csv_custom.py](make_csv_custom.py) | 눈 이미지와 화면 좌표 라벨을 수집해 학습 입력을 만듭니다. |
| 2 | [eye_patch_dataset.py](eye_patch_dataset.py) | 이미지와 라벨을 학습에 사용할 데이터셋으로 읽습니다. |
| 3 | [fginet.py](fginet.py) | 시선 좌표를 예측하는 신경망 구조입니다. |
| 4 | [train.py](train.py) | 데이터와 모델을 연결해 학습·평가와 체크포인트 저장을 진행합니다. |
| 5 | [gaze_utils.py](gaze_utils.py) | 실시간 실행의 전처리와 보정 보조 기능을 확인합니다. |
| 6 | [main.py](main.py) | 웹캠 입력부터 예측·보정·포인터·클릭으로 이어지는 실행 루프입니다. |
| 7 | [keyboard.py](keyboard.py) | 팀원이 만든 화면 키보드 구성요소입니다. |

[기존 상세 튜토리얼과 원문](README.original.md)도 함께 보존했습니다.

## 사용법 튜토리얼

실시간 실행에는 웹캠과 호환되는 모델 체크포인트가 필요합니다. 처음 사용할 때는 카메라와 화면을 고정한 상태에서 좌표를 보정하세요.

<details><summary><b>환경 설치와 실행 명령</b></summary>

기록된 실행 환경은 [environment.yml](environment.yml)에 있습니다. 실시간 프로그램에는 호환되는 모델 가중치, 웹캠, 사용자 보정이 필요합니다. 또한 이 프로그램은 마우스 포인터를 제어합니다. 가중치와 개인 보정 데이터는 여기에서 제공하지 않습니다. 저장소를 복제한 뒤 전체 시연을 실행하려면 이 자료를 별도로 준비하는 과정이 필요합니다.

카메라를 열거나 포인터를 제어하지 않고 Python 소스의 구문을 검사했습니다. 원래 보고서와 소스 이력에는 공동 저작 이력이 유지되어 있습니다.

[원본 저장소](https://github.com/oldprize47/DLIP_FinalProject2025_GazeMouse). 원래 이력과 기여 표기를 유지했습니다.

---

</details>

<details><summary><b>데이터 수집, 학습, 사용자 보정과 키보드 사용</b></summary>

[기존 상세 튜토리얼 전체 보기](README.original.md) · [환경 설정과 단계별 코드 설명](README.original.md#3-tutorial-procedure)

기존에 작성한 환경 설정, 데이터 수집, 학습, 실시간 실행, 보정과 키보드 사용 설명은 위 원문에 그대로 보존되어 있습니다. 아래는 실행 순서를 빠르게 찾기 위한 안내입니다.

1. **환경 준비:** 전체 소스가 있는 [GazeMouse](https://github.com/oldprize47-SH/GazeMouse)를 내려받고 프로젝트 폴더에서 다음 명령을 실행합니다.

   ```sh
   conda env create -f environment.yml
   conda activate Gaze_mouse_fgi
   ```

2. **눈 이미지 수집:** `make_csv_custom.py`에서 저장 폴더와 CSV 경로를 정한 뒤 실행합니다. 화면의 목표를 바라보며 `Space`로 이미지를 수집하고 `Esc`로 종료합니다. 목표별 수집량과 이어서 수집하는 방법은 원문 STEP 1을 참고하세요.
3. **모델 학습:** `train.py`의 데이터와 저장 경로를 맞춘 뒤 학습합니다. 데이터 분할, 체크포인트와 평가 과정은 원문 STEP 2에 설명되어 있습니다. 학습 결과는 실시간 프로그램의 `CKPT` 설정과 일치해야 하며, 기본 파일명은 `model_weights.pth`입니다.
4. **실시간 실행:** 호환되는 가중치를 준비한 뒤 `python main.py`를 실행합니다. 웹캠이 켜지고 실제 마우스 포인터를 제어하므로 종료 키 `Esc`를 먼저 확인해 주세요.
5. **사용자 보정:** `c`로 보정을 시작하고 화면의 안내를 따릅니다. 저장된 `calib.npy`를 불러오려면 `Space`를 누릅니다. 사용자나 카메라 위치가 달라졌다면 다시 보정합니다.
6. **포인터와 클릭:** 보정 후 시선에 따라 포인터가 이동합니다. 원문은 일정 시간 시선을 고정해 포인터를 잠근 뒤 두 눈을 깜박여 클릭하는 순서를 설명합니다. `m`은 창 배치를 바꾸며 `Esc`는 종료합니다. 세부 임계값과 화면 키보드 설명도 원문에 있습니다.

가중치와 개인 보정 데이터는 별도로 준비해야 합니다. 위 안내는 원래 튜토리얼과 현재 소스의 설정·단축키를 대조한 것으로, 이번 문서 복원에서 웹캠 실행이나 모델 재학습을 수행하지는 않았습니다.

구현을 처음 살펴본다면 [main.py](main.py)의 실시간 프레임 처리 루프와 포인터 조작부터 읽는 것이 도움이 됩니다. 이어서 [gaze_utils.py](gaze_utils.py)의 보정과 전처리 단계, [fginet.py](fginet.py)의 신경망을 살펴볼 수 있습니다. 이 순서로 읽으면 모델 내부 구조를 살펴보기 전에 인터페이스가 모델에 요구하는 역할을 이해할 수 있습니다.

프로젝트 내용을 살펴보는 데는 웹캠이 필요하지 않습니다. 실시간 시연을 재현하려면 먼저 호환되는 실행 환경과 모델 체크포인트를 준비하고, 사용자와 화면에 맞춰 보정해야 합니다. 학습된 모델과 유효한 보정값은 저장소나 환경 설치만으로 제공되지 않으므로, 실행 전에 별도로 준비해야 합니다.

</details>

---

<a id="english"></a>

## Webcam gaze mouse

[한국어](#korean)　[Code walkthrough](#code-walkthrough)

I collected and preprocessed eye images, implemented the gaze model, and trained and evaluated it. 김선우 built the click logic and on-screen keyboard. We calibrated the pointer together. The preview reconstructs the recorded eye movement and pointer path from the [original demo](https://www.youtube.com/watch?v=VR9T6X-zanU).

[Usage tutorial](#usage-tutorial)

### From gaze to a click

I adapted [FGI-Net by Zhang and Wang (2024)](https://arxiv.org/abs/2411.18064v1) to concatenate features from three fusion stages before predicting a pair of screen coordinates. The application fits a linear correction to a few known screen targets for each user and smooths successive estimates. Holding the gaze still locks the pointer. Blinking both eyes then triggers a click.

### Results

MAE is the mean absolute error in screen-coordinate pixels; FPS is the number of frames processed per second. The original report recorded a validation MAE of 66.77 px, a test MAE of 67.71 px and approximately 22–24 FPS. The split was made at image level, so nearby frames may have appeared in different splits. These figures are internal results from the course project, not an independent-user benchmark. Training and measurement were not repeated for this portfolio copy.

### Code walkthrough

| Step | File | Role and next step |
|---|---|---|
| 1 | [make_csv_custom.py](make_csv_custom.py) | Collect eye images and screen-coordinate labels for training. |
| 2 | [eye_patch_dataset.py](eye_patch_dataset.py) | Load images and labels as a training dataset. |
| 3 | [fginet.py](fginet.py) | Inspect the network used to predict gaze coordinates. |
| 4 | [train.py](train.py) | Connect data and model for training, evaluation and checkpoints. |
| 5 | [gaze_utils.py](gaze_utils.py) | Inspect preprocessing and calibration helpers for live use. |
| 6 | [main.py](main.py) | Follow the live loop from webcam input through prediction, calibration, pointer movement and clicks. |
| 7 | [keyboard.py](keyboard.py) | This is the screen-keyboard component developed by the teammate. |

The [original tutorial and documentation](README.original.md) remain available in full.

### Usage tutorial

<details><summary><b>Setup and usage</b></summary>

The recorded environment is in [environment.yml](environment.yml). The live program needs compatible model weights, a webcam and user calibration. It also controls the mouse pointer. The weights and personal calibration data are not supplied here. After cloning, you will need to prepare these before running the full demo.

The Python source was checked for syntax without opening the camera or controlling the pointer. The original report and source history retain the joint authorship.

[Original repository](https://github.com/oldprize47/DLIP_FinalProject2025_GazeMouse). Original history and attribution are retained.

[Read the original detailed tutorial](README.original.md) · [Environment setup and step-by-step code walkthrough](README.original.md#3-tutorial-procedure)

The original environment setup, data collection, training, live interaction, calibration and keyboard instructions remain available in full. This is a quick route through that workflow.

1. **Prepare the environment:** download the complete [GazeMouse](https://github.com/oldprize47-SH/GazeMouse) source and run these commands from the project directory.

   ```sh
   conda env create -f environment.yml
   conda activate Gaze_mouse_fgi
   ```

2. **Collect eye images:** configure the output folder and CSV path in `make_csv_custom.py`, then run it. Look at each displayed target, press `Space` to capture images and `Esc` to exit. Original STEP 1 explains capture counts and resuming collection.
3. **Train the model:** set the data and output paths in `train.py`. Original STEP 2 covers splitting data, checkpoints and evaluation. The resulting weights must match the live application's `CKPT` setting, which defaults to `model_weights.pth`.
4. **Run the interface:** once compatible weights are available, run `python main.py`. This opens the webcam and controls the actual mouse pointer; `Esc` exits.
5. **Calibrate:** press `c` and follow the on-screen targets. Press `Space` to load the saved `calib.npy`. Recalibrate when the user or camera position changes.
6. **Move and click:** after calibration, gaze moves the pointer. The original tutorial describes holding gaze to lock the pointer, then blinking both eyes to click. Press `m` to change window placement or `Esc` to exit. Threshold settings and the screen keyboard are described in the full tutorial.

Model weights and personal calibration data need separate preparation. These instructions were checked against the original tutorial and current source settings and key bindings; no webcam run or retraining was performed during this documentation restoration.

If you are new to the implementation, [main.py](main.py) is a useful starting point for the live frame loop and pointer interaction. From there, [gaze_utils.py](gaze_utils.py) explains the calibration and preprocessing steps, and [fginet.py](fginet.py) defines the network. This order shows what the interface needs from the model before going into the model's internal structure.

You can explore the project without a webcam. To reproduce the live demo, first prepare a compatible environment and model checkpoint, then calibrate for the user and screen. The trained model and a valid calibration need separate preparation; opening the repository or installing the listed environment does not provide them.

</details>

---

[박상헌 포트폴리오](https://github.com/oldprize47-SH)　[처음으로 ↑](#korean)
