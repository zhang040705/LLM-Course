# 契约：LLM 接入层（`src/llm/`）

- **关联任务**：`T04`（MVP DeepSeek 接入）、`T13`（本地开源模型无缝切换）
- **实现文件**：`src/llm/client.py`

## 1. 接口定义

### `LLMClient.from_config(config: dict) -> LLMClient`
读取 `config["llm"]` 与环境变量构建客户端：
- `provider == "deepseek"`：读取 `DEEPSEEK_API_KEY` 与 `DEEPSEEK_BASE_URL`（默认 `https://api.deepseek.com`）。
- `provider == "local"`：读取 `LOCAL_LLM_API_KEY`（默认 `EMPTY`）与 `LOCAL_LLM_BASE_URL`（默认 `http://localhost:8000/v1`，本地 MLX 配置 `configs/config_local_qwen3.yaml` 中显式指定 `http://127.0.0.1:8001/v1` 以避开 FastAPI 8000 端口）。
- 可选字段 `enable_thinking`（`bool | None`）：显式设置时通过 `extra_body={"chat_template_kwargs": {"enable_thinking": ...}}` 透传给本地 OpenAI 兼容服务端（如 `mlx_lm.server` / vLLM）；未设置时不附带 `extra_body`。
- 可选字段 `strip_thinking`（默认 `True`）：在 `chat` 与 `stream_chat` 返回阶段自动剥离残余的 `<think>...</think>` 思考标签，防止破坏 `[REFUSE]` 前缀判定与引用提取。

### `LLMClient.chat(messages, temperature=None, max_tokens=None) -> LLMResponse`
- **输入**：标准 OpenAI `messages` 列表（`[{"role": "...", "content": "..."}]`）。
- **输出**：`LLMResponse(content, model, prompt_tokens, completion_tokens, total_tokens, latency_ms)`。

### `LLMClient.stream_chat(messages, temperature=None, max_tokens=None) -> Iterator[str]`
- 逐块产出文本增量，供后续 FastAPI SSE 与 Gradio 流式输出使用。

## 2. 错误与边界语义
- 缺少有效 `DEEPSEEK_API_KEY` 时在初始化阶段即抛出 `ValueError`，不延迟到请求期才静默失败。
- 对 `APIConnectionError`、`APITimeoutError`、`RateLimitError` 内置最多 3 次指数退避重试；耗尽后向上抛出原异常。
