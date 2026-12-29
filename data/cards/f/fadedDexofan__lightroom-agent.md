# fadedDexofan/lightroom-agent

⭐ 15 · Lua · MIT · 推送 2026-12-22 · [GitHub](https://github.com/fadedDexofan/lightroom-agent) · [官网](https://www.npmjs.com/package/lightroom-agent) · 个人维护

**让 AI agent 在 Lightroom Classic 中筛选、修图、蒙版并导出照片**

由 MCP 服务器与 Lightroom Classic 插件两部分组成，向 Claude Code、Codex CLI、Claude Desktop 等任何 MCP 客户端提供目录检索、Develop 滑块、蒙版、组织与导出工具；内置 skill 教会 agent 两轮筛选、逐光照情境先修样片再批量套用、检查蒙版边缘，并在 Lightroom 自身渲染上核验每次修改（含导出文件的裁切检查）。要求 macOS 与 Lightroom Classic 15.0+、Node.js 20+；工具会直接写入打开的目录，可用只读环境变量关闭写操作。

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

- MCP 服务器 + Lightroom Classic 插件，支持任意 stdio MCP 客户端
- 工具覆盖筛选（cull）、Develop、AI/渐变/画笔蒙版、组织与 HDR JPEG/AVIF/JPEG XL 导出
- 内置 skill：两轮筛选、代表性帧先行修图、导出后在 Lightroom 渲染上核验
- 提供只读模式、本地令牌认证与详细计时日志

## 适用场景

- 让 agent 批量筛选连拍照片并给出拒选理由
- 让 agent 按提示为照片做修图与天空蒙版并对比前后效果
- 批量按星级整理关键词、收藏集并按预设导出社媒尺寸

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L14: lightroom-agent is an MCP server and a Lightroom Classic plug-in. It gives Claude Code, Codex or any other MCP clie
> L27: > **Needs:** Lightroom Classic 15.0 or later on macOS (Windows is untested) and Node.js 20 or later.

## 星数曲线

```mermaid
xychart-beta
    title "fadedDexofan/lightroom-agent 星数(近 10 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-28", "2026-12-29"]
    y-axis "stars" 2 --> 16
    line [3, 4, 5, 6, 10, 11, 13, 14, 15, 15]
```

2026-12-10 3 → 2026-12-29 15（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `e0dca3fc15b8` · [字段定义](../../DATASET.md)*
