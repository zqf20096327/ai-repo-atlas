# fadelabs/phantom

⭐ 55 · Python · NOASSERTION · 推送 2026-11-04 · [GitHub](https://github.com/fadelabs/phantom) · [官网](https://fadelab.net?utm_source=github&utm_medium=repo) · 组织维护

**给混音/母带工作流的音频测量工具，为 AI 助手提供证据**

Phantom 是一个音频测量工具：通过 CLI、Python 库或 MCP 服务器运行，测量响度、频谱平衡、立体声、相位与频率掩蔽，并可对比参考曲目。核心分析不依赖 AI 助手；通过 MCP 服务器暴露 20 个工具供 Claude Code 等 MCP 客户端调用，附带的五个 Claude Code 技能用于解读测量结果与规划混音；另有 Reaper 和 Ableton Live 的独立 MCP 集成可在 DAW 内操作。支持 macOS/Linux 与 Python 3.11–3.13，Windows 不支持；分析在本地运行，输出目录受限制，并提供 40 个 PHANTOM_* 环境变量做配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器暴露 20 个测量/对比/处理工具（stdio）
- Claude Code 插件提供 5 个混音/母带相关技能
- 9 个内置流派参考档位，支持参考曲目对比与掩蔽排查
- 可选 processing/matching/separation extra（Pedalboard、Matchering、Demucs）

## 适用场景

- 混音前检查录音的削波、直流偏移、极性等问题
- 将混音与参考曲目做响度和频带平衡对比
- 批量分析多轨 stems 找出频率冲突并排查掩蔽
- 通过 MCP 让 AI 助手在 Reaper/Ableton 会话中读取测量并驱动操作

## 场景标签

 · 领域:音频工程/音乐制作工具

## 证据(README 行号)

> L3: Phantom measures audio and gives an AI assistant evidence to work with. Analyze a mix or a folder of stems, compare 
> L5: Use it as a command-line tool, a Python library, or an MCP server. The Claude Code plugin adds five skills for inter
> L39: The MCP server exposes 20 tools over stdio:

## 星数曲线

```mermaid
xychart-beta
    title "fadelabs/phantom 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-19", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 40 --> 56
    line [43, 41, 45, 47, 48, 49, 50, 51, 53, 54, 55, 55]
```

2026-11-02 43 → 2026-12-05 55（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `c3f902114991` · [字段定义](../../DATASET.md)*
