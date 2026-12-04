# VyomKulshrestha/Heliox-OS

⭐ 71 · Python · MIT · 推送 2026-11-27 · [GitHub](https://github.com/VyomKulshrestha/Heliox-OS) · [官网](https://www.helioxos.dev) · 个人维护

**本地优先桌面 AI 代理：语音/手势/注视控制电脑**

MIT 许可的本地优先桌面代理，运行于 Windows/macOS/Linux 之上（非操作系统内核）。将文字或语音请求转换为经过校验的计划，经五级权限门控后路由到 21 个专家执行器（声明 162 种动作类型），本地执行并通过独立后置条件检查验证结果。支持连续语音（Faster-Whisper）、30+ 手势映射与注视融合，91 条内置命令由代码直接处理无需模型；本地模型可与 Ollama 配合使用。Python 3.11+，Windows 为主要开发平台。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五级权限分层、不可逆标记与逐动作审批的执行安全门控
- 语音、手势、注视、屏幕上下文共享优先级控制输入路径
- 106 个改变状态的动作中 85 个有独立后置条件检查
- 91 条内置命令在代码中处理，零模型调用

## 适用场景

- 语音或免手操作方式控制桌面应用与浏览器
- 为无障碍场景提供替代输入路径
- 在有审批边界的前提下运行持久化自主工作流

## 场景标签

`GUI 自动化` `工作流自动化` `多模态` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L23: Heliox OS is an MIT-licensed, local-first desktop agent for Windows, macOS, and Linux. It translates typed or spoke
> L114: |Continuous voice|Faster-Whisper/OpenAI Whisper recognition, adaptive-noise VAD with pre-roll, wake-word and follo

## 星数曲线

```mermaid
xychart-beta
    title "VyomKulshrestha/Heliox-OS 星数(近 5 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-15", "2026-11-22", "2026-12-04"]
    y-axis "stars" 67 --> 72
    line [68, 69, 70, 71, 71]
```

2026-11-01 68 → 2026-12-04 71（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `ae682957d887` · [字段定义](../../DATASET.md)*
