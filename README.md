# WisdomTools models

Download copies of the open models used by the WisdomTools Android app, kept so the
app still works if the original upload is ever removed. Files are published unchanged.

## Qwen2.5-Math 1.5B Instruct (Q4_K_M GGUF)

- Release: `qwen2.5-math-1.5b-q4km`
- File: `qwen2.5-math-1.5b-instruct-q4_k_m.gguf` (986,048,832 bytes)
- SHA-256: `9614a50f03c897028920ca0dc4365da570bf587f9ee7768261216fe370b37e8e`
- Model: [Qwen/Qwen2.5-Math-1.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-Math-1.5B-Instruct), Copyright 2024 Alibaba Cloud
- 4-bit GGUF conversion: [bartowski/Qwen2.5-Math-1.5B-Instruct-GGUF](https://huggingface.co/bartowski/Qwen2.5-Math-1.5B-Instruct-GGUF) (`Qwen2.5-Math-1.5B-Instruct-Q4_K_M.gguf`, renamed only)
- Licence: Apache License 2.0, see [LICENSE](LICENSE) and [NOTICE](NOTICE)

## Gemma 4 E2B instruct (QAT, UD-Q4_K_XL GGUF), with its picture part

- Release: `gemma-4-e2b-it-qat-ud-q4kxl`
- The model, cut in two because a file in a GitHub release must be under 2 GiB:
  `gemma-4-e2b-it-qat-ud-q4_k_xl.gguf.part1` (1,310,720,000 bytes) and `.part2` (1,309,650,976 bytes).
  Put one after the other, they are the original file: 2,620,370,976 bytes,
  SHA-256 `e531007218dfab990486a5de7676a6932d6ea8dea233d1f698d7c21cf8a16889`
- The part that reads pictures: `mmproj-gemma-4-e2b-it-q8_0.gguf` (557,368,096 bytes),
  SHA-256 `042cc2561806cd3b5cb5efb25cab76911e3100c43cc09d854904f921924b1429`
- Model: [google/gemma-4-E2B-it](https://huggingface.co/google/gemma-4-E2B-it), made by Google DeepMind, Copyright Google LLC
- 4-bit GGUF conversion: [unsloth/gemma-4-E2B-it-qat-GGUF](https://huggingface.co/unsloth/gemma-4-E2B-it-qat-GGUF)
  (`gemma-4-E2B-it-qat-UD-Q4_K_XL.gguf`, renamed and cut in two only)
- Picture part: [ggml-org/gemma-4-E2B-it-GGUF](https://huggingface.co/ggml-org/gemma-4-E2B-it-GGUF)
  (`mmproj-gemma-4-E2B-it-Q8_0.gguf`, renamed only)
- Licence: Apache License 2.0, see [LICENSE](LICENSE) and [NOTICE](NOTICE)
- Copied here by [a workflow](.github/workflows/copy-gemma.yml) that checks both files against these SHA-256 values
