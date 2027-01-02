# mifsopo1/MifBlender

⭐ 442 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/mifsopo1/MifBlender) · [官网](https://mifshowcase.store/mifblender) · 个人维护

**让 AI 助手通过 MCP 在运行中的 Blender 内建模的 server+插件**

以 Blender 插件加 MCP 服务器的形式提供 769 个带类型检查的工具，覆盖建模、材质与 UV、绑定与动画、仿真、渲染合成及网格质量检查；每个调用先校验再回读结果，一次调用对应一步撤销。支持 lean 模式按需加载工具包。本地运行、无账户，插件仅监听 127.0.0.1 并使用 token 配对；run_python 默认开启可在 Blender 内执行任意 Python，可通过偏好关闭；bl_gen_* 生成式工具需自行运行的 ComfyUI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 769 个 typed 工具，调用前校验、调用后回读场景状态
- 一次调用对应一步撤销，可对照参考图评分渲染结果
- 支持 headless 运行与 systemd/docker 部署方式
- 数据全部本地处理，插件仅监听 127.0.0.1 并带 token 配对

## 适用场景

- 用 AI 助手在 Blender 中做建模、材质与渲染
- 游戏资产减面并烘焙到贴图的 game-ready 处理
- 服务器或 CI 上无窗口运行 Blender 自动化任务

## 场景标签

 · 领域:3D 创作工具/AI 辅助

## 证据(README 行号)

> L42: **MifBlender lets your AI assistant work inside a running Blender**, through 769 typed, checked tools. Free for any
> L179: **Anything else:** `setup` also knows Windsurf, VS Code and Codex. For other MCP clients, run `uvx mifblender-mcp`
> L214: - The `bl_gen_*` tools are generative: they send a prompt to a ComfyUI you run yourself, and do nothing without on

## 星数曲线

```mermaid
xychart-beta
    title "mifsopo1/MifBlender 星数(近 24 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 483
    line [3, 135, 288, 321, 332, 345, 358, 365, 369, 375, 380, 385, 387, 394, 396, 397, 404, 410, 415, 422, 434, 436, 440, 440]
```

2026-12-04 3 → 2027-01-02 440（+437）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `52a05698aac9` · [字段定义](../../DATASET.md)*
