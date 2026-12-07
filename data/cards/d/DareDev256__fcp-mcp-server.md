# DareDev256/fcp-mcp-server

⭐ 173 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/DareDev256/fcp-mcp-server) · [官网](https://pypi.org/project/fcp-mcp-server/) · 个人维护 · 中文 README

**让 Claude 读取/编辑/生成 Final Cut Pro 时间线的 MCP 服务器**

以 FCPXML 为中介的 MCP 服务器：解析 Final Cut Pro 导出的 XML 为 Python 对象，提供 15 组共 109 个操作（修剪、拆分、去静音、标记、粗剪、关键帧、变速、转写编辑等），修改后可导回 FCP。所有时间值用有理分数避免舍入误差；每次写入带 sha256 日志且可撤销，生成走报价-确认流程。非插件、不触碰原始文件。Live Mode 可经 Apple 官方事件推送到运行中的 FCP。仅限 macOS 与 FCP 10.4–12.4（13.0 部分验证）。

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

- 15 组工具、109 个操作，读写 FCPXML，无插件无补丁
- 有理分数时间表示，任意帧率下零舍入误差
- 写入日志带 sha256 可撤销，生成先报价后确认（per-call cap）
- Live Mode 经 Open Document Apple 事件推送 FCPXML 到运行中的 FCP

## 适用场景

- 让 Claude 批量去除静音、打标记、做粗剪等重复性剪辑
- 从转写文本中提取章节标记与引语点
- 把 Frame.io 评论转成时间线标记
- 剪辑师远程用自然语言修改并推送时间线到 Final Cut Pro

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L16: claude mcp add fcpxml -e FCP_PROJECTS_DIR=~/Movies -- uvx fcp-mcp-server
> L60: **Cut it.** 15 grouped tools, 109 operations: trims, splits, silence removal,
> L219: - **Not a plugin** — it doesn't run inside Final Cut Pro

## 星数曲线

```mermaid
xychart-beta
    title "DareDev256/fcp-mcp-server 星数(近 20 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 127 --> 178
    line [131, 139, 145, 147, 149, 150, 151, 154, 155, 156, 158, 159, 160, 161, 163, 166, 169, 174, 173, 173]
```

2026-11-07 131 → 2026-12-07 173（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `cca6b16fa4b8` · [字段定义](../../DATASET.md)*
