# tschnorpfeil/pippa

⭐ 15 · Swift · MIT · 推送 2027-01-01 · [GitHub](https://github.com/tschnorpfeil/pippa) · [官网](https://heypippa.app) · 个人维护

**Mac 上的开源离线 AI 智能体：本地执行文件、邮件、日历等任务**

面向 macOS 用户的免费开源桌面 AI 智能体，通过 ⌥Space 唤起后以自然语言驱动：整理下载文件夹、按内容查找发票、汇总待回邮件并起草回复、添加日历日程、合并 PDF、检查表格计算等。内置模型随内存自动选择（32GB+ 用 Qwen 4 35B，16-24GB 用 Ornith 1.5 9B），下载后离线运行、无需账号；也可连接 ChatGPT、Claude 或本地 Ollama/LM Studio 服务器。应用侧强制权限分级：发邮件、网页点击、改动文件的命令需用户批准，移动文件不覆盖且可撤销。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置模型离线运行，无需账号，应用本体小于 100MB
- 权限分级由应用强制执行：邮件/网页操作/文件改动命令需批准，支持 Undo
- 可复用已下载的 oMLX/LM Studio/Hugging Face 模型，或连接本机 Ollama/LM Studio 服务器
- 锁定 PDF 可打开且不向 AI 显示密码

## 适用场景

- 整理杂乱的下载文件夹并按内容归档文件
- 汇总待回复邮件、起草回复并添加日历日程
- 从照片或信件中提取金额、到期日等关键信息
- 在无网或隐私敏感环境下本地使用 AI 助手

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3:  A free, open-source AI agent that gets things done on your Mac.
> L11: Pippa needs an M1 Mac or later with macOS 26.2 or newer. With at least 16 GB of memory, her AI works offline withou
> L29: |Tidy up my Downloads.|Files sorted into folders. Moving a file never overwrites another one.|

## 星数曲线

```mermaid
xychart-beta
    title "tschnorpfeil/pippa 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-31 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `c15d2d84994e` · [字段定义](../../DATASET.md)*
