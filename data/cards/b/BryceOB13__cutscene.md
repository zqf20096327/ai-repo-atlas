# BryceOB13/cutscene

⭐ 5 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/BryceOB13/cutscene) · 个人维护

**供 AI 编码代理调用的非生成式视频剪辑 MCP 服务器与 CLI**

cutscene 是面向编码代理的开源、非生成式视频与照片剪辑工具：代理读取素材摘要后编写 JSON 格式的剪辑决策列表（edl.json），cutscene 在渲染前校验该文件，用 FFmpeg 从用户自有素材渲染，对渲染结果运行 30 项检查，并按 token、美元与分钟统计每次剪辑成本。以 MCP 服务器（9 个核心工具）与 CLI 双形态提供，支持导出编辑器格式，不生成画面、语音或音乐，不上传任何数据。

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

- edl/1 JSON 剪辑格式：可读、可 diff、同文件渲染出相同帧，每帧带 provenance 来源记录
- 渲染前一次性返回全部校验错误，30 项交付/内容检查直接测量文件
- 9 个核心 MCP 工具（probe/beat_grid/contact_sheet/render 等），每个工具同为 CLI 命令
- 每次剪辑的 token、美元与分钟成本统计

## 适用场景

- 让 Claude Code/Codex 把素材文件夹剪成卡点竖版短片
- 对代理产出的剪辑做自动化质量检查与逐帧溯源
- 把 edl.json 导出为专业编辑器可用的格式

## 场景标签

`模型评测` `图像视频处理` · 领域:评测与运维

## 证据(README 行号)

> L19: cutscene is an open-source, non-generative video and photo editor for coding agents. Your agent writes the edit as 
> L28: |**Works with**|Claude Code and Codex, each recorded finishing an edit through the MCP server. Any other MCP client
> L59: claude mcp add cutscene -- uvx --from git+https://github.com/BryceOB13/cutscene cutscene mcp --root . --out ./out

## 星数曲线

```mermaid
xychart-beta
    title "BryceOB13/cutscene 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-09"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-03 5 → 2026-12-09 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `fc76f3d05d58` · [字段定义](../../DATASET.md)*
