# niobium617/prompt-reverse-engineer-skill

⭐ 18 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/niobium617/prompt-reverse-engineer-skill) · 个人维护 · 中文 README

**把文本/图片/视频/剧本/ComfyUI 工作流逆向拆解为可复用 Prompt 的 Agent 技能**

以 SKILL.md 插件形态安装在 Claude Code、Cursor、Codex、DeepSeek Harness、豆包五类 Agent 平台上的技能：用户提交文本、图片、视频、剧本或 ComfyUI 工作流 JSON，技能通过本地 Python 脚本提取确定性信号（字数/主色/镜头切分/工作流节点），语义判断由宿主 Agent 完成，最终输出适配 16 种生成模型语法的可复用 Prompt，附百分制六维加权评分与优化建议。脚本层不可用时降级为纯指令模式仍可运行。不生成可导入的 ComfyUI 工作流，不调用生成平台 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模态输入（文本/图片/视频/剧本/ComfyUI 工作流 JSON）拆解为可复用 Prompt
- 输出适配 16 种目标模型语法（MJ/SD/FLUX/GPT Image/即梦/Sora/Kling 等）
- 百分制六维加权质量评分与前后评分对比
- 纯插件形态：无前后端、无数据库、无 API key、脚本仅用 Python 标准库

## 适用场景

- 看到爆款文案或 AI 图片，想反推出可复用的生成 Prompt
- 把剧本逐场景生成为图片/视频提示词
- 诊断和改写效果不稳的已有 Prompt 并对比评分
- 只读拆解 ComfyUI 工作流并生成跨平台兼容报告

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: > 支持 **Claude Code / Cursor / Codex / DeepSeek Harness / 豆包** 五大平台 · **文本 / 图片 / 视频 / 剧本小说 / ComfyUI 工作流** 多模态输入 · *
> L9: 看到一篇爆款文案、一张惊艳的 AI 图片、一段电影感短视频，想知道「它是怎么被生成的」？把作品丢给本技能，它会自动拆解其主体、风格、结构与参数，反向还原出可复刻、可修改的专业 Prompt，并适配输出为各主流生成模型的格式。手上已有
> L11: 纯插件形态：无前端、无后端、无数据库、无 API key、无状态、幂等、零新增依赖（脚本仅用 Python 标准库 + opencv/pillow/numpy）。

## 星数曲线

```mermaid
xychart-beta
    title "niobium617/prompt-reverse-engineer-skill 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-12-09", "2026-12-15", "2026-12-27", "2026-12-28"]
    y-axis "stars" 14 --> 19
    line [15, 16, 17, 18, 18]
```

2026-11-29 15 → 2026-12-28 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 low · 依据 README sha `44583953ec9d` · [字段定义](../../DATASET.md)*
