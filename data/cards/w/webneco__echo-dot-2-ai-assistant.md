# webneco/echo-dot-2-ai-assistant

⭐ 5 · PowerShell · MIT · 推送 2026-12-30 · [GitHub](https://github.com/webneco/echo-dot-2-ai-assistant) · 个人维护

**把旧 Echo Dot 2 改造成接 Gemini/Claude 的家庭语音助手**

面向 Windows 11 用户的分步指南与配套脚本：通过 firebreak 解锁并 root Echo Dot 2（RS03QR），刷入第三方固件，再在 Docker 中运行 Home Assistant 作为中心，将唤醒词后的语音经语音转文字交给 Gemini（免费档）或 Claude（付费）生成回答并转语音播回。`setup.ps1` 自动化章节 6-13，`doctor.ps1` 用于只读诊断。限制：解锁会清空设备且可能变砖，仅测试过 RS03QR，且作者注明尚未在真实 Home Assistant 上完整端到端验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- setup.ps1 交互式引导解锁到语音问答的完整流程，支持中断续跑
- Gemini 免费档起步，Claude 为可选并支持网页搜索
- doctor.ps1 只读诊断脚本，用平实语言指出问题与修法
- 彩环颜色状态提示与回退（going back）章节

## 适用场景

- 让抽屉里的旧 Echo Dot 2 重新可用
- 搭建不依赖 Alexa 云服务的家庭语音问答入口
- 用语音控制 Home Assistant 里的灯和定时器

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5: Turn an old **Echo Dot 2nd gen (RS03QR)** into an **Alexa replacement**: a **Home Assistant** voice assistant that a
> L94: |**Home Assistant**|A free program that controls smart homes. Here it is the centre: it connects the Echo with the 
> L99: |**Assistant** (or **pipeline**)|The chain in Home Assistant: voice to text, answer, text to voice.|

## 星数曲线

```mermaid
xychart-beta
    title "webneco/echo-dot-2-ai-assistant 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-31 4 → 2027-01-02 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `992b9c2e6672` · [字段定义](../../DATASET.md)*
