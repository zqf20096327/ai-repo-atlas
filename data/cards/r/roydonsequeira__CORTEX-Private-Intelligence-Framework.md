# roydonsequeira/CORTEX-Private-Intelligence-Framework

⭐ 10 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/roydonsequeira/CORTEX-Private-Intelligence-Framework) · 个人维护

**本地隐私优先的 AI agent：规划、沙箱工具与记忆全在本机运行**

面向 7B 本地模型设计的 agent 应用：FastAPI 服务对每个请求做规划、调用带 JSON schema 校验与超时的沙箱工具，长期记忆存于 SQLite 与 ChromaDB，步骤经 SSE 流式推送到自带的 Web UI。安全规则写死在代码层而非提示词：工具白名单、删除类计划转为拒绝、web_fetch 拦截内网地址且只打开用户亲打的 URL。默认仅本机/局域网模型， refusing 公网模型服务器。需 Python 3.12+ 与 Ollama 或等价模型服务器；CPU-only 可跑但慢，建议 6 GB VRAM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 规划/工具/记忆/答案权限由代码层守卫决定，模型只选工具与写答案
- web_fetch 阻断 loopback/内网/保留地址，且仅打开用户自己输入的 URL
- 四类记忆：事实性记忆只从用户自述且本人话语佐证的轮次学习
- 通过 pipx 安装，或 Docker Compose（含 NVIDIA Container Toolkit）起 API/UI/Ollama/Jaeger 栈

## 适用场景

- 在不联网的本机上用 7B 模型跑一个能读写文件、执行 Python 的助手
- 需要防提示注入与 SSRF 的本地 agent 环境
- 在无 GPU 机器上用 1B 模型演示规划/流式/记忆/追踪的完整链路

## 场景标签

`Agent 记忆` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3: Quietpost is a local AI agent designed around the limits of 7B models. A FastAPI server plans each request, calls sa
> L20: So the rules that matter don't live in the prompt. Which tools a turn may use, whether a file may be written, which

## 星数曲线

```mermaid
xychart-beta
    title "roydonsequeira/CORTEX-Private-Intelligence-Framework 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-10 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `fa282e590e9d` · [字段定义](../../DATASET.md)*
