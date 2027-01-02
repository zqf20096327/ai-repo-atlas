# intel/intel-ai-builder-superclaw

⭐ 14 · TypeScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/intel/intel-ai-builder-superclaw) · 组织维护

**企业本地优先的 Windows AI 代理桌面应用：本地模型+沙箱执行**

SuperClaw 是一个 Windows 本地 AI 代理桌面应用，由 Tauri/SolidJS 桌面界面、Python 宿主服务（ServiceHub 监督进程、LLM 路由、隐私/语音/沙箱管理器）以及运行 OpenWork/OpenCode 代理栈的 Windows 原生沙箱组成，不使用 WSL、Docker 或虚拟机。本地模型通过内置的 llama.cpp（Intel SYCL GPU 后端编译）推理服务器运行，也可连接 OpenAI 兼容端点或云提供商。本仓库仅提供 Windows x64 Debug 版源码构建路径，首次启动需 UAC 授权创建沙箱账户，模型不随构建分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Windows 原生沙箱运行 OpenWork/OpenCode 代理栈，无 WSL/Docker/虚拟机
- 内置 llama.cpp 本地推理服务器，按 Intel SYCL GPU 后端从源码编译
- ServiceHub 依据硬件与可用模型在 lite/standard/pro 产品配置间选择
- 支持 Slack/Telegram 桥接与 OpenAI 兼容端点/云模型接入

## 适用场景

- 在企业 Windows 机器上本地运行代理任务而数据不出本机
- 通过配置档在低配与高配硬件间选择可用功能
- 将代理接入 Slack/Telegram 渠道

## 场景标签

`AI 助手` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L3: SuperClaw is a Windows-local AI agent desktop app. It combines a Tauri/SolidJS
> L5: privacy, speech and sandbox managers), and a Windows-native sandbox that runs the
> L131: SuperClaw runs local models with `llama-server` from llama.cpp, built with Intel's

## 星数曲线

```mermaid
xychart-beta
    title "intel/intel-ai-builder-superclaw 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 15
    line [10, 11, 14, 14]
```

2026-12-03 10 → 2027-01-02 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `1ce64343525d` · [字段定义](../../DATASET.md)*
