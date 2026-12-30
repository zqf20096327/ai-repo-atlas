# vraj00222/pocketllm

⭐ 16 · HTML · 推送 2026-12-23 · [GitHub](https://github.com/vraj00222/pocketllm) · [官网](https://pocketllm-site.vercel.app/) · 个人维护

**把本地 LLM 运行时装进 U 盘的便携推理工具包**

PocketLLM 将推理运行时、量化模型权重、配置与对话界面打包为自包含的 USB 工作区，模型存储与计算解耦：权重存放于外置存储，推理由宿主机 CPU/GPU/内存完成，无需在宿主机常规安装 Ollama。启动脚本自动完成系统检测、路径解析、端口发现、服务拉起与关闭回收；提供浏览器聊天界面与交互式 CLI，支持 GGUF 量化模型，仅支持 macOS 与 Linux。README 明确其并非取证隔离或安全擦除系统。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型权重驻留 USB、推理使用宿主机算力的存储-计算解耦架构
- 捆绑平台专属 Ollama 可执行文件，无需宿主侧 Ollama 安装
- shell 启动器自动完成环境检测、端口发现、进程生命周期管理与关闭前文件系统同步
- JavaScript skills 插件清单机制扩展聊天界面功能

## 适用场景

- 在多台机器间携带同一套本地 LLM 环境即插即用
- 不想把数 GB 模型文件常驻内盘的本地推理
- 离线环境下通过本地 Web UI 或 CLI 与模型对话

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L25: PocketLLM is a portable AI infrastructure toolkit that enables large language models to run directly from removable
> L27: The project decouples model storage from inference computation by packaging the runtime, model weights, configurati
> L52: |Inference backend|Ollama|

## 星数曲线

```mermaid
xychart-beta
    title "vraj00222/pocketllm 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-30"]
    y-axis "stars" 12 --> 17
    line [13, 14, 15, 16, 16]
```

2026-12-01 13 → 2026-12-30 16（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a1a85194a88f` · [字段定义](../../DATASET.md)*
