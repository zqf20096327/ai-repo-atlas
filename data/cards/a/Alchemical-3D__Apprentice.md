# Alchemical-3D/Apprentice

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/Alchemical-3D/Apprentice) · [官网](https://pypi.org/project/apprentice-mcp/) · 个人维护

**为云端 AI 编码助手降压的本地 MCP sidecar：缩减负载与配额消耗**

以 MCP sidecar 形式接入 Antigravity、Claude Code、Cursor 等云端编码助手：先在本地用纯 Python 3.10+ 标准库的 CPU 模式（0-GPU Mode）压缩文件读取、diff、PR 审查与测试日志等负载，并对每条引用做 <1ms 磁盘逐字校验；可选接入 llama.cpp/LM Studio/Ollama 等 OpenAI 兼容本地服务器，把模糊搜索、bug 复查、30–80 行初稿下沉到本地 GPU。仅运行于 127.0.0.1，零外部网络调用，自动屏蔽 .env、私钥与 CAD 网格文件。支持 Windows/macOS/Linux 与 NVIDIA/Apple Silicon/AMD/Intel，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Python stdlib、零 pip 依赖、零遥测的 0-GPU 模式开箱即用
- 所有引用做 <1ms 磁盘逐字校验（disk-grounded）
- 可选接入 llama.cpp/LM Studio/Ollama 等 OpenAI 兼容本地服务器
- 按 GPU 显存分四档硬件档位（Tier S/M/L），电池/插电自动切换

## 适用场景

- 使用云端编码助手时减少重复文件读取的 token 消耗
- CPU-only 笔记本或电池供电场景下继续使用云端助手
- 本地 GPU 工作站上把模糊搜索与初稿任务下沉到本地模型

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L38: **Apprentice** sits right beside your cloud assistant on your own machine and handles that heavy lifting locally fi
> L42: 3. **Optional Local GPU Offloading**: Run **`llama.cpp`** (`llama-server`, recommended pinned default), **LM Studio
> L90: - **Portable Across Editors & OS**: Native targets for **Antigravity**, **Claude Code**, **Cursor**, and **generic 

## 星数曲线

```mermaid
xychart-beta
    title "Alchemical-3D/Apprentice 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-12"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-09 4 → 2026-12-12 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `d19a3c11db52` · [字段定义](../../DATASET.md)*
