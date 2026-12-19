# lipeng0820/MO-Clean

⭐ 22 · Swift · 推送 2026-12-14 · [GitHub](https://github.com/lipeng0820/MO-Clean) · [官网](https://ezmodel.cloud) · 个人维护 · 中文 README

**为 macOS Apple Silicon 用户提供系统故障 AI 定位诊断与本地磁盘可视化清理**

原生 Swift 6 / SwiftUI 应用，面向 macOS 15+ 与 Apple Silicon 芯片，功能覆盖系统故障只读取证采样、本地脱敏 AI 深度诊断、五道护栏的可逆安全修复、Sunburst/Treemap 双视图磁盘清理，以及免越狱 iPhone 体检与双轨空间减负。AI 部分采用可插拔设计：可经 Google Antigravity 官方 ACP 协议接入 Gemini，或使用 Gemini API、OpenAI、OpenRouter 及本地 Ollama；发送前经 PrivacyRedactor 强制脱敏。DMG 需 Apple 公证，另提供 Xcode 源码编译路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三段式闭环：只读取证采样 → 本地脱敏 AI 诊断 → 五道护栏可逆修复
- Sunburst + Treemap 双视图磁盘扫描，删除进回收站且支持一键原路径还原
- 内置 libimobiledevice 1.4.0 免越狱 iPhone 体检与双轨清理
- 支持 Gemini/OpenAI/OpenRouter/自定义端点/本地 Ollama 多模型接入，API Key 用 AES-256-GCM 本地保险箱存储

## 适用场景

- 定位 Mac 系统数据暴涨、SSD 写盘异常、日志风暴等故障根因
- 可视化排查并安全清理磁盘大文件，误删可还原
- 免越狱给 iPhone 做存储与电池健康体检并减负
- 离线环境下用本地 Ollama 完成系统诊断

## 场景标签

 · 领域:系统运维/桌面工具

## 证据(README 行号)

> L19: **MO-Clean（摩可灵）** 是一款专为 **macOS 15+（Apple Silicon M1 / M2 / M3 / M4）** 打造的开源原生 Swift 6 / SwiftUI 系统运维、清理与 iPhone 深度
> L39: - **多模型平台、官方 Antigravity ACP 与离线本地 AI 全兼容**：采用左右互斥双模式极简切换——本机已安装并登录 **Google Antigravity** 时，可通过 **官方 ACP 协议（`agy a

## 星数曲线

```mermaid
xychart-beta
    title "lipeng0820/MO-Clean 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19"]
    y-axis "stars" 14 --> 23
    line [15, 20, 22, 22]
```

2026-12-14 15 → 2026-12-19 22（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `c9e1d9888303` · [字段定义](../../DATASET.md)*
