# Model settings of the final data collection

One model definition, `qwen3.5-4b-final`, created from `qwen3.5:4b` by `qwen3.5-4b-final.Modelfile` in this folder. Digest of the definition: see `../collection.json`. The system prompt is not part of the definition: the runner sends it with every request.

## Used compared with the model card

Source of the recommendations: the Qwen3.5-4B model card, section Best Practices (https://huggingface.co/Qwen/Qwen3.5-4B), read 2026-11-05.

| Setting | Used | Card recommendation | Same |
| --- | --- | --- | --- |
| Thinking | on (default of the model) | on by default | yes |
| Temperature | 1.0 | 1.0 (thinking mode, general tasks) | yes |
| Top-p | 0.95 | 0.95 | yes |
| Top-k | 20 | 20 | yes |
| Min-p | 0 | 0.0 | yes |
| Presence penalty | 1.5 | 1.5 | yes |
| Repetition penalty | 1 | 1.0 | yes |
| Maximum output length | 32,768 tokens | 32,768 tokens for most queries | yes |
| Context length | 65,536 tokens | at least 128K | **no** |

The only deviation is the context length. The card advises at least 128K tokens to preserve thinking capabilities. Measured on the test laptop (NVIDIA GeForce RTX 5070 Laptop GPU, 8 GB, Ollama 0.40.14, `context-window-test.json`): a context of 131,072 tokens needs 8.9 GB, of which only 5.7 GB fit in the GPU memory, so the model would run partly on the CPU; 65,536 tokens need 5.2 GB and run fully on the GPU. 65,536 tokens leave room for the recommended output length of 32,768 tokens plus the prompt and history (the largest prompt of the earlier collections was 5,447 tokens).

## Other settings

| Setting | Value | Reason |
| --- | --- | --- |
| Request timeout | 900 seconds | At about 75 tokens per second, 32,768 tokens take about 440 seconds; the 300 seconds of the earlier collections would cut such responses off. |
| Model state | unloaded before every execution and every baseline request | Every execution starts with an empty KV cache; the number of cached prompt tokens of the first request is logged and must be 0. |
| Seeds | one per execution, derived from the master seed 20261106, the prompt variant, the test case and the repetition | Executions share no sampling randomness; repetitions 51 to 100 get the seeds a run of 100 would have had. |
| Judge LLM, thinking on | same settings as above | The same model and settings as the system under test. |
| Ollama | version 0.40.14, locked (`ollama.json`) | All final data comes from one version. |
