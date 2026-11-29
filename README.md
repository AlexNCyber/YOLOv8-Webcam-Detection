# YOLOv8 Real-Time Webcam Object Detection

Run a pretrained [YOLOv8](https://docs.ultralytics.com/) model on your own webcam (or a video file) and detect objects live, with boxes, labels, confidence scores and an FPS counter.

## Features

- Live detection from any webcam, or from a video file
- Choose any YOLOv8 size (`n`, `s`, `m`, `l`, `x`) to trade speed for accuracy
- Filter to specific classes (e.g. people only)
- Optional recording of the annotated video
- Screenshot and pause hotkeys
- Auto-selects CPU, CUDA or Apple Silicon (MPS), or set it manually

## Requirements

- Python 3.9+
- A webcam (or a video file)

## Installation

```bash
git clone https://github.com/AlexNCyber/YOLOv8-Webcam-Detection.git
cd YOLOv8-Webcam-Detection

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

pip install -r requirements.txt
```

The model weights (`yolov8n.pt` by default) download automatically on the first run.

## Usage

```bash
python webcam_yolo.py
```

### Options

| Flag | Default | Description |
|------|---------|-------------|
| `--model` | `yolov8n.pt` | Weights file: `yolov8n/s/m/l/x.pt` or your own trained model |
| `--source` | `0` | Camera index, or path to a video file |
| `--conf` | `0.4` | Confidence threshold |
| `--iou` | `0.45` | NMS IoU threshold |
| `--imgsz` | `640` | Inference image size |
| `--device` | auto | `cpu`, `cuda:0`, or `mps` |
| `--classes` | all | Only detect these class IDs, e.g. `--classes 0 2` |
| `--width` / `--height` | `1280` / `720` | Requested camera resolution |
| `--save` | none | Write annotated video to this path, e.g. `out.mp4` |

### Examples

```bash
python webcam_yolo.py --model yolov8s.pt          # more accurate
python webcam_yolo.py --classes 0                 # people only
python webcam_yolo.py --source clip.mp4 --save out.mp4
python webcam_yolo.py --device mps                # Apple Silicon GPU
```

### Hotkeys

| Key | Action |
|-----|--------|
| `q` / `Esc` | Quit |
| `s` | Save screenshot to `screenshots/` |
| `p` | Pause / resume |

## Troubleshooting

- **"Could not open source"**: try `--source 1`, close other apps using the camera, and on macOS/Windows grant camera permission to your terminal or IDE.
- **Low FPS**: use `yolov8n.pt`, lower `--imgsz` (e.g. `320`), or run on a GPU with `--device`.
- **No window appears on a headless server**: this script needs a display. Use `--save` with a video file source instead, or run it locally.

## Class IDs

The pretrained models detect the 80 [COCO classes](https://docs.ultralytics.com/datasets/detect/coco/#dataset-yaml) (`0` = person, `2` = car, `39` = bottle, `67` = cell phone, ...).

## Next steps

Fine-tune on your own objects:

```python
from ultralytics import YOLO
model = YOLO("yolov8n.pt")
model.train(data="your_dataset.yaml", epochs=50, imgsz=640)
```

Then run with `--model runs/detect/train/weights/best.pt`.

## Acknowledgements

Built on [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics) and [OpenCV](https://opencv.org/). Note that Ultralytics is licensed under AGPL-3.0; check its terms if you plan to distribute or commercialize anything built on it.

## License

This project's code is released under the MIT License (see [LICENSE](LICENSE)).
