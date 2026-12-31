# Merziller/heyang-pan-workbench

⭐ 15 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Merziller/heyang-pan-workbench) · [官网](https://github.com/Merziller/heyang-pan-workbench/releases/tag/v1.0.0) · 个人维护 · 中文 README

**多网盘聚合换链与洗白加工的 AI Agent 工作台**

纯原生 Node.js（零第三方依赖，Node>=22.13）的多网盘工作台：聚合搜索源、扫码登录加号池、8+1 号池 SWRR 自动换链、本地文件清洗上传与传后删源腾空间。AI 部分包括 38 工具的 Agent 驾驶舱（SSE 展示工具调用、用户锁模）与 `auto_monetize_pipeline` 流水线。提供三壳多宿主接入（DSH / Antigravity MCP Apps / Claude Code 等），Windows 绿色版内置 Node/FFmpeg/rclone，支持 Docker 部署到云服务器与 NAS。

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

- 7 盘扫码登录与 8+1 号池 SWRR 调度换链，12+ 网盘免登录测活
- 通道双分：云端零占盘转存换链 / 本地洗白上传并校验后删源腾空间
- 38 工具 AI Agent 驾驶舱与 DSH 28 工具 / MCP 35 工具多宿主接入
- Win64 免安装绿色版（内置 Node、FFmpeg、rclone、零黑窗启动器）

## 适用场景

- 把外部分享链接批量转存到自有多个网盘账号并换链
- 用旧笔记本/NAS 挂机，边下载边上传网盘并自动删本地源腾空间
- 在 DSH 或 Claude Code 等宿主里用自然语言操作网盘号池

## 场景标签

`Agent 框架` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: > **一套零第三方运行时依赖的纯原生 Node.js 多网盘资源聚合、洗白加工、8+1 号池自动换链与真 AI Agent 领航工作台。**
> L94: 6. **真 AI Agent 领航驾驶舱（38 工具 · 严格用户锁模）+ 50GB 双模与自有网盘跨盘转存 + 12 层递归检索**
> L76: 1. **全品类多网盘资源聚合进货 & 商用合规守门员（通道 1 · 零占盘）**

## 星数曲线

```mermaid
xychart-beta
    title "Merziller/heyang-pan-workbench 星数(近 7 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-25", "2026-12-31"]
    y-axis "stars" 4 --> 16
    line [5, 10, 11, 12, 13, 15, 15]
```

2026-12-06 5 → 2026-12-31 15（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `746e427bec97` · [字段定义](../../DATASET.md)*
