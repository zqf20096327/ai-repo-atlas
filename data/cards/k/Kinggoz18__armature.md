# Kinggoz18/armature

⭐ 17 · TypeScript · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/Kinggoz18/armature) · 个人维护

**帮助 LLM 构建并修复 three.js 三维场景的工具**

Armature 为语言模型提供构建 three.js 三维场景的执行与校验环境：运行模型生成的程序，读取运行中场景的尺寸、接触、间隙与遮挡等测量数据，将偏差以数值形式反馈给模型迭代修复，直到全部检查通过。输入支持文字、图片或视频动作提取，提供 App、命令行与 MCP server 三种使用方式。需 Node.js 22.18+ 与 Chromium 系浏览器，AGPL-3.0 许可。README 的评测仅覆盖 Claude 系列模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 运行模型程序并测量场景，输出带数值距离的修复反馈
- 支持文字、图片与视频动作读取三种输入
- 提供 App、CLI、MCP server 与 HTTP 四种接入方式
- 文本测量反馈使无视觉能力的模型也可构建场景

## 适用场景

- 用本地小模型生成 three.js 场景并自动修复
- 从视频提取动作并应用到模型生成的角色上
- 通过 MCP 客户端在编码助手内调用三维构建

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: Armature helps language models build better 3D scenes and models in three.js, from a whole valley to a part for a 3D
> L7: It is made for models that struggle to do this alone, such as small hosted models and models on your own computer. I
> L62: To use it from an MCP client such as Claude Code, have the client start `node /path/to/armature/bin/armature.ts mcp

## 星数曲线

```mermaid
xychart-beta
    title "Kinggoz18/armature 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 7 --> 18
    line [8, 13, 17, 17]
```

2026-12-28 8 → 2027-01-01 17（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0916b70ae59f` · [字段定义](../../DATASET.md)*
