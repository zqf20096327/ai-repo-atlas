# web-casa/divemakeup

⭐ 1,295 · Go · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/web-casa/divemakeup) · [官网](https://dive.makeup) · 组织维护 · 中文 README

**跨平台桌面语音指导与 AI Computer Use 控制工具**

用 Go 编写的源码可见桌面应用，提供实时屏幕标注、语音交互与可控的 Computer Use 代理功能，运行于 macOS 14+、Windows 10/11 与 Linux（Wayland/X11）。BYOK 模式接入多家实时模型，另含 5 种本地引擎后端；默认只读权限（M1），写入操作需显式 opt-in，通过 MCP 2.0 与其他代理互操作。以二进制形式发布，宣称约 30 MB 内存占用、无 Electron/WebView。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时语音（Hybrid Tap-to-Talk/PTT、SenseVoice-Small int8 离线语音）
- M1 Read-Only 默认权限，写入需 opt-in，S01–S32 安全矩阵
- L1/L2/L3 角色路由：Decision、Visual Grounding、Planner 独立配置
- MCP 2.0 互操作（stdio + loopback HTTP/SSE）与 13 个官方签名视觉技能

## 适用场景

- 让 AI 代理在桌面上执行受控的点击/滚动等操作
- 语音驱动的屏幕操作教学指导（read-only 模式）
- 用本地模型零 API 费用进行桌面辅导

## 场景标签

`GUI 自动化` `语音 Agent` `推理引擎` · 领域:效率与自动化

## 证据(README 行号)

> L34: If you like the live screen-annotation and voice-guided desktop workflow pioneered by **OpenAI Skydive**, but need 
> L40: |**Models &amp; Pricing**|Locked to ChatGPT Pro / Business Premium|**4-Tier BYOK Model Studio + 5-Backend Local Eng
> L42: |**Default Permissions**|High-privilege desktop automation|**M1 Read-Only by Default** (zero OS write packages link

## 星数曲线

```mermaid
xychart-beta
    title "web-casa/divemakeup 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 58 --> 1407
    line [170, 674, 987, 1167, 1295]
```

2026-12-18 170 → 2026-12-22 1,295（+1,125）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `a10d5365c253` · [字段定义](../../DATASET.md)*
