# vanszas/disk-management

⭐ 9 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/vanszas/disk-management) · [官网](https://vanszas.github.io/disk-management/) · 个人维护

**Windows 磁盘分析与缓存清理工具，含 GPU/Ollama 监控**

用 Rust 编写的 Windows（含 Android 伴侣应用）磁盘空间分析器：基于 NTFS $MFT 多线程扫描、树状图/列表浏览、SHA-256 重复文件查找、NTFS 硬链接去重与 LZX 压缩、白名单式开发者/游戏/AI 缓存清理（默认进回收站），并提供 DXGI 实时 GPU/VRAM 监控、RAM 工作集修剪、本地 Ollama 常驻模型遥测与卸载操作。内置 `--mcp` stdio 模式供 AI 编码助手只读检查磁盘。下载单文件可执行运行，或以 Rust 工具链从源码构建。面向开发者、创作者与高级用户。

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

- $MFT 多线程 NTFS 扫描，带进度、速度与 ETA
- 白名单缓存清理（Steam/浏览器/uv/npm/Ollama 等），默认入回收站
- 实时 GPU/VRAM 与本地 Ollama 模型遥测，一键 Trim RAM/Unload Ollama
- 内置 MCP server 模式（--mcp）供 AI 助手只读检查磁盘

## 适用场景

- 分析 Windows 磁盘占用并安全清理开发缓存
- 监控 GPU/VRAM/内存并卸载 Ollama 常驻模型释放显存
- 查找并去重文件、压缩冷数据回收空间
- 通过 MCP 让 AI 编码助手查询磁盘使用情况

## 场景标签

 · 领域:系统工具/磁盘管理

## 证据(README 行号)

> L18: **DiskManagement** is an open-source, lightweight Windows utility written in **Rust** (`eframe`/`egui` + native Win
> L40: - **GPU, Dedicated VRAM & Ollama Telemetry**: Live DXGI adapter monitoring showing GPU utilization, temperature, De
> L46: - **MCP Server Mode (`--mcp`)**: Built-in Model Context Protocol (`stdio`) interface for AI coding assistants to in

## 星数曲线

```mermaid
xychart-beta
    title "vanszas/disk-management 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 3 --> 10
    line [4, 8, 9, 9]
```

2026-12-28 4 → 2027-01-02 9（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8e608d02056b` · [字段定义](../../DATASET.md)*
