# Manina-AI/manina

⭐ 269 · TypeScript · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/Manina-AI/manina) · [官网](https://manina.ai/cli) · 组织维护 · 中文 README

**用自研 phone-use 模型控制真实 iPhone 与 Android 的 CLI**

Manina 提供 CLI 与 API，通过自研的 Manina-4B-Lite 模型在真实手机上执行自然语言任务：iPhone 经 AirPlay 镜像到 Mac/Windows，Android 经 scrcpy 视频流与 UHID 触控接入；模型查看实时屏幕视频流而非截图进行定位与操作。任务按调用计费到 Manina 账户，注册赠送额度。可通过 `manina skill install`、MCP 服务器或 Tailscale 远程链接把手机控制能力交给编码与个人 agent；另提供开源权重的 4B grounding 模型（Hugging Face）与 Locate API。源码许可为 BUSL-1.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- iPhone 经 AirPlay 实时镜像、Android 经 H264 视频流接入，约 40ms 一帧
- 自研 phone-use 模型 Manina-4B-Lite 执行定位与操作，ScreenSpot-v2 mobile 96.81%（HD 版）
- 支持 Claude Code/Codex skill 安装、MCP 服务器与 Tailscale 远程 agent 接入
- Locate API：发送截图与文字目标，返回点击坐标

## 适用场景

- 让 AI agent 代我操作真实手机完成多步任务
- 在多台 iPhone/Android 上批量执行自动化流程
- 在编码 agent 里通过自然语言查询或操作手机状态

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Control one real phone or many with Manina's own phone-use model — sign in and use it yourself, or hand it to coding
> L42: Manina looks at a live video of the phone's screen, not at screenshots, and acts with a model trained for phones.
> L50: |**Model**|**Manina's own phone model**, trained to locate and act on phone screens|A general-purpose vision model|

## 星数曲线

```mermaid
xychart-beta
    title "Manina-AI/manina 星数(近 7 点)"
    x-axis ["2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 0 --> 88
    line [3, 37, 62, 66, 69, 79, 81]
```

2026-12-09 3 → 2026-12-17 81（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7ef000a9335f` · [字段定义](../../DATASET.md)*
