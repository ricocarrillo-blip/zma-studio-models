# ZMA Studio models

The AI model files that ZMA Studio downloads the first time a feature is used. Only the models are here; the app's code is elsewhere.

Each model runs on the user's own computer. Pictures, videos and sound never leave it.

| App feature | Model | License | Original source | Files here |
|---|---|---|---|---|
| Remove background, Select subject | BiRefNet lite (ONNX, 32-bit) | MIT, [licenses/BiRefNet-LICENSE.txt](licenses/BiRefNet-LICENSE.txt) | [ZhengPeng7/BiRefNet](https://github.com/ZhengPeng7/BiRefNet), ONNX conversion [onnx-community/BiRefNet_lite-ONNX](https://huggingface.co/onnx-community/BiRefNet_lite-ONNX) | Release `subject-v1` |
| Auto captions | Whisper base with word timestamps (ONNX) | MIT, [licenses/Whisper-LICENSE.txt](licenses/Whisper-LICENSE.txt) | [openai/whisper](https://github.com/openai/whisper), ONNX conversion [onnx-community/whisper-base_timestamped](https://huggingface.co/onnx-community/whisper-base_timestamped) | Release `captions-v1` |
| Upscale pictures | Real-ESRGAN general x4v3 (ONNX, converted from the official weights) | BSD-3-Clause, [licenses/Real-ESRGAN-LICENSE.txt](licenses/Real-ESRGAN-LICENSE.txt) | [xinntao/Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) release v0.2.5.0 | Release `upscale-v1` |
| Object Selection, Quick Selection's AI edges | MobileSAM (ONNX: image encoder + Segment Anything mask decoder, unchanged) | Apache-2.0 (weights, decoder), MIT (ONNX export), [licenses/MobileSAM-LICENSE.txt](licenses/MobileSAM-LICENSE.txt) | [ChaoningZhang/MobileSAM](https://github.com/ChaoningZhang/MobileSAM), [facebookresearch/segment-anything](https://github.com/facebookresearch/segment-anything), ONNX export [Acly/MobileSAM](https://huggingface.co/Acly/MobileSAM) | Release `select-v1` |
| Select People (hair, face, skin, clothes) | MediaPipe Selfie Multiclass Segmentation 256, converted from TFLite to ONNX, unchanged | Apache-2.0 (Google's model card; trained by Google on its own pictures), conversion Apache-2.0, [licenses/MediaPipe-Multiclass-LICENSE.txt](licenses/MediaPipe-Multiclass-LICENSE.txt) | [google-ai-edge/mediapipe](https://github.com/google-ai-edge/mediapipe), ONNX [FreeHugsForRobots/ps-skin-seg](https://huggingface.co/FreeHugsForRobots/ps-skin-seg) | Release `people-v1` |

Each release has a `SHA256SUMS.txt`. A file name with `--` in it stands for a folder (`onnx--model.onnx` is `onnx/model.onnx`).

The `catalog` release holds `models.json`: every model, its address, size and SHA-256. The app reads it when it starts and checks every file against its SHA-256 before using it, so a model can be updated without a new app version.
