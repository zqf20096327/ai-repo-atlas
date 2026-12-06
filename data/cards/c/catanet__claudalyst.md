# catanet/claudalyst

⭐ 4 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/catanet/claudalyst) · [官网](https://catanet.io/) · 个人维护

**让 Claude Code 从会话中学习纠错规则的插件**

Claudalyst 是一个 Claude Code 插件：用户输入的纠正语句被提取为规则，试错得出的操作流程被写成技能，在后续会话开头重新呈现或按需加载。工作流分四步：hook 捕获会话转录、后台工作器经用户自己的 claude 登录调用模型生成候选条目、代码校验引用与格式、规则写入会话上下文且技能落盘到 .claude/skills/。所有条目默认未确认，需通过终端应用逐条确认、修改或移除；按仓库归档，并支持多账号与每周上限 60 个后台任务的用量控制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纠正语必须引用用户亲手输入的文字，粘贴文本与模型回复不算证据
- 每周合并近重复规则、归档无人加载的未确认技能的维护机制
- 每个新条目默认未确认，可在终端应用中确认/纠正/移除
- 支持多个 Claude Code 配置目录，学习记录按操作系统用户共享一份存储

## 适用场景

- 让同一仓库里反复出现的纠正只教一次、后续会话自动生效
- 把多次试错才跑通的流程沉淀为可复用的技能文件
- 在多个 Claude Code 账号/工作目录间共享学习成果

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L23: Claudalyst is a Claude Code plugin that learns from your sessions. A correction you type, such as telling Claude ne
> L54: 2. **Learn.** A background worker scrubs secrets and home paths, skips parts with nothing to learn, and asks a smal
> L66: Claudalyst is built and tested on Linux and WSL. It needs Claude Code, logged in; Python 3.9 or newer on `PATH` (3.

## 星数曲线

```mermaid
xychart-beta
    title "catanet/claudalyst 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-06"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-05 4 → 2026-12-06 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `4dee8a929124` · [字段定义](../../DATASET.md)*
