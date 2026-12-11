# Ollama 基础速查

Ollama 用来下载和运行大语言模型。可以在终端直接对话，也可以让程序通过 HTTP API 调用。
本文以 macOS 和本地模型 `qwen2.5:1.5b-instruct` 为例；换模型时，把示例里的名称一起替换。

[TOC]

## 安装与验证

**Ollama 分为命令行客户端和后台服务；能执行 `ollama` 不代表服务已经启动。**

| 安装方式 | 如何启动服务 |
| --- | --- |
| 下载 [macOS 应用](https://ollama.com/download) | 把 Ollama 拖到「应用程序」，然后打开它 |
| `brew install ollama` | 在一个终端执行 `ollama serve`，另开终端运行后续命令 |

选一种方式即可。启动后检查版本和服务：

```bash
ollama --version
curl -fsS http://127.0.0.1:11434/api/tags
```

> `/api/tags` 返回的是已下载的模型列表；`{"models":[]}` 表示服务正常，但还没有模型。
> 如果应用已经启动了服务，就不用再执行 `ollama serve`。

## 模型管理

**下载好的模型保存在磁盘上；只有运行中的模型才会占用推理所需的内存。**

| 命令 | 作用 |
| --- | --- |
| `ollama pull 模型名` | 下载模型，或更新本地已有的同名模型 |
| `ollama list` | 列出已下载的模型 |
| `ollama show 模型名` | 查看模型信息，例如参数量和量化级别 |
| `ollama ps` | 查看当前加载到内存的模型 |
| `ollama stop 模型名` | 卸载正在运行的模型，不删除模型文件 |
| `ollama rm 模型名` | ⚠ 删除本地模型，不是停止运行 |

```bash
ollama pull qwen2.5:1.5b-instruct
ollama list
```

> `模型名:标签` 用来选定具体版本。选模型时先看[模型库]中的下载大小，
> 再用 `ollama ps` 看实际加载情况；下载大小不等于运行时的内存占用。

[模型库]: https://ollama.com/library

## 运行与对话

**`ollama run` 不带提示词时进入交互模式；带提示词时只问一次。**

```bash
ollama run qwen2.5:1.5b-instruct
ollama run qwen2.5:1.5b-instruct '用一句话解释什么是 HTTP。'
```

| 交互命令 | 作用 |
| --- | --- |
| `/help` | 查看交互命令 |
| `/clear` | 清空当前对话上下文 |
| `/bye` | 退出交互模式 |

> 模型尚未下载时，`ollama run` 会先尝试下载。退出交互后模型可能仍留在内存中；
> 想立即释放它，用 `ollama stop qwen2.5:1.5b-instruct`。

## 服务与配置

**服务默认监听 `127.0.0.1:11434`；环境变量要设置在启动服务的进程上。**

| 环境变量 | 作用 |
| --- | --- |
| `OLLAMA_HOST` | 设置服务监听的地址和端口 |
| `OLLAMA_MODELS` | 指定模型目录；macOS 默认是 `~/.ollama/models` |
| `OLLAMA_KEEP_ALIVE` | 设置请求结束后模型继续留在内存中的时长，例如 `5m` |

临时把命令行服务改到 `11435`，同时保留只允许本机访问的限制：

```bash
OLLAMA_HOST=127.0.0.1:11435 ollama serve
```

另开终端，用相同的地址访问服务：

```bash
OLLAMA_HOST=127.0.0.1:11435 ollama list
curl -fsS http://127.0.0.1:11435/api/tags
```

> macOS 应用版通过 `launchctl setenv` 设置环境变量，再退出并重新打开应用。
> 修改 `OLLAMA_MODELS` 不会自动搬迁旧文件。Ollama 本地 API 不要求认证，
> 不要直接暴露到公网。

## API 调用

**对话用 `POST /api/chat`，把消息列表放进 `messages`。**

| 接口 | 用途 |
| --- | --- |
| `GET /api/tags` | 查看已下载的模型 |
| `GET /api/ps` | 查看已加载的模型 |
| `POST /api/chat` | 按 `messages` 里的对话消息生成回复 |
| `POST /api/generate` | 按 `prompt` 里的提示词生成文本 |

先启动服务并下载示例模型。下面两种写法发的是同一个问题，任选其一。

### curl

```bash
curl --fail-with-body -sS http://127.0.0.1:11434/api/chat \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "qwen2.5:1.5b-instruct",
    "messages": [{"role": "user", "content": "用一句话解释什么是 HTTP。"}],
    "stream": false
  }'
```

### Python

在当前 Python 环境执行 `python -m pip install ollama`。这个包只负责调用服务，
不会安装或启动 Ollama 服务。

```python
from ollama import chat


response = chat(
  model="qwen2.5:1.5b-instruct",
  messages=[{"role": "user", "content": "用一句话解释什么是 HTTP。"}],
  stream=False,
)
print(response.message.content)
```

> 原生 HTTP 接口默认流式返回；设置 `"stream": false` 才能一次读取完整 JSON，
> 回复正文在 `message.content`。多轮对话时，下次请求要带上之前的消息。
> 请求头和请求体的区别见 [web.md](web.md#网络请求格式)。

## 自定义模型（Modelfile）

**Modelfile 可以给基础模型预设系统提示词和参数，不需要重新训练模型。**

先下载基础模型，把以下内容保存为 `Modelfile`：

```text
FROM qwen2.5:1.5b-instruct
SYSTEM 你是一位中文学习助手，回答时先给结论，再用一句话解释。
```

在 `Modelfile` 所在目录执行：

```bash
ollama create study-assistant -f ./Modelfile
ollama show --modelfile study-assistant
ollama run study-assistant '什么是环境变量？'
```

> `FROM` 指定基础模型，`SYSTEM` 设置默认系统提示词。修改文件后，
> 要重新执行 `ollama create` 才会生效。

## 常见问题

**先确认服务连得上，再检查模型是否存在、内存是否够用。**

| 现象 | 先检查什么 |
| --- | --- |
| `connection refused` | 服务是否启动，命令里的端口和服务是否一致 |
| `address already in use` | 用 `lsof -nP -iTCP:11434 -sTCP:LISTEN` 查看端口由谁占用 |
| `model not found` | 用 `ollama list` 核对完整模型名和标签，必要时先 `pull` |
| 运行慢或提示内存不足 | 用 `ollama ps` 查看加载情况，停掉不用的模型，或换更小的模型 |
| 换模型目录后列表空了 | 核对 `OLLAMA_MODELS` 是否设在服务端，以及新目录是否有模型 |

> 更多参数和接口见 [Ollama 官方文档](https://docs.ollama.com/)。
