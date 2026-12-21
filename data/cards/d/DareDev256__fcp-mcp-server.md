# DareDev256/fcp-mcp-server

⭐ 190 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/DareDev256/fcp-mcp-server) · [官网](https://pypi.org/project/fcp-mcp-server/) · 个人维护

**连接 Claude 与 Final Cut Pro 的 MCP 服务器，读写时间线**

一个 MCP 服务器，通过 FCPXML 读写让 Claude 这类 MCP 客户端查看、编辑并生成 Final Cut Pro 时间线，无需插件。提供 15 组工具共 111 种操作：静音检测剪辑、标记、转录编辑、粗剪、关键帧与变速、跨 NLE 导出及推送到运行中的 FCP。每次写入有 sha256 日志且可撤销，生成采用报价-确认机制并设每次调用上限，附带安全测试与沙箱写入。依赖 Python 3.10+ 与 macOS 上的 Final Cut Pro。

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

- 15 组工具、111 种操作的 FCPXML 读取/编辑/生成
- 每次写入带 sha256 日志、可撤销，生成需 quote-then-confirm 确认
- preview.look 从源媒体读取剪辑点前后帧供模型自查
- find_footage 按拍摄日只读列出磁盘上的视频与照片

## 适用场景

- 用一句自然语言让 Claude 剪掉静音、批量加标记
- 从素材快速生成粗剪并推送到运行中的 Final Cut Pro
- 从转录文本生成章节标记、编辑字幕级转录
- 团队通过 .mcp.json 共享同一套剪辑工具配置

## 场景标签

 · 领域:音视频创作/开发者工具

## 证据(README 行号)

> L3: # AI tools for Final Cut Pro: fcp-mcp-server
> L16: claude mcp add fcpxml -e FCP_PROJECTS_DIR=~/Movies -- uvx fcp-mcp-server
> L230: - **Python 3.10+** · **Final Cut Pro for Mac 10.4+** (FCPXML 1.8+; the iPad app has no FCPXML path) · **Claude Des

## 星数曲线

```mermaid
xychart-beta
    title "DareDev256/fcp-mcp-server 星数(近 17 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 156 --> 193
    line [159, 160, 161, 163, 166, 169, 174, 173, 175, 182, 184, 186, 185, 186, 187, 189, 190]
```

2026-11-22 159 → 2026-12-21 190（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `60bd7962da89` · [字段定义](../../DATASET.md)*
