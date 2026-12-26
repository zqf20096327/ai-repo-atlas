# DareDev256/fcp-mcp-server

⭐ 198 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/DareDev256/fcp-mcp-server) · [官网](https://pypi.org/project/fcp-mcp-server/) · 个人维护

**把 Claude 接入 Final Cut Pro 读取/编辑/生成时间线的 MCP server**

通过读写 FCPXML 连接 Claude 与 Final Cut Pro 的 MCP server，无需插件或补丁。提供 15 组工具、123 种操作：裁剪、拆分、静音移除、标记、粗剪、关键帧、变速、转写编辑、跨 NLE 导出，并支持推送到运行中的 Final Cut Pro。每次写入带 sha256 日志且可撤销，生成采用报价-确认机制并设单次调用上限，附 195 个对抗输入安全测试与沙盒写入。要求 Python 3.10+ 与 macOS 上的 Final Cut Pro 10.4–12.4（13.0 部分验证）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 组工具、123 种操作覆盖 FCPXML 读取/编辑/生成
- 每次写入带 sha256 日志、可撤销，生成走 quote-then-confirm 机制
- ui://fcp/timeline 内联时间线视图与 cut 预览帧检查
- find_footage 按拍摄日列出磁盘素材（只读，拒入私密目录）

## 适用场景

- 用自然语言让 Claude 剪辑 Final Cut Pro 工程
- 从转写稿批量生成章节标记或字幕
- 把 Frame.io 评论转成时间线标记
- 跨软件导出工程到 Resolve/FCP7 XML

## 场景标签

 · 领域:视频剪辑/开发者工具

## 证据(README 行号)

> L3: # AI tools for Final Cut Pro: fcp-mcp-server
> L16: claude mcp add fcpxml -e FCP_PROJECTS_DIR=~/Movies -- uvx fcp-mcp-server
> L70: transcript edits, cross-NLE export, and a push into a running Final Cut Pro.

## 星数曲线

```mermaid
xychart-beta
    title "DareDev256/fcp-mcp-server 星数(近 19 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 158 --> 201
    line [161, 163, 166, 169, 174, 173, 175, 182, 184, 186, 185, 186, 187, 189, 190, 192, 194, 195, 198]
```

2026-11-27 161 → 2026-12-26 198（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `4783218edf8d` · [字段定义](../../DATASET.md)*
