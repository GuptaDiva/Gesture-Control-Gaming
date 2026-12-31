# Gesture Control Gaming

Play keyboard-driven games with hand gestures. A webcam feed is passed through MediaPipe Hands to find and crop the hand, a small CNN classifies the gesture, and PyAutoGUI turns the prediction into key presses (arrow keys and space), which suits racing and endless-runner style games.

## Demo

![Gesture to key press demo](assets/smashkarts_demo.gif)

![All six mapped gestures](assets/smashkarts_overview.png)

Left panel: the hand detector and CNN running on clips from the dataset, with the real predicted gesture and confidence. Right panel: a Smash Karts frame captured separately while the same key was pressed. The two halves were not recorded together, so this illustrates the mapping and is not a recording of gesture-driven gameplay.

Game shown: [Smash Karts](https://smashkarts.io) by Tall Team.

## How it works

```
Webcam frame
   -> MediaPipe Hands (detect hand, 21 landmarks)
   -> crop hand bounding box (+10 px padding)
   -> grayscale, resize to 64x64, scale to [0, 1]
   -> CNN (7-class softmax)
   -> PyAutoGUI key event
```

## Gesture to key mapping

| Gesture | Key action | Typical use |
|---|---|---|
| `one` | Hold Right arrow for 2 s | Steer right |
| `thumbs up` | Hold Left arrow for 2 s | Steer left |
| `revolt` | Press Down arrow | Brake / duck |
| `open hand` | Press Space | Jump / nitro |
| `cheese` | Press and hold Up arrow | Start accelerating |
| `okay` | Release Up arrow | Stop accelerating |
| `spiderman` | Not mapped yet | Free for a custom action |

`cheese` and `okay` work as a toggle pair: one starts holding the Up key, the other lets go of it.

## Dataset

Short video clips (RGB and depth, several subjects) for 7 gesture classes, stored under `dataset/<gesture>/`.

| Gesture | Videos (.avi) | Extracted frames | Cropped hands | Augmented crops |
|---|---|---|---|---|
| cheese | 44 | 1,708 | 723 | 5,156 |
| okay | 36 | 1,706 | 614 | 4,598 |
| one | 110 | 4,532 | 1,165 | 6,974 |
| open hand | 106 | 5,266 | 1,638 | 8,030 |
| revolt | 92 | 3,958 | 1,173 | 6,873 |
| spiderman | 22 | 872 | 323 | 2,733 |
| thumbs up | 85 | 3,429 | 1,269 | 7,133 |
| **Total** | **495** | **21,471** | **6,905** | **41,497** |

Each gesture folder contains:

- `N.avi`: the raw clips
- `N_frames/`: every frame of clip `N` as JPG
- `cropped_hands/`: hand-only crops produced with MediaPipe
- `cropped_hands_augmented/`: augmented crops (rotation, shift, shear, zoom, horizontal flip)

The classes are imbalanced (`spiderman` has the fewest samples, `open hand` the most), which is why the augmentation step exists.

## Models

Three approaches were tried in `model.ipynb`:

| Approach | Input | Saved as | Result |
|---|---|---|---|
| Baseline CNN | Full frames, 64x64 grayscale | `gesture_recognition_model.h5` | ~97% train accuracy, but validation accuracy near 0. `validation_split` takes the last 20% of an unshuffled, class-ordered array, so the validation set held classes the model barely saw. |
| **CNN on cropped hands** | MediaPipe hand crops, 64x64 grayscale | `gesture_recognition_cnn_model.h5` | ~99% train, ~89 to 90% validation accuracy (shuffled 80/20 split, 15 epochs). This is the model used for live control. |
| LSTM on landmarks | Sequences of 30 frames x 63 landmark values | not saved | Stuck at ~24% validation accuracy, training stopped early. |

Architecture of the cropped-hands CNN:

```
Conv2D(32, 3x3) -> MaxPool -> Conv2D(64, 3x3) -> MaxPool -> Conv2D(128, 3x3) -> MaxPool
-> Flatten -> Dense(128, relu) -> Dense(7, softmax)
```

Trained with Adam and categorical cross-entropy. TensorBoard logs are in `Logs/`.

## Repository structure

```
.
├── dataset/                           # raw clips, frames, hand crops, augmented crops
├── Logs/                              # TensorBoard train/validation logs
├── model.ipynb                        # data prep, training and live control
├── rename.py                          # renames files in each gesture folder to 1.ext, 2.ext, ...
├── gesture_recognition_model.h5       # baseline CNN (full frames)
├── gesture_recognition_cnn_model.h5   # CNN on cropped hands (used for live control)
└── requirements.txt
```

## Getting started

Requirements: Python 3.10 to 3.12 and a webcam.

```bash
git clone https://github.com/GuptaDiva/Gesture-Control-Gaming.git
cd Gesture-Control-Gaming

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

pip install opencv-python pyautogui tensorflow mediapipe numpy scikit-learn jupyter
```

Note: `requirements.txt` currently lists only part of what the notebook imports, so use the command above. The repository is about 1.5 GB because the dataset is committed, so the clone takes a while.

## Usage

Open the notebook:

```bash
jupyter notebook model.ipynb
```

### Play with the pretrained model

1. Run the last live-control cell (the one that loads `gesture_recognition_cnn_model.h5`).
2. Click on your game window so it has keyboard focus.
3. Show a gesture to the webcam. The predicted key action is printed and sent to the game.
4. Press `q` in the preview window to quit.

### Retrain on your own gestures

1. Record clips into `dataset/<gesture>/` and run `python rename.py` to number them.
2. Run the notebook cells in order:
   - extract frames from the videos
   - crop hands with MediaPipe into `cropped_hands/`
   - (optional) augment the crops
   - train the cropped-hands CNN, which saves `gesture_recognition_cnn_model.h5`
3. Run the live-control cell.

To change controls, edit the `if / elif` block in the live-control cell and the `gesture_dirs` list if you add or remove classes.

Monitor training with:

```bash
tensorboard --logdir Logs
```

## Limitations and next steps

- The live loop sleeps for 2 seconds while holding Left or Right, so steering blocks new predictions for that time.
- There is no confidence threshold or "no gesture" class, so every detected hand triggers some prediction.
- Frames from the same clip land in both train and validation sets, so the ~90% validation accuracy is likely optimistic. Splitting by video would give a fairer number.
- The augmented crops are generated but not yet used in a training run.
- `spiderman` has no key bound to it.
- The landmark LSTM needs rework (per-clip sequences instead of a sliding window across the whole dataset) before it can compete with the CNN.

## Tech stack

Python, TensorFlow / Keras, MediaPipe Hands, OpenCV, PyAutoGUI, NumPy, scikit-learn, TensorBoard

## Author

[Diva Gupta](https://github.com/GuptaDiva)
