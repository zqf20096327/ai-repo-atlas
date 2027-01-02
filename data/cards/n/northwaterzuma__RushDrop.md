# northwaterzuma/RushDrop

⭐ 5 · Rust · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/northwaterzuma/RushDrop) · 个人维护 · 中文 README

**Rust 原生跨平台下载管理器，支持浏览器视频嗅探与 AI Agent 接入**

以 Rust + egui 编写的桌面下载管理器，提供 GUI、CLI 与 MCP 三种形态，覆盖 Windows/Linux/macOS。核心能力包括多分段 HTTP/FTP 下载（Range 校验、动态分段、断点）、MV3 浏览器扩展浮动条与画质选择、HLS/DASH 视频通过 ffmpeg 无损封装、远程 ZIP/ZIP64 的 HTTP Range 单文件预览提取、手机扫码经局域网投递链接，以及 fnOS NAS 的 Docker 版。所有桌面操作通过 rushdrop-cli 1:1 暴露，配套 agent.md 与 stdio MCP，工具交换日志以脱敏 JSONL 写入供 AI 代理诊断。浏览器扩展需开发者模式手动加载一次；Windows 二进制在 SignPath 签名审核期间未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个桌面操作均经 rushdrop-cli 暴露并配套 agent.md 与 stdio MCP
- 远程 ZIP/ZIP64 经 HTTP Range 预览与提取单个文件
- MV3 浮动条画质选择 + HLS/DASH + ffmpeg -c copy 无损封装
- 便携包内置 FFmpeg、Deno 与 yt-dlp

## 适用场景

- 接管浏览器视频下载并按画质封装
- 让 AI 代理通过 CLI/MCP 操作下载任务并读取脱敏日志排查失败
- 手机扫码把链接推到桌面或 NAS 24/7 下载

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Fast, native cross-platform download manager written in Rust + egui (No Electron, ~113 MB RAM)
> L52: |**AI-Agent Ready**|1:1 `rushdrop-cli` + `agent.md` + stdio `rushdrop-mcp` + redacted `logs/site-dialogue/` JSONL|N
> L69: ## AI Agent Integration (CLI & MCP)

## 星数曲线

```mermaid
xychart-beta
    title "northwaterzuma/RushDrop 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-25", "2026-12-26", "2026-12-28", "2027-01-02"]
    y-axis "stars" 2 --> 11
    line [10, 3, 4, 5, 5]
```

2026-12-21 10 → 2027-01-02 5（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d4dfae0bbcd6` · [字段定义](../../DATASET.md)*
