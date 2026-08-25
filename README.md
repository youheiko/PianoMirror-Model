# PianoMirror Model Releases

This public repository distributes versioned piano-transcription model assets
used by PianoMirror. Application source code is not distributed here.

## Current release

- Model ID: `pianomirror-note-pedal-fp32`
- Version: `1.0.0`
- Format: ONNX, FP32, opset 17
- Input: fixed batch size 1, shape `[1, 160000]`
- File size: `154215669` bytes
- SHA-256: `669a6d66660b6e38382ea75aee3b799244712ed339c2672ae2ab19c019ceb655`

Download the model and its accompanying metadata from the immutable
[`model-v1.0.0` release](https://github.com/youheiko/PianoMirror-Model/releases/tag/model-v1.0.0).

## License and attribution

The model is offered under the
[Creative Commons Attribution 4.0 International license](https://creativecommons.org/licenses/by/4.0/).

It is based on the published checkpoint for *High-resolution Piano
Transcription with Pedals by Regressing Onsets and Offsets Times* by Qiuqiang
Kong et al. The source record is
[Zenodo record 4034264](https://zenodo.org/records/4034264), DOI
[`10.5281/zenodo.4034264`](https://doi.org/10.5281/zenodo.4034264).

PianoMirror converted the published PyTorch checkpoint to an FP32 ONNX model
using ONNX opset 17, fixed batch size 1, and input shape `[1, 160000]`.
See `ATTRIBUTION.txt` and `model-manifest.json` in the release for the complete
artifact identity and modification notice.

The model is offered without additional restrictions on the rights granted by
CC BY 4.0. No endorsement by the original creators or licensors is implied.

