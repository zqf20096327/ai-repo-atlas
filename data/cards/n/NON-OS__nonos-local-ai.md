# NON-OS/nonos-local-ai

⭐ 3 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/NON-OS/nonos-local-ai) · [官网](https://nonos.software) · 组织维护

**让 Mac 本地跑超大 MoE 模型的 llama.cpp 引擎补丁与私有 AI 工作台**

NØNOS LOCAL 是 macOS 上的本地 AI 套件：核心是对 llama.cpp 的引擎补丁，用并行直读与 GPU 专家缓存从 SSD 读取专家权重，使超出内存的 GGUF MoE 模型可在 24 GB 内存 Mac 上推理；配套聊天界面、双模型 council 模式、受限文件夹内的编码 agent、Tor 出口、OpenAI 兼容本地 API（127.0.0.1:7777/v1）与仪表盘。安全规则在 Lean 4 中形式化证明并用 6,301 个生成用例校验。面向拥有 Apple Silicon Mac、希望模型不出本机的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- llama.cpp 补丁以并行直读加载 SSD 上的专家权重，支持任意 GGUF MoE 模型
- 在 24 GB 内存 Mac 上运行 68 GB 的 180B 模型（README 给出实测速度数据）
- 受限文件夹内运行的编码 agent：内核级路径锁定、污点跟踪、外泄防护
- 安全规则（路径锁/审批/网络规则）以 Lean 4 证明并 CI 校验

## 适用场景

- 在 Mac 上本地运行超出内存的大参数 MoE 模型
- 在完全离网的环境中使用聊天与编码 agent
- 让本地模型以 OpenAI 兼容 API 供编辑器与脚本调用

## 场景标签

`编码 Agent` `推理引擎` `聊天机器人` · 领域:编码与开发

## 证据(README 行号)

> L19: - **The NØNOS engine**, a patch to llama.cpp that reads a model's experts from the SSD 19 times faster than stock. 
> L20: - **Your models in any app.** Editors, scripts and chat apps can use them at `http://127.0.0.1:7777/v1`, the chat f
> L25: - **An agent** that reads, edits, runs the tests and fixes what breaks, inside one folder you pick. The macOS kerne

## 星数曲线

```mermaid
xychart-beta
    title "NON-OS/nonos-local-ai 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-18"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-18 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `f0a543034bd5` · [字段定义](../../DATASET.md)*
