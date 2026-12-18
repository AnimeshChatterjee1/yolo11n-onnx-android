# YOLO11n on Android with ONNX Runtime

Run a pretrained YOLO11n object detector live on an Android phone camera, fully offline. You export the model to ONNX in Google Colab, check it against the original PyTorch model, and load the resulting bundle into a Kotlin camera app.

No camera frame leaves the phone. Inference runs on the phone's CPU through ONNX Runtime Mobile.

## How it works

1. **Export in Colab.** `05_yolo_android_colab.ipynb` downloads the official `yolo11n.pt` checkpoint, exports it to ONNX (320 × 320, FP32, no embedded NMS), compares detections with PyTorch, and produces `yolo11n_android_bundle.zip`.
2. **Build the app.** The GitHub Actions workflow builds `app-debug.apk` from `android-app/`.
3. **Load and detect.** Install the APK, tap **Load model bundle**, pick the zip, then tap **Start camera**. Each box is labelled with a class name and a confidence score, for example `person 0.95`.

The model is kept out of the APK on purpose. The app checks the bundle's SHA-256 fingerprint and tensor shapes before it enables the camera, so a wrong or corrupted bundle gives a visible error.

## Quick start

1. Open `05_yolo_android_colab.ipynb` in Google Colab on a CPU runtime and run every cell. Download `yolo11n_android_bundle.zip`.
2. In this repository, open **Actions → Build YOLO ONNX Android APK → Run workflow**. Download `app-debug.apk` from the finished run's artifacts.
3. Install the APK on an Android 8.0 (API 26) or newer phone and allow installation from your browser or file manager.
4. Open **YOLO ONNX Camera**, choose **Load model bundle**, select the zip, allow camera access, and start the camera.

To publish the APK permanently, push a tag such as `yolo-android-v1.0.0`. The workflow attaches the APK to a GitHub Release.

## Model contract

| Item | Value |
|---|---|
| Model | Ultralytics YOLO11n, pretrained on COCO (80 classes) |
| Input | RGB float32 in `[0, 1]`, NCHW `[1, 3, 320, 320]`, letterboxed with padding value 114 |
| Output | `[1, 84, 2100]`: four `xywh` box values plus 80 class scores per candidate |
| Post-processing | Class-aware NMS in the app, using the thresholds stored in the bundle |
| Defaults | Confidence 0.25, IoU 0.45, at most 20 detections per frame |

The thresholds live in `yolo11n_labels.json` inside the bundle. Raise `confidence_threshold` to hide weak detections, or lower it to see more.

## Repository layout

| Path | Contents |
|---|---|
| `android-app/` | Kotlin app using CameraX and ONNX Runtime, with unit tests for the post-processor. See its [README](android-app/README.md). |
| `.github/workflows/build-yolo-android.yml` | Runs the unit tests and builds the debug APK. |
| `05_yolo_android_colab.ipynb` | ONNX export, PyTorch comparison, and bundle download. |
| `01` to `04` notebooks | Background on model conversion, built around a Fashion-MNIST classifier. |

## Background notebooks

Notebooks 01 to 04 teach model conversion with a small PyTorch classifier. Run them in order on a Colab CPU runtime.

| Notebook | Topics |
|---|---|
| `01_why_model_conversion.ipynb` | Why trained models need conversion, and its limits |
| `02_pytorch_image_classifier.ipynb` | Train and evaluate a Fashion-MNIST classifier |
| `03_model_conversion_onnx.ipynb` | Export to ONNX, run inference, verify numerical agreement |
| `04_benchmarking_inference.ipynb` | Compare CPU latency and throughput across batch sizes |

To open one in Colab, choose **File → Open notebook → GitHub** and paste `https://github.com/AnimeshChatterjee1/yolo11n-onnx-android`.

## Troubleshooting

- **Load fails with "Unexpected file in model bundle" or "The ZIP must contain …":** select the original `yolo11n_android_bundle.zip`, not the `.onnx` file or a re-zipped folder.
- **"The ONNX model fingerprint does not match":** the zip was corrupted in transfer or its labels file came from a different export. Copy it to the phone again.
- **The picker can't open the file:** copy the zip to local phone storage first. Cloud-only files may not open.
- **Camera does not start:** grant camera permission in Android settings and close other camera apps.
- **Slow frame rate:** the app processes only the latest frame. Speed depends on the phone's CPU and temperature.

## Credits and licence

Based on the workshop material for **DeployAI Winter School 2026** at the School of AI & Data Engineering, IIT Ropar, facilitated by Rahul Pathak. The original repository is [tesla-is/Deploy-AI-SAIDE-IIT-Ropar](https://github.com/tesla-is/Deploy-AI-SAIDE-IIT-Ropar).

The source code is released under **GNU AGPL-3.0**; see [LICENSE](LICENSE). The pretrained Ultralytics YOLO11n weights have their own [upstream terms](https://www.ultralytics.com/license) and are not stored in this repository. The notebook downloads them at run time. ONNX Runtime Android is MIT-licensed and AndroidX CameraX is Apache-2.0.
