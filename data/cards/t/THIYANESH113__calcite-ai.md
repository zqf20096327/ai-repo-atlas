# THIYANESH113/calcite-ai

⭐ 5 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/THIYANESH113/calcite-ai) · [官网](https://calcite-ai.site) · 个人维护

**给本地开发者的 11B 编码模型，经 Ollama 一行安装离线运行**

一个 11B 参数的编码模型（基于 Mistral-7B-Instruct-v0.2 深度上扩至 50 层并 QLoRA SFT），以六个 GGUF 量化版本分发，唯一运行时是本机 Ollama 端点（127.0.0.1:11434），无账号、无遥测、无云端推理。仓库本身是公共分发站点：12 个可读的安装脚本、机器可读的 manifest.json（固定字节计数与 SHA-256）、文档与法律文件。模型训练脚本另库维护，运行本仓库不需要。默认上下文 4,096 token，ChatML 提示格式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个 GGUF 量化标签（Q2_K 至 Q8_0），逐字节校验并公布 SHA-256
- 一行粘贴式安装脚本，可先打开阅读再执行
- 唯一聊天后端为本机 Ollama 端点，提示与文件不出机器
- 0 遥测、0 账号、站点无客户端网络请求

## 适用场景

- 离线环境下解释代码、查 bug、review diff、写小脚本
- 在不上传提示词的前提下获得本地编码问答
- 按机器内存选择合适量化等级安装

## 场景标签

`模型量化` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7: An 11-billion-parameter coding model that runs entirely inside Ollama.
> L227: A local, single-user coding and reasoning assistant: explaining code, finding

## 星数曲线

```mermaid
xychart-beta
    title "THIYANESH113/calcite-ai 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-10 3 → 2026-12-31 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `898021af917e` · [字段定义](../../DATASET.md)*
