# entity12208/EditorAI

⭐ 44 · C++ · MIT · 推送 2026-12-02 · [GitHub](https://github.com/entity12208/EditorAI) · [官网](https://editorai.pages.dev) · 个人维护

**让 AI 按自然语言描述生成 Geometry Dash 关卡的 Geode 模组**

Geometry Dash 的 Geode 模组：在游戏内按 E 键或点击浮动气泡打开面板，用自然语言描述关卡并设置难度/风格/长度，AI 生成结果放置在编辑器独立预览图层，用户可接受、编辑或拒绝；支持实时方块放置、生成过程会话日志、按 BPM+波形分析关卡音乐以同步玩法、跨生成的 scratch 记忆与任务清单，以及评分反馈让模型学习用户偏好。因 Geode 索引规范不允许 AI 放置对象，该模组仅经 GitHub 发布 .geode 文件，桌面与移动端均可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言描述生成关卡，结果落在独立编辑器图层可接受/编辑/拒绝
- 支持 Ollama 本地运行（6+ GB VRAM）与多种托管 provider
- 分析关卡音乐 BPM+波形以同步玩法
- 评分机制随使用学习用户口味

## 适用场景

- 用文字描述快速生成 Geometry Dash 关卡草稿
- 本地离线运行模型生成关卡，数据不出本机
- 在编辑器中边看 AI 实时放置方块边修改

## 场景标签

 · 领域:游戏/模组工具

## 证据(README 行号)

> L3: Describe a Geometry Dash level in plain words and watch it get built for you. EditorAI talks to the AI of your choic
> L45: 3. Describe what you want, set difficulty/style/length (or type your own), press **Generate**

## 星数曲线

```mermaid
xychart-beta
    title "entity12208/EditorAI 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-14", "2026-11-28", "2026-12-03", "2026-12-05"]
    y-axis "stars" 42 --> 45
    line [43, 44, 43, 44, 44]
```

2026-11-02 43 → 2026-12-05 44（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `078242b5e445` · [字段定义](../../DATASET.md)*
