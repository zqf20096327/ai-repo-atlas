# RightNow-AI/local-kimi

⭐ 47 · Python · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/RightNow-AI/local-kimi) · [官网](https://www.rightnowai.co) · 组织维护

**让各类编码 Agent 接入本地 Kimi 模型的协议桥与 INT4 服务引擎**

包含两部分：一是针对 Kimi-Linear-48B 的本地推理引擎，提供选择性 INT4 量化产物与融合解码 kernel，在 32 GiB 显存约束下以单卡服务该模型；二是 k3 代理，位于编码 Agent 与 OpenAI Chat Completions 后端之间，按请求检测调用方（Claude Code/Codex/Cline/Aider/opencode），翻译 Anthropic Messages、OpenAI Responses/Chat Completions 三种协议及工具调用，k3 本身不做推理。要求 32 GB 以上 VRAM（RTX 5090/L40S/A100/H100），通过 git clone 与 uv 安装运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- k3 按路由/请求头/user agent/请求体提示检测客户端并翻译协议，无需改动 Agent 配置
- INT4 量化产物较 BF16 缩小 3.41x，融合 GEMV kernel 后解码吞吐提升至 113.83 tok/s（L40S 实测）
- kernel 经注册表与等价性校验对比参考实现，默认启用快路径
- 所有测量数据附带运行脚本与失败实验记录

## 适用场景

- 在本地消费级/数据中心 GPU 上运行 Kimi-Linear-48B 供编码 Agent 调用
- 让只会 Anthropic Messages 协议的 Claude Code 对接 OpenAI 兼容后端
- 复现或审计模型量化与 kernel 优化的测量结果

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L36: Local model servers usually speak OpenAI Chat Completions. Claude Code speaks Anthropic Messages. Codex speaks Open
> L40: The protocol landscape has changed. Current releases of vLLM, llama.cpp, and Ollama now document all three protocol
> L47: |Serves model inference itself|Yes|Yes|Yes|No, proxy only|

## 星数曲线

```mermaid
xychart-beta
    title "RightNow-AI/local-kimi 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-22", "2026-11-28", "2026-12-07"]
    y-axis "stars" 40 --> 48
    line [41, 45, 46, 47, 47]
```

2026-11-07 41 → 2026-12-07 47（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `7084affc571d` · [字段定义](../../DATASET.md)*
