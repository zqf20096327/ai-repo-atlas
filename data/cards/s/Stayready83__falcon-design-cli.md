# Stayready83/falcon-design-cli

⭐ 3 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Stayready83/falcon-design-cli) · 个人维护

**命令行/AI agent 控制Createity Falcon 激光雕刻软件的 CLI 工具**

为无 API、无插件系统的 Falcon Design Space 激光软件补上命令行接口：通过逆向解析 .fds 项目文件、键盘鼠标模拟、Windows OCR 屏幕读取和软件日志四条通道，读取与修改图层参数、开关文件、校验设置并在明确授权后执行雕刻任务。每条命令输出 JSON 供脚本与 AI agent 校验结果；机器动作类命令需显式传入 --allow-machine 才会执行。仅支持 Windows 10/11 且需 Falcon 在屏幕可见。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逆向 .fds 项目文件格式，精确读写图层速度/功率/脉冲/频率等参数
- Windows 内置 OCR 约 0.3 秒读回屏幕数值，以数据校验每次修改
- --allow-machine 硬性保护：自动对焦/边框/加工按钮与 run-job 未授权时拒绝
- 所有命令输出 JSON，可被 Claude Code、Codex、Cursor 等 agent 以自然语言驱动

## 适用场景

- 用命令或脚本批量调整激光图层参数并即时校验
- 让 AI agent 按自然语言完成整套激光雕刻工作流
- 生成速度×功率测试网格，快速标定新材料参数
- 事后用 log --uploads 审计哪些任务被发送到激光机

## 场景标签

`工作流自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Control Creality's Falcon Design Space laser software from the command line: by hand, from scripts, or from an AI 
> L5: Falcon Design Space has no API, no plugin system and no command line. This tool adds one. It can read and change eve
> L110: This is the main reason the tool exists. Every command prints JSON and checks its own result, so an AI coding agen

## 星数曲线

```mermaid
xychart-beta
    title "Stayready83/falcon-design-cli 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1aab0eeafee0` · [字段定义](../../DATASET.md)*
