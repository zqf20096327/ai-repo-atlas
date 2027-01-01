# xisnn/Rurea

⭐ 10 · Kotlin · MIT · 推送 2026-12-31 · [GitHub](https://github.com/xisnn/Rurea) · 个人维护 · 中文 README

**独立端侧 Android AI 助手与伴侣，免 Root 且不占用主屏**

一个可直接安装 APK 的 Android AI 代理应用，无需 PC 控制器即可运行。核心机制：通过无障碍服务读取 UI 并执行点击/输入，Android 11+ 支持后台虚拟显示屏使任务在屏下运行；内置免 Root Linux 沙箱执行脚本并预览 Office/PDF 产物；LLM、ASR、TTS 由用户自行配置 API。限制：Level 3 全自主需 Android 11+，不同 OEM 的后台保活与无障碍持久性差异大，兼容矩阵多数机型仍在征集社区测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 后台虚拟显示屏（Android 11+）使自动化任务不占用主屏
- 免 Root 本地 Linux 沙箱执行脚本并预览 PPT/Word/PDF
- 代码级硬拦截真实支付、银行应用、密码输入框，三级审批模式
- 离线 WebGL2 2.5D 立绘与语音通话，多伴侣人设与长期记忆

## 适用场景

- 在日用机上让 AI 代理代为操作应用而不影响正常使用
- 手机上本地运行脚本、生成并预览办公文档
- 聊天中描述需求即时生成可用的 mini app
- 通过 SKILL.md 工作流复用笔记、比价、视频摘要等任务

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **An on-device Android AI Agent & companion that runs without a PC and doesn't hijack your main screen.**
> L43: 2. Open **Settings → Models & search** and configure your preferred LLM API key (or OpenAI-compatible endpoint).
> L67: - **Offline WebGL2 2.5D Portrait**: Real-time breathing, blinking, and scene lighting (`Courtyard veranda`, `Soft l

## 星数曲线

```mermaid
xychart-beta
    title "xisnn/Rurea 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `72a3c9261b75` · [字段定义](../../DATASET.md)*
