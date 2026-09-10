# Human vs AI Rock Paper Scissors Game

A real-time Rock Paper Scissors game that uses a webcam and a CNN model to detect your hand gesture, then pits you against an adaptive AI opponent.

## How It Works

The webcam captures a fixed Region of Interest (ROI) on screen. Each frame is resized, normalized, and fed into a pre-trained Keras CNN that classifies your hand as **rock**, **paper**, or **scissors** (only accepted at ≥85% confidence).

The AI opponent commits its move *before* seeing your hand, then adapts over time using pattern matching:

| Round | AI Strategy |
|-------|-------------|
| 1 | Pure random |
| 2 | Counters your most frequent move |
| 3+ | Predicts from 2-move history, falls back to 1-move, then frequency |

A 10% random noise factor keeps the AI from being too predictable.

## Controls

| Key | Action |
|-----|--------|
| *(none)* | Game runs automatically with a 3-second countdown |
| `R` | Restart the game |
| `Q` | Quit |

## Requirements

```
opencv-python
tensorflow / keras
numpy
```

## ⚠️ Important: Background Recommendation

For best results, **use a plain white background** when playing. The model was trained on images with white backgrounds, so using a different background may cause incorrect gesture predictions and reduce accuracy significantly.

## Dataset

The CNN model was trained on the Rock Paper Scissors image dataset sourced from Kaggle:
[https://www.kaggle.com/datasets/drgfreeman/rockpaperscissors/data](https://www.kaggle.com/datasets/drgfreeman/rockpaperscissors/data)

## Setup

1. Train or download an RPS CNN model and update `MODEL_PATH`.
2. Adjust the ROI coordinates (`x, y, w, h`) to match your camera frame.
3. Run.

## Scoring

First to **5 round wins** takes the game.
