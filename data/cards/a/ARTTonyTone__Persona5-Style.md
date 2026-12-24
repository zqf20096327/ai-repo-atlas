# ARTTonyTone/Persona5-Style

⭐ 3 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ARTTonyTone/Persona5-Style) · 个人维护

**让 AI 生成 Persona 5 风格设计图的 agent 技能**

一个 SKILL.md 格式的 agent 技能包：为 AI 生成的图形注入统一的 Persona 5 风格——勒索信式拼贴字、斜贴纸、贴纸切割物件与红黑白锯齿色块。使用时由 agent 根据需求现场编写 Python 脚本（依赖 Pillow）按目标尺寸渲染图像，修改即改脚本重渲。技能内置风格规则与'避免 AI 通用感'清单，可按平台名称（如 YouTube 缩略图）自动匹配尺寸。可通过复制文件夹安装到 Claude Code/Claude 应用，也支持其他读取 SKILL.md 的 agent；亦可脱离 agent 直接运行示例脚本。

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

- 以 SKILL.md 定义风格规则与反通用感清单（无渐变/发光/填充形状等）
- agent 现场生成 Python 脚本渲染，按平台名称查尺寸与安全区
- 可脱离 agent 直接运行 Python 示例脚本（any_size.py、publisher_banner.py）
- 支持 Claude Code、Claude 应用及 Codex CLI、OpenClaw 等读取 SKILL.md 的 agent

## 适用场景

- 为视频/游戏项目生成指定尺寸的风格化缩略图与横幅
- 给发布页与商店页做统一风格的图标与素材
- 用日常对话迭代修改海报文字与布局

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: An agent skill that gives AI designs one clear style: Persona 5-inspired ransom-note letters,
> L7: white. You tell your agent what the design is for, and it writes a short Python script that builds
> L122:   SKILL.md                      the style, the rules against generic looks, sizes and the agent's workflow

## 星数曲线

```mermaid
xychart-beta
    title "ARTTonyTone/Persona5-Style 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `ebe94534cb34` · [字段定义](../../DATASET.md)*
