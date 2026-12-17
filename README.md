# ASUS UGen300 Claw Models

Model files downloaded on first use by ASUS UGen300 Claw. The application fetches them from this repository's Releases and checks each file's SHA-256 before use.

ASUS UGen300 Claw 第一次使用時會從這裡的 Releases 下載模型檔，下載後先核對 SHA-256 才會使用。

## Content safety model / 內容安全模型

| File | Source model | License |
|---|---|---|
| `guard.zip` | [Qwen/Qwen3Guard-Gen-0.6B](https://huggingface.co/Qwen/Qwen3Guard-Gen-0.6B) | Apache-2.0 |

`guard.zip` contains an ONNX export of Qwen3Guard-Gen-0.6B with 4-bit GPTQ weight quantization (block size 32; embedding and output layer 8-bit), the original tokenizer, and the original Apache-2.0 license. `manifest.json` inside the archive lists the SHA-256 of every file.

`guard.zip` 內容為 Qwen3Guard-Gen-0.6B 轉成 ONNX 並做 4 位元 GPTQ 量化的版本，附原始 tokenizer 與 Apache-2.0 授權。壓縮檔內的 `manifest.json` 列出每個檔案的 SHA-256。

Modifications from the original model: format conversion to ONNX and weight quantization only. Model behavior was not retrained.

## License

The files in this repository are distributed under the Apache License 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
