related issue: https://github.com/volcano-sh/kthena/issues/489

# Quick start (ModelBooster)

| priority | Model                                                 | backend (vLLM, vLLMDisaggregated, SGLang, MindIE, MindIEDisaggregated) | worker (Disaggregated, Aggregated) | GPU/NPU | test result (pass/fail) |
| :------- | :---------------------------------------------------- | :--------------------------------------------------------------------- | ---------------------------------- | ------- | ----------------------- |
| 1        | **deepseek-ai/DeepSeek-R1-Distill-Qwen-7B**           | vLLM                                                                   | Aggregated                         | NPU     |                         |
| 2        | **deepseek-ai/DeepSeek-R1-Distill-Qwen-7B**           | vLLMDisaggregated                                                      | Disaggregated                      | NPU     |                         |
| 3        | **Qwen/Qwen3-8B**                                     | vLLM                                                                   | Aggregated                         | NPU     |                         |
| 4        | **Qwen/Qwen3-8B**                                     | vLLMDisaggregated                                                      | Disaggregated                      | NPU     |                         |
|          | **Qwen/Qwen3-32B**                                    |                                                                        |                                    |         |                         |
|          | **deepseek-ai/DeepSeek-R1-Distill-Qwen-32B**          |                                                                        |                                    |         |                         |
|          | **deepseek-ai/DeepSeek-R1**                           |                                                                        |                                    |         |                         |
|          | **google/gemma-2-27b-it**                             |                                                                        |                                    |         |                         |
|          | **google/gemma-2-2b-it**                              |                                                                        |                                    |         |                         |
|          | **google/gemma-3-27b-it**                             |                                                                        |                                    |         |                         |
|          | **google/gemma-3-4b-it**                              |                                                                        |                                    |         |                         |
|          | **meta-llama/Llama-3.2-1B-Instruct**                  |                                                                        |                                    |         |                         |
|          | **meta-llama/Llama-3.3-70B-Instruct**                 |                                                                        |                                    |         |                         |
|          | **meta-llama/Llama-4-Maverick-17B-128E-Instruct-FP8** |                                                                        |                                    |         |                         |
|          | **meta-llama/Llama-4-Scout-17B-16E-Instruct**         |                                                                        |                                    |         |                         |
|          | **meta-llama/Meta-Llama-3-8B**                        |                                                                        |                                    |         |                         |
|          | **mistralai/Mistral-Small-24B-Instruct-2501**         |                                                                        |                                    |         |                         |
|          | **mistralai/Mixtral-8x22B-Instruct-v0.1**             |                                                                        |                                    |         |                         |
|          | **mistralai/Mixtral-8x7B-Instruct-v0.1**              |                                                                        |                                    |         |                         |
|          | **openai/gpt-oss-120b**                               |                                                                        |                                    |         |                         |
|          | **openai/gpt-oss-20b**                                |                                                                        |                                    |         |                         |

# Customized (ModelServing)

| priority | Model                                                 | Group | role (Disaggregated, Aggregated) | worker (entry, worker) | engine | GPU/NPU | test result (pass/fail) |
| :------- | :---------------------------------------------------- | ----- | -------------------------------- | ---------------------- | ------ | ------- | ----------------------- |
| 1        | **deepseek-ai/DeepSeek-R1-Distill-Qwen-7B**           | 2     | Aggregated                       | both                   | vLLM   | NPU     |                         |
| 2        | **deepseek-ai/DeepSeek-R1-Distill-Qwen-7B**           | 2     | Disaggregated                    | both                   | vLLM   | NPU     |                         |
| 3        | **Qwen/Qwen3-8B**                                     | 2     | Aggregated                       | both                   | vLLM   | NPU     |                         |
| 4        | **Qwen/Qwen3-8B**                                     | 2     | Disaggregated                    | both                   | vLLM   | NPU     |                         |
|          | **Qwen/Qwen3-32B**                                    |       |                                  |                        |        |         |                         |
|          | **deepseek-ai/DeepSeek-R1-Distill-Qwen-32B**          |       |                                  |                        |        |         |                         |
|          | **deepseek-ai/DeepSeek-R1-Distill-Qwen-7B**           |       |                                  |                        |        |         |                         |
|          | **deepseek-ai/DeepSeek-R1**                           |       |                                  |                        |        |         |                         |
|          | **google/gemma-2-27b-it**                             |       |                                  |                        |        |         |                         |
|          | **google/gemma-2-2b-it**                              |       |                                  |                        |        |         |                         |
|          | **google/gemma-3-27b-it**                             |       |                                  |                        |        |         |                         |
|          | **google/gemma-3-4b-it**                              |       |                                  |                        |        |         |                         |
|          | **meta-llama/Llama-3.2-1B-Instruct**                  |       |                                  |                        |        |         |                         |
|          | **meta-llama/Llama-3.3-70B-Instruct**                 |       |                                  |                        |        |         |                         |
|          | **meta-llama/Llama-4-Maverick-17B-128E-Instruct-FP8** |       |                                  |                        |        |         |                         |
|          | **meta-llama/Llama-4-Scout-17B-16E-Instruct**         |       |                                  |                        |        |         |                         |
|          | **meta-llama/Meta-Llama-3-8B**                        |       |                                  |                        |        |         |                         |
|          | **mistralai/Mistral-Small-24B-Instruct-2501**         |       |                                  |                        |        |         |                         |
|          | **mistralai/Mixtral-8x22B-Instruct-v0.1**             |       |                                  |                        |        |         |                         |
|          | **mistralai/Mixtral-8x7B-Instruct-v0.1**              |       |                                  |                        |        |         |                         |
|          | **openai/gpt-oss-120b**                               |       |                                  |                        |        |         |                         |
|          | **openai/gpt-oss-20b**                                |       |                                  |                        |        |         |                         |
