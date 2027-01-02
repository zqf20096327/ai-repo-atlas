# kiorffen/nexodisk

⭐ 3 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/kiorffen/nexodisk) · 个人维护 · 中文 README

**macOS APFS 磁盘空间分析器，带可解释安全清理与可选 AI 分析**

基于 Tauri v2（Rust 后端 + React 19 前端）的 macOS 磁盘空间分析工具。Rust 扫描器读取 APFS 物理块占用（st_blocks*512），处理稀疏文件、iCloud dataless 占位与硬链接去重；对 25+ 常见目录以三级安全规则（Safe/Review/Protected）给出可解释说明，删除默认走 macOS 废纸篓并硬编码保护系统路径。可选 BYOK AI 深度扫描仅上传脱敏元数据，本地扫描完全离线可用。提供 Apple Silicon DMG 安装包（约 2.53 MiB），支持源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust APFS 物理扫描：st_blocks*512、iCloud dataless 保护、硬链接去重
- 25+ macOS 热点目录的三级可解释安全规则引擎
- 可选 BYOK AI 批量扫描/单项检查，仅发送脱敏元数据
- 默认删除走 macOS 废纸篓 + 硬编码系统保护清单

## 适用场景

- 清理 Xcode DerivedData、node_modules 等开发缓存前判断删除影响
- 分析 ~/Library/Application Support 中的不明大目录
- 批量检查长期未打开的应用并按需清理其缓存
- 扫描外置 APFS 磁盘的空间占用

## 场景标签

 · 领域:系统工具/磁盘管理

## 证据(README 行号)

> L5:  A featherweight, transparent macOS disk space analyzer &amp; AI-assisted safe cleaner.
> L24: **NexoDisk combines both worlds in a 2.53 MiB native macOS bundle**: a blazing-fast Rust APFS scanner paired with a
> L70: ### 4. Optional AI Deep Scan (Bring Your Own API Key)

## 星数曲线

```mermaid
xychart-beta
    title "kiorffen/nexodisk 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `852b90eec4d1` · [字段定义](../../DATASET.md)*
