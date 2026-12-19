# abdel-darwish-27/bambu-cloud-mcp

⭐ 50 · TypeScript · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/abdel-darwish-27/bambu-cloud-mcp) · 个人维护

**让 AI 助手在云模式下搜索、切片并打印 Bambu 3D 模型的 MCP 服务器**

面向拥有 Bambu Lab 打印机的用户的 MCP 服务器：助手可搜索/下载 MakerWorld 模型、分析悬垂、用本地 Bambu Studio 预设切片、预览板材并通过 Bambu 官方插件发送打印；打印机保持云模式，Handy 应用继续可用。内建基于 libBambuSource 的云模式摄像头取流、X1 归零并降床检查料床、打印配方存档复打等工具；发送打印受 preview_id 一次性校验限制。依赖 Linux 上的 Bambu Studio、Node.js 18+ 与 Python3/Pillow。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MakerWorld 搜索、下载与本地预设切片的完整工作流
- 云模式摄像头取流（libBambuSource）与 X1 归零降床检查
- preflight_print 与 preview_id 机制防止未经预览的打印
- 约 40 个 MCP 工具覆盖监控、控制、文件与多机管理

## 适用场景

- 在助手对话中从 MakerWorld 找模型、切片并直接下发打印
- 打印前让 AI 查看料床是否清空
- 保存切片配方以便日后重打同一模型

## 场景标签

 · 领域:3D打印/硬件控制

## 证据(README 行号)

> L29: { "mcpServers": { "bambu": { "command": "node", "args": ["/path/to/bambu-cloud-mcp/dist/index.js"] } } }
> L74: |Models|`makerworld_search`, `makerworld_model`, `makerworld_download`, `analyze_model`|
> L117: Cloud printing uses the networking plugin in your Bambu Studio installation. Cloud-mode pause, resume and stop hav

## 星数曲线

```mermaid
xychart-beta
    title "abdel-darwish-27/bambu-cloud-mcp 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 44 --> 51
    line [45, 50]
```

2026-12-18 45 → 2026-12-19 50（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7b9038ce30a5` · [字段定义](../../DATASET.md)*
