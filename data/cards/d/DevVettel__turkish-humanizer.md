# DevVettel/turkish-humanizer

⭐ 34 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/DevVettel/turkish-humanizer) · 个人维护

**去除土耳其语文本 AI 写作痕迹的 Claude 技能**

一个 Agent Skills 格式的技能包，内置 47 条土耳其语 AI 写作模式目录与 6 条过度修正模式，供用户在自己的 LLM 对话中使用：粘贴文本后按规则重写，去除句式结构、翻译腔、标点等 AI 痕迹，同时保留含义、数字、术语与人名。可在 Claude（Skill 上传）、Claude Code（插件）、ChatGPT（自建 GPT 或上传单文件规则）、Gemini（Gem）及其他支持文件上传的对话工具中使用。附带纯 Python 标准库的命令行脚本 tara.py，用于统计文本中的模式并与原稿比对数字、专有名词与谨慎措辞是否保留。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 47 条写作模式 + 6 条过度修正模式的目录，附强弱标签触发机制
- 多工具适配：Claude Skill、Claude Code 插件、ChatGPT/Gemini 指令、npx skills add
- tara.py 比对工具：校验数字、URL、专有名词与谨慎措辞是否被保留
- 仅重写功能外提供只检测不重写的审查模式

## 适用场景

- 把 AI 生成的土耳其语文章改写成更自然的表达
- 翻译成土耳其语后去除翻译腔
- 只检查文本中存在哪些 AI 写作模式而不改写
- 在 Claude Code 里直接修正常规文档中的土耳其语段落

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L27: turkish-humanizer bu örüntüleri yakalar ve metni yeniden yazar. İsterseniz yeniden yazmadan yalnızca hangi örüntüle
> L43: |**Claude** (claude.ai, masaüstü, mobil)|Skill olarak yükleyin|2 dakika|
> L54: Skill yalnızca Claude'da tam hâliyle çalışır: Claude ihtiyaç duydukça örüntü kataloğunu ve kural dosyalarını kendis

## 星数曲线

```mermaid
xychart-beta
    title "DevVettel/turkish-humanizer 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-12", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 23 --> 35
    line [24, 25, 26, 29, 30, 31, 34, 34]
```

2026-12-03 24 → 2027-01-01 34（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d5e0f88ba602` · [字段定义](../../DATASET.md)*
