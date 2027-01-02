# emrullah-enis-ctnky/DiskRadarwithAI

⭐ 4 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/emrullah-enis-ctnky/DiskRadarwithAI) · [官网](https://emrullah-enis-ctnky.github.io/DiskRadarwithAI/) · 个人维护

**跨平台磁盘空间分析与重复文件查找工具，AI 辅助清理建议**

基于 Tauri v2（Rust 后端 + React/TS 前端）的隐私优先磁盘分析器，多核并行扫描元数据到内存，经 4 阶段漏斗折叠目录，支持 SHA-256 硬链接感知的精确重复检测。可选接入 Gemini API 做语义风险判断，最终 0–100 删除优先级由本地确定性公式计算；路径打码上传、API 密钥 AES-256-GCM 加密存储、无密钥时可用本地离线评分回退。支持 Markdown 与离线 HTML 报告导出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多核 Rust 引擎内存扫描与 4 阶段目录折叠
- SHA-256 两阶段重复文件校验（hardlink 感知）
- 路径打码上传与加密 .env 密钥管理（AES-256-GCM）
- 本地确定性 0–100 删除优先级 + 离线回退评分器

## 适用场景

- 分析磁盘空间占用并按优先级找清理目标
- 查找磁盘上的精确重复文件
- 无 AI 密钥时用本地评分做离线清理分析

## 场景标签

 · 领域:系统工具/磁盘管理

## 证据(README 行号)

> L14: **A privacy-first, cross-platform disk space analyzer and duplicate finder that scans hundreds of thousands of file
> L18: Traditional disk analyzers only tell you which folders take up gigabytes of space, leaving you to guess what is saf
> L24: - **Single-Package, Cross-Platform:** Built with Tauri v2 (Rust + React/TypeScript) for Windows, Linux, and macOS (

## 星数曲线

```mermaid
xychart-beta
    title "emrullah-enis-ctnky/DiskRadarwithAI 星数(近 3 点)"
    x-axis ["2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-27 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `21d3b24fe950` · [字段定义](../../DATASET.md)*
