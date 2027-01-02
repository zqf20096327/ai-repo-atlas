# aktor-lab/Qwen4-Basalt-NVFP4

⭐ 83 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/aktor-lab/Qwen4-Basalt-NVFP4) · [官网](https://aktorlab.com) · 组织维护

**在 NVIDIA Blackwell 上本地运行 Qwen4-35B-A3B NVFP4 的推理配方与配置**

提供在 NVIDIA Blackwell（sm_120/sm_121）GPU 上以 Basalt 运行时本地部署 Qwen4-35B-A3B NVFP4 的验证配方：以单个 46.2 GB .basalt 打包文件分发（NVFP4 专家 + Q6_K 稠密部分 + 内置 drafter），按 5 类硬件档位（16 GB 消费卡到 DGX Spark）给出固定引擎构建 pin 与逐工作负载速度表，附带 aktor-verify 校验工具输出 receipt。通过 git clone 加 install.sh 三条命令安装，服务以 OpenAI 兼容 HTTP API（127.0.0.1:8080/v1）提供。限制：不支持 Pre-Blackwell GPU，需 CUDA 13.0+、48 GB 磁盘。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件 .basalt 分发（46.2 GB Pack B-Q6K），无需转换或额外下载 drafter
- 5 个硬件档位的固定引擎 pin 与逐工作负载（prose/code/conv）速度数据及 receipt
- aktor-verify 校验工具：位级 token 精确性对比与退出码合约
- 面向编码 agent 的 AGENTS.md 检查清单与 ENGINE_PIN.json 机器可读 pin

## 适用场景

- 在 RTX 5090/PRO 6000 等本地 GPU 上跑 Qwen4 NVFP4 推理服务
- 让 Claude Code/Cursor 等 agent 按清单自动完成安装与校验
- 对比自己机器与官方逐档位速度数据并生成测速卡片

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L16: Run **Qwen4-35B-A3B NVFP4** locally on **NVIDIA Blackwell (`sm_120` / `sm_121`)** — from 16 GB (`RTX 5060 Ti`, `507
> L18: Ships as a **single `.basalt` file** (**Pack B-Q6K**, `46.2 GB`, NVFP4 experts + `Q6_K` dense spine + bundled `dfla
> L33: `install.sh` detects your GPU, checks free disk (`>= 48 GB`), reuses any local `.basalt` pack, and prints the `tool

## 星数曲线

```mermaid
xychart-beta
    title "aktor-lab/Qwen4-Basalt-NVFP4 星数(近 15 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 30 --> 85
    line [34, 45, 48, 55, 60, 66, 71, 74, 76, 77, 78, 79, 80, 81, 81]
```

2026-12-06 34 → 2027-01-02 81（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b78c01fcbf57` · [字段定义](../../DATASET.md)*
