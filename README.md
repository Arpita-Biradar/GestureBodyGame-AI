# GestureBodyGame-AI

**Camera controlled gesture runner with adaptive, rule based controls and an optional sequence learning pipeline.**

GestureBodyGame-AI is a desktop runner built with Python, Pygame, OpenCV, and MediaPipe. Players steer a three lane runner with body or hand movements. Per mode calibration stores useful personal baselines. Recorded feature sequences can be used to train a TensorFlow/Keras classifier; optional Keras or TensorFlow Lite inference evaluates live sequences and can supply gameplay predictions when enabled.

> The checked in Python game uses heuristic gesture recognition for gameplay by default. No trained model or sample dataset is included. Inference is disabled without an enabled runtime and model file. JSONL recording is enabled by the tracked ML configuration's `record_dir` setting, despite its recording flags being false; records are written only for tracked gestures. The ignored local config also enables both stream flags in this development workspace.

## Project Overview

The repository has two game implementations:

- **Python desktop game (root `main.py`)**: the primary runnable application, with home and mode selection screens, calibration, webcam based controls, a 3D styled runner rendered in Pygame, session metrics, and a statistics view.
- **Unity module (`UnityProject/`)**: C# gameplay and UI scripts with a setup guide. It is a separate implementation; the Python controllers and ML pipeline are not connected to it. Its guide describes scene and prefab setup required in Unity.

There is also an earlier Python implementation under `src/`. The root launcher does not import it; it launches `core.game.Game`.

## Problem Statement

Gesture controlled games need to translate noisy camera observations into responsive actions while accommodating different users and control needs. A useful implementation must handle landmark visibility, motion jitter, camera conditions, and different interaction styles without requiring a keyboard for every action.

## Our Solution

The Python game captures webcam frames and runs MediaPipe Pose for body controls or MediaPipe Hands alongside Pose for hand controls. Controllers apply smoothing, profile specific rules, confidence estimates, and calibrated thresholds to convert landmarks into lane, jump, and duck state. Pygame combines this state with keyboard input and updates the runner, collision handling, score, collectibles, and session dashboard.

The controllers extract numerical features, buffer them into fixed length sequences, and write controller-labeled JSONL records under the checked in configuration. TensorFlow model inference and model training are optional. A separate training script builds a small sequence classifier and exports Keras and TFLite files; you must train a model before inference can use learned weights.

## Key Features

- Four profiles: Kids, Elderly, Disabled Leg (hand controls), and Disabled Hand (pose controls).
- Body pose controls for steering, jumping, and ducking; hand controls for lane selection, jumping, and ducking.
- Webcam preview with detected landmarks, lighting normalization, and One Euro filtering.
- A guided, approximately three second neutral calibration flow with per mode JSON persistence.
- Keyboard controls alongside camera controls.
- Randomized obstacles and coins, score and combo tracking, and a session statistics dashboard.
- Pose and hand feature recording to JSONL (enabled by the checked in `record_dir` setting).
- Optional TensorFlow/Keras and TensorFlow Lite sequence inference.
- Resizable Pygame window and bundled jump/hit sound effects.

## How It Works

```mermaid
flowchart TD
    A[Run python main.py] --> B[Home and mode selection]
    B --> C[Load mode configuration and calibration profile]
    C --> D[Open webcam]
    D --> E[Flip frame and normalize lighting]
    E --> F{Selected control type}
    F -->|Pose| G[MediaPipe Pose landmarks]
    F -->|Hand| H[MediaPipe Hands and Pose landmarks]
    G --> I[Filter landmarks and apply profile rules]
    H --> J[Summarize hands and apply hand rules]
    I --> K[MovementState]
    J --> K
    K --> L[Extract feature vector and update sequence buffer]
    L --> I2{Inference model loaded?}
    I2 -->|Yes| I3[Optional prediction and confidence threshold]
    I2 -->|No| J2[Keep heuristic state]
    I3 --> P{Gameplay override enabled?}
    P -->|Yes| Q[Use accepted ML label]
    P -->|No| J2
    L --> R[Record tracked state to JSONL when configured]
    J2 --> M[Merge gesture state with keyboard input]
    Q --> M
    M --> N[Update player, obstacles, coins, score, and metrics]
    N --> O[Draw game, camera preview, HUD, and statistics]
```

### Startup to gameplay

`main.py` creates `core.game.Game` and starts its Pygame loop. The loop handles UI events and delegates updates to the active screen state: home, mode selection, calibration, playing, game over, or stats. Choosing a mode builds either `PoseController` or `HandController` and loads the saved calibration values for that mode. The default launcher starts at the home screen; passing a mode config in code can start directly in play.

Controllers open camera index `0`, request 640×480 frames, mirror the image, and apply `LightingNormalizer`. MediaPipe processes RGB frames. If detection succeeds, the controller filters relevant landmark coordinates, applies gesture rules, and returns a `MovementState` plus an optional preview surface. The game passes gesture state and keyboard state to `PlayerController`, then updates the player and `Level`. `GameManager` tracks session time, progress, intensity, combo, and sampled history for the HUD and charts. Its calorie value is a code-based estimate derived from pace and movement intensity, not a measurement from a wearable or physiological model.

### Architecture

```mermaid
flowchart LR
    Main[main.py] --> Game[core/game.py: Game loop and screens]
    Game --> Modes[config/modes.py]
    Game --> Store[core/calibration_store.py]
    Game --> Controller{Controller by mode}
    Controller --> Pose[controllers/pose_controller.py]
    Controller --> Hand[controllers/hand_controller.py]
    Pose --> Vision[OpenCV and MediaPipe Pose]
    Hand --> Vision2[OpenCV, MediaPipe Hands and Pose]
    Pose --> ML[gesture_ml feature/runtime/logger]
    Hand --> ML
    ML -. optional .-> Model[User supplied Keras or TFLite model]
    ML -. configured .-> JSONL[ml_data/*_samples.jsonl]
    Game --> Input[core/player_controller.py]
    Input --> Player[core/player.py]
    Game --> Level[core/level.py]
    Game --> Metrics[core/game_manager.py]
    Game --> UI[core/ui_manager.py and screens/]
    Train[tools/train_gesture_model.py] --> JSONL
    Train --> Model
```

## Technologies and Tools

| Technology | Use | Version information in repository |
|---|---|---|
| Python | Application and training code | No Python version pinned |
| Pygame | Window, input, drawing, and audio | `2.6.1` |
| MediaPipe | Pose and hand landmark tracking | `0.10.9` |
| NumPy | Feature vectors and sequences | `1.26.4` |
| OpenCV (`cv2`) | Camera capture and image processing | Imported by the application; not explicitly pinned in `requirements.txt` |
| TensorFlow / TensorFlow Lite | Optional model training and inference | Optional; not pinned or installed by `requirements.txt` |
| Unity / C# | Separate Unity runner scripts | No Unity editor version specified |

## Machine Learning Implementation

The ML layer is an optional extension of the heuristic controllers:

1. `gesture_ml/features.py` creates a fixed feature vector from selected pose landmarks or hand summaries plus pose context.
2. `MotionSequenceBuffer` in `gesture_ml/runtime.py` stores the most recent configured number of vectors. The default sequence length is 20 frames. Snapshots can be zero-padded before the buffer fills; runtime inference waits until the model's required sequence length is present.
3. When enabled and given an existing model path, runtime loads either `.tflite` through `tf.lite.Interpreter` or another supported Keras model through `tf.keras.models.load_model`.
4. It turns output scores into probabilities when needed, selects the maximum score, and returns a prediction only when it meets the configured minimum confidence (default `0.80`).
5. By default, predictions can augment the confidence/message while heuristic gameplay decisions remain in force. Setting the stream override flag makes an accepted ML label determine the movement state.

`tools/train_gesture_model.py` reads JSONL records, ignores unknown labels and inconsistent sequence shapes, shuffles a deterministic split, and trains a Conv1D + bidirectional LSTM + dense softmax classifier. It exports `.keras`, `.tflite`, and a TFLite `.labels.json` file. With fewer than eight usable samples the script does not create a validation split; it still fits a model, so such a run is not evidence of generalization. The trainer reports validation metrics only when a validation set exists.

No model artifact, trained weights, benchmark, or training dataset is checked in. TensorFlow is not part of the base requirements. Install a TensorFlow build compatible with your Python and platform separately if you intend to train or run models.

## Gesture Recognition Process

### Rule based controls (default)

`PoseController` uses selected pose landmarks, visibility checks, profile-specific thresholds and hold behavior, and smoothed positions to determine lane, jump, and duck. Pose profiles include kids, elderly, and disabled hand. `HandController` summarizes extended fingers and wrist positions; open-hand holds steer or center, both raised wrists trigger a jump, and fists or calibrated lower-hand positions can trigger duck. The disabled-leg profile uses hand control.

Controller confidence values are heuristic scores derived from gesture geometry and signal clarity. They are not calibrated probabilities or measured recognition accuracy. Missing landmarks produce untracked movement state and explanatory status text.

### ML based controls (optional)

ML is only active when configuration enables it and a valid model path is available. The controller extracts the stream's feature vector each frame and supplies it to the runtime. Inference is observational unless `override_gameplay` is enabled. The label order defaults to `CENTER`, `LEFT`, `RIGHT`, `JUMP`, `DUCK`, `NONE`; a labels JSON sidecar can supply a model-specific order.

## Dynamic Calibration

Before play, the calibration screen collects about three seconds of valid neutral-pose samples (90 samples at the game's configured 30 FPS target, though actual capture timing can vary). It averages available measurements and saves them by mode in `config/user_calibration.json`. Pose values can include torso center and shoulder baselines, wrist baselines, body scale, arm length, and a dominant-hand visibility score. Hand calibration records left/right wrist resting heights and can also save pose measurements.

Controllers use the stored values to adapt movement and gesture thresholds to the player's camera position and body scale. Calibration is a baseline aid, not a learned identity or a guarantee that every gesture will be recognized. The calibration screen allows restarting capture; when a saved profile exists, `S` can skip sampling. The checked in calibration JSON currently contains profiles for all four modes. If no usable saved profile exists and camera samples cannot be collected, Escape returns to mode selection rather than starting the run.

## Supported Game Modes and Accessibility

| Mode | Controller | Profile behavior |
|---|---|---|
| Kids Mode | Pose | Higher starting pace and more sensitive gesture profile |
| Elderly Mode | Pose | Lower starting pace and gentler profile settings |
| Disabled Leg Mode | Hands | Hand gestures provide lane and action controls; lower-hand duck behavior is supported |
| Disabled Hand Mode | Pose | Pose controls are used with a profile tuned separately from the other pose modes |

These are selectable control profiles, not a clinical or accessibility certification. Keyboard input is available during gameplay: left/right steer, up jumps, and down holds duck. If the camera fails after gameplay begins, the controller reports an unavailable-frame message and the game loop continues, so keyboard input remains usable. Calibration itself requires valid camera samples unless a saved profile exists and the player presses `S` to skip it.

## Data Collection and Model Training

The tracked `config/gesture_ml.json` sets `record_dir` to `ml_data`. The config loader treats a configured recording directory as enabling recording, even when `record_samples` is false. The current workspace's ignored `config/gesture_ml.local.json` additionally sets both stream recording flags to true; it is not included in a fresh clone. As a result, the Python game records tracked gestures in a fresh checkout too. The logger writes controller-labeled sequences to `ml_data/pose_samples.jsonl` or `ml_data/hand_samples.jsonl`. A record includes timestamp, stream, heuristic gesture label, tracking and movement fields, confidence, feature sequence, and mode/profile metadata. Repeated records of the same label are rate-limited by `record_interval_seconds` (default 0.4 seconds). Labels come from the active heuristic controller, so this imitates the existing rules; it is not independently annotated ground truth. The logger does not record frames or images. Recording does not require TensorFlow; model training and inference do.

From the project root, install TensorFlow separately, collect samples, and train:

```powershell
$env:GBG_ML_POSE_RECORD_SAMPLES = "1"
$env:GBG_ML_HAND_RECORD_SAMPLES = "1"
py main.py
```

Use gestures in the game to collect examples. With the checked in config these flags are redundant but explicit; they also make the intent clear if you remove `record_dir` from the JSON config. Only tracked states are written by the logger, so the `NONE` class is normally omitted and cannot be learned from this collection path. Then train a model for a stream:

```powershell
py tools/train_gesture_model.py --stream pose
py tools/train_gesture_model.py --stream hand
```

Default inputs are `ml_data/<stream>_samples.jsonl`; outputs go to `model_artifacts/`. To override paths, use `--input` and `--output-dir`. To enable inference, point the stream config at the generated model:

```powershell
$env:GBG_ML_POSE_ENABLED = "1"
$env:GBG_ML_POSE_MODEL = "model_artifacts/pose_gesture_model.tflite"
py main.py
```

To let predictions control play, also set `GBG_ML_POSE_OVERRIDE=1` (or the corresponding hand variable). Validate a model on representative data before using override; the included trainer uses a simple random split and does not report per-class metrics. Its output layer is sized for all six default labels even if the recordings omit a class, so missing classes can leave output categories without training examples.

## Project Folder Structure

```text
.
├── main.py                    # Primary Python application entry point
├── requirements.txt           # Pinned base dependencies
├── config/                    # Game modes, ML defaults, calibration profiles
├── controllers/               # Pose and hand recognition controllers
├── core/                      # Game loop, player, level, UI, calibration, metrics
├── screens/                   # Home, mode selection, calibration screens
├── gesture_ml/                # Feature extraction, optional inference, JSONL logger
├── tools/train_gesture_model.py
├── assets/sfx/                # Bundled sound effects
├── src/                       # Earlier, separate Python runner implementation
├── TENSORFLOW_GESTURES.md     # Additional ML workflow notes
└── UnityProject/              # Separate C# Unity runner module and setup guide
```

## Installation and Setup

### Requirements

- Windows, macOS, or Linux with a supported Python environment and webcam.
- Python version compatible with the pinned MediaPipe and NumPy releases; the repository does not declare a Python version.
- Camera access for gesture controls. Keyboard controls can be used if the camera is unavailable.
- TensorFlow is only needed for optional model training and inference.

### Install (Windows PowerShell)

```powershell
git clone <repository-url>
cd GestureBodyGame-AI
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
pip install opencv-python
```

If PowerShell blocks virtual environment activation, activate from Command Prompt with `.venv\Scripts\activate.bat`. Replace `<repository-url>` with the actual Git remote URL; it is not recorded in the project files.

On macOS or Linux, use the platform's Python launcher and activation script:

```bash
git clone <repository-url>
cd GestureBodyGame-AI
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
pip install opencv-python
```

`requirements.txt` pins NumPy 1.26.4, MediaPipe 0.10.9, and Pygame 2.6.1. OpenCV is imported directly by the controllers and preprocessing code, but is not listed as an explicit requirement, so the setup commands install `opencv-python` separately. TensorFlow is not included in base installation.

## Running the Application

Run the primary game from the repository root:

```powershell
py main.py
```

Use the home screen and select a mode. Calibration begins before the run. Keyboard actions are available during play: **Left/Right** change lanes, **Up** jumps, and **Down** ducks. Escape returns to mode selection from play.

The separate Unity module is not launched by this command. Follow [`UnityProject/README_UnityRunner.md`](UnityProject/README_UnityRunner.md) to assemble its scenes and configure Unity.

## Configuration and Environment Variables

Game mode values live in `config/modes.py`. User calibration is read and written in `config/user_calibration.json`. ML defaults live in `config/gesture_ml.json`; `config/gesture_ml.local.json` is supported by the loader for machine-specific overrides. It is ignored by Git and is present in this development workspace, but is not included in a fresh clone. Environment variables override JSON settings. The tracked `record_dir: "ml_data"` enables sample recording even though the tracked `record_samples` flags are false. Inference remains disabled by default because there is no configured model path and `enabled` is false.

| Variable | Purpose |
|---|---|
| `GBG_ML_ENABLED` | Global inference enable flag |
| `GBG_ML_POSE_ENABLED`, `GBG_ML_HAND_ENABLED` | Per-stream inference enable flags |
| `GBG_ML_MODEL` | Global model path |
| `GBG_ML_POSE_MODEL`, `GBG_ML_HAND_MODEL` | Per-stream model path |
| `GBG_ML_OVERRIDE` | Global flag allowing predictions to control gameplay |
| `GBG_ML_POSE_OVERRIDE`, `GBG_ML_HAND_OVERRIDE` | Per-stream gameplay override |
| `GBG_ML_MIN_CONFIDENCE` | Global minimum accepted ML score (default `0.80`) |
| `GBG_ML_SEQUENCE_LENGTH` | Global sequence length (default `20`, minimum `4`) |
| `GBG_ML_RECORD_SAMPLES` | Global sample recording flag; a configured recording directory also enables recording |
| `GBG_ML_POSE_RECORD_SAMPLES`, `GBG_ML_HAND_RECORD_SAMPLES` | Per-stream sample recording flags |
| `GBG_ML_RECORD_DIR` | Global recording directory (when set, recording is enabled) |
| `GBG_ML_POSE_RECORD_DIR`, `GBG_ML_HAND_RECORD_DIR` | Per-stream recording directory |
| `GBG_ML_RECORD_INTERVAL` | Global minimum same-label write interval in seconds (default `0.4`) |

Equivalent stream-specific variables exist for `MIN_CONFIDENCE`, `SEQUENCE_LENGTH`, and `RECORD_INTERVAL`. Relative model and recording paths resolve from the project root. A configured model path enables inference for that stream even if its `enabled` setting is false; there is no separate path-based opt-out.

## Requirements and Dependencies

The base install uses the three packages pinned in `requirements.txt`: NumPy, MediaPipe, and Pygame, plus `opencv-python` installed separately because the application imports `cv2` directly. Optional TensorFlow installation is not pinned in this project; select a build compatible with your Python version and platform. No automated test suite or packaging metadata is included.

## Screenshots and Demo

No screenshots or recorded demo are included in the repository. Add captures here when available, for example:

```markdown
![Mode selection screen](docs/images/mode-selection.png)
![Gameplay and webcam preview](docs/images/gameplay.png)
```

## Future Improvements

- Declare and pin a supported Python version and all direct runtime dependencies, including OpenCV.
- Add automated tests for landmark feature shapes, calibration persistence, state transitions, and ML data parsing.
- Build a balanced, independently labeled dataset and evaluate per class performance on held out players and sessions.
- Add inference exception handling so a model runtime error can safely fall back to heuristic control.
- Add reproducible TensorFlow setup guidance and document tested TensorFlow versions.
- Add screenshots, a short demo, and a verified repository URL.
- Clarify the relationship and maintenance status of the root Python game, `src/` prototype, and Unity module.

## Challenges and Solutions

| Challenge | Implementation |
|---|---|
| Landmark jitter | One Euro filters smooth selected coordinates before gesture thresholds are applied. |
| Different camera exposure | `LightingNormalizer` adjusts brightness with bounded gain and CLAHE on luminance. |
| Different body scale and neutral posture | Calibration averages valid measurements and persists baselines by mode. |
| Camera open/read failure | Controllers return an explanatory state; the Pygame loop continues and keyboard input can still control the player. |
| Optional model unavailable | Runtime records status for disabled configuration, missing path/file, TensorFlow import failure, or model loading failure; no prediction is returned when no backend loads. |
| Model inference failure after loading | Inference exceptions are not caught by the runtime, so a failure during prediction may interrupt the game loop. |

## Contributors

No contributor names or attribution metadata are present in the repository. Add project authors and maintainers here.

## Contributing

Contributions are welcome. Before opening a pull request:

1. Describe the behavior or documentation change and the affected game mode or pipeline.
2. Keep optional ML dependencies optional and document any new configuration.
3. For recognition changes, include representative camera conditions and explain how thresholds or labels were validated.
4. Avoid committing webcam recordings, personal calibration data, generated datasets, or model artifacts unless they are intentionally prepared for public release.
5. Update this README when commands, dependencies, or user-facing behavior change.

## License

No license file or license declaration is included. Add a license before distributing or accepting reuse under open-source terms.
