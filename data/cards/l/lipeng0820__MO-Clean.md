# lipeng0820/MO-Clean

⭐ 22 · Swift · 推送 2026-12-14 · [GitHub](https://github.com/lipeng0820/MO-Clean) · [官网](https://ezmodel.cloud) · 个人维护 · 中文 README

**给 macOS Apple Silicon 用户提供系统故障 AI 诊断与磁盘清理工具**

原生 Swift 6 / SwiftUI 编写的 macOS 系统运维应用，功能覆盖三段式 AI 诊断闭环（只读取证采样、本地脱敏 AI 推理、可逆安全修复）、Space Lens 磁盘可视化清理（Sunburst + Treemap 双视图）以及免越狱 iPhone 体检与空间减负。AI 部分支持 Antigravity ACP、Gemini API、OpenAI、OpenRouter 及本地 Ollama，发送前强制 PII 脱敏。仅支持 macOS 15+ 与 arm64 架构，提供公证 DMG 与源码编译两种安装方式。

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

- 60 秒只读取证采样 + AI 跨指标根因关联诊断
- 五道防误删护栏 + 回收站/保险箱双重可逆回滚
- Space Lens 磁盘双视图清理，删除项可一键还原原路径
- 内置 libimobiledevice 的 iPhone 免越狱体检与双轨清理

## 适用场景

- 定位 macOS「系统数据」暴涨与 SSD 异常写盘的根因
- 可视化排查并安全清理磁盘大文件
- 免越狱给 iPhone 做存储与电池健康诊断
- 离线环境下用本地 Ollama 做系统诊断

## 场景标签

 · 领域:系统工具/macOS 运维

## 证据(README 行号)

> L19: **MO-Clean（摩可灵）** 是一款专为 **macOS 15+（Apple Silicon M1 / M2 / M3 / M4）** 打造的开源原生 Swift 6 / SwiftUI 系统运维、清理与 iPhone 深度
> L39: - **多模型平台、官方 Antigravity ACP 与离线本地 AI 全兼容**：采用左右互斥双模式极简切换——本机已安装并登录 **Google Antigravity** 时，可通过 **官方 ACP 协议（`agy a
> L46: ## 本地磁盘可视化清理（Space Lens）

## 星数曲线

```mermaid
xychart-beta
    title "lipeng0820/MO-Clean 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-25"]
    y-axis "stars" 14 --> 23
    line [15, 20, 22, 22]
```

2026-12-14 15 → 2026-12-25 22（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3f59d945c9bd` · [字段定义](../../DATASET.md)*
