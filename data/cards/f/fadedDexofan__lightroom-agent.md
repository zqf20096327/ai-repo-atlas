# fadedDexofan/lightroom-agent

⭐ 15 · Lua · MIT · 推送 2026-12-29 · [GitHub](https://github.com/fadedDexofan/lightroom-agent) · [官网](https://www.npmjs.com/package/lightroom-agent) · 个人维护

**给摄影师用 AI agent 在 Lightroom Classic 中选片、修图、遮罩与导出**

由一个 MCP 服务器与一个 Lightroom Classic 插件组成：向 Claude Code、Codex 等 MCP 客户端提供目录检索、Develop 滑块、遮罩创建与导出等工具，并内置一份技能文件教 agent 按两遍筛选、先试调后批量、检查遮罩边缘与导出结果的工作流程；每次修改可在 Lightroom 自身渲染上核验。需要 macOS 上的 Lightroom Classic 15.0+ 与 Node.js 20+，通过 stdio 接入任意 MCP 客户端，写操作会直接修改打开的目录（提供只读环境变量开关）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器 + Lightroom Classic 插件，提供选片、Develop、遮罩、整理、导出、后台任务六类工具
- 内置 skill 教 agent 两遍选片、代表帧试调后批量复制、导出后核验
- 在 Lightroom 自身渲染上检查每次修改，导出后可检测主体内裁切
- 支持只读模式、令牌鉴权与 localhost 监听

## 适用场景

- 让 agent 批量筛选昨天的鸟类连拍并剔除糊片
- 按风格描述批量修图并保留原快照
- 把本周五星照片导出为 4:5 的 Instagram 用图

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L14: lightroom-agent is an MCP server and a Lightroom Classic plug-in. It gives Claude Code, Codex or any other MCP clie
> L54: |**Cull**|Search the catalog by file type (including HEIC) and other filters, rank bird and portrait bursts by blur
> L26: > **Works with:** Claude Code, Codex CLI, Claude Desktop and any other MCP client over stdio.

## 星数曲线

```mermaid
xychart-beta
    title "fadedDexofan/lightroom-agent 星数(近 10 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-28", "2027-01-02"]
    y-axis "stars" 2 --> 16
    line [3, 4, 5, 6, 10, 11, 13, 14, 15, 15]
```

2026-12-10 3 → 2027-01-02 15（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `2a2820d1fd8f` · [字段定义](../../DATASET.md)*
