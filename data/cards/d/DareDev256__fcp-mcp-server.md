# DareDev256/fcp-mcp-server

⭐ 192 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/DareDev256/fcp-mcp-server) · [官网](https://pypi.org/project/fcp-mcp-server/) · 个人维护

**让 Claude 读写 Final Cut Pro 时间线的 MCP 服务器**

连接 Claude 与 Final Cut Pro 的 MCP 服务器，读取和写入 FCPXML 文件，无需插件。提供 15 组工具、111 项操作：剪切、分割、静音去除、从转写与节拍生成标记、粗剪、关键帧、转写编辑及推送到运行中的 Final Cut Pro。每次写入有 sha256 日志并可撤销，生成采用先报价后确认的每调用上限机制，含 195 项对抗输入安全测试。支持 Claude Code、Claude Desktop、Codex 等多种 MCP 客户端接入。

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

- 读取/写入 FCPXML，15 组工具、111 项操作
- 每次写入带 sha256 日志并可撤销，生成先报价后确认
- 剪点预览以帧图内联返回，供 Claude 自检剪切结果
- find_footage 按拍摄日列出磁盘上的视频与照片

## 适用场景

- 通过对话指令剪辑 Final Cut Pro 时间线
- 从转写文本批量添加章节标记
- 检查素材盘上按拍摄日整理的文件
- 跨 NLE 导出并推送到 Final Cut Pro

## 场景标签

 · 领域:视频剪辑/AI 开发者工具

## 证据(README 行号)

> L16: claude mcp add fcpxml -e FCP_PROJECTS_DIR=~/Movies -- uvx fcp-mcp-server
> L68: **Cut it.** 15 grouped tools, 111 operations: trims, splits, silence removal,
> L253: - **Python 3.10+** · **Final Cut Pro for Mac 10.4+** (FCPXML 1.8+; the iPad app has no FCPXML path) · **Claude Des

## 星数曲线

```mermaid
xychart-beta
    title "DareDev256/fcp-mcp-server 星数(近 19 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 156 --> 195
    line [159, 160, 161, 163, 166, 169, 174, 173, 175, 182, 184, 186, 185, 186, 187, 189, 190, 192, 192]
```

2026-11-24 159 → 2026-12-23 192（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f38d227ea992` · [字段定义](../../DATASET.md)*
