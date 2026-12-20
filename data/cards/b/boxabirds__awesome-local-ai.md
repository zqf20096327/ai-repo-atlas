# boxabirds/awesome-local-ai

⭐ 65 · HTML · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/boxabirds/awesome-local-ai) · [官网](https://ailocal.substack.com) · 个人维护

**本地运行 LLM 的组合化一键安装器与基准测试集**

针对本地运行开源模型提供经过实测的「模型+硬件+技术栈」组合：install.sh 探测主机并按实测阈值筛选可用组合，start.sh 依据安装清单启动 OpenAI 兼容 API 服务器，并可拉起 OpenCode 或 pi 编码代理；安装同时配置 Playwright Chromium 供代理测试 Web 应用。仓库另含基准测试部分：由编码代理逐故事实现规格、用未见过的测试套件评分，并记录多机器驱动与能耗测量。未测量的组合在脚注中明确标注，安装器对不达标硬件拒绝安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型/硬件/栈组合均经实机测量，性能与内存数字标注实测或外推
- install.sh 探测主机并给出本机可选组合菜单（--list/--dry-run）
- 提供 OpenAI 兼容 API 服务器并预接 OpenCode/pi 编码代理
- 基准测试：编码代理实现规格、held-out 测试套件评分

## 适用场景

- 在 4090/Apple silicon 等硬件上按实测组合一键搭建本地模型服务
- 为编码代理配置本地 OpenAI 兼容后端
- 对比不同推理栈（llama.cpp/SGLang/MTPLX 等）的代码构建能力

## 场景标签

`推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: One-command installers for running capable models **locally**, as an
> L49: The repo has two halves. The installers above give you a working setup. The
> L50: benchmark measures how

## 星数曲线

```mermaid
xychart-beta
    title "boxabirds/awesome-local-ai 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-16", "2026-12-20"]
    y-axis "stars" 63 --> 66
    line [64, 65, 65]
```

2026-11-21 64 → 2026-12-20 65（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `74a3dcef4291` · [字段定义](../../DATASET.md)*
