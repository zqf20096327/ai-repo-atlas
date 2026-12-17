# DareDev256/fcp-mcp-server

⭐ 187 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/DareDev256/fcp-mcp-server) · [官网](https://pypi.org/project/fcp-mcp-server/) · 个人维护

**连接 Claude 与 Final Cut Pro 的 MCP server，读写时间线**

一个面向 Final Cut Pro 编辑者的 MCP server：让 Claude 等客户端通过 FCPXML 读取、编辑与生成时间线，无需插件或补丁。提供 15 组工具、111 项操作，覆盖剪切、静音去除、标记、转写编辑、粗剪、跨 NLE 导出及推送到运行中的 Final Cut Pro；每次写入带 sha256 日志且可撤销，生成采用先报价后确认的机制，内置沙盒写入与对抗输入测试。安装通过 uvx/pip，需 Python 3.10+ 与 macOS 版 Final Cut Pro。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 组工具、111 项操作读写 FCPXML 时间线
- 每次写入带 sha256 日志、可撤销，生成需确认后才执行
- preview.look 从源媒体读取剪辑点前后帧供模型自查
- find_footage 按拍摄日只读列出磁盘上的视频与照片

## 适用场景

- 用自然语言让 Claude 去除访谈静音、加章节标记
- 从素材片段生成粗剪并推送进 Final Cut Pro
- 把 Frame.io 评论转成时间线标记
- 在剪辑前核对素材日期与文件信息

## 场景标签

 · 领域:视频剪辑工具/AI 集成

## 证据(README 行号)

> L3: # AI tools for Final Cut Pro: fcp-mcp-server
> L16: claude mcp add fcpxml -e FCP_PROJECTS_DIR=~/Movies -- uvx fcp-mcp-server
> L230: - **Python 3.10+** · **Final Cut Pro for Mac 10.4+** (FCPXML 1.8+; the iPad app has no FCPXML path) · **Claude Des

## 星数曲线

```mermaid
xychart-beta
    title "DareDev256/fcp-mcp-server 星数(近 17 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17"]
    y-axis "stars" 152 --> 189
    line [155, 156, 158, 159, 160, 161, 163, 166, 169, 174, 173, 175, 182, 184, 186, 185, 186]
```

2026-11-18 155 → 2026-12-17 186（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a16a65fd3cc3` · [字段定义](../../DATASET.md)*
