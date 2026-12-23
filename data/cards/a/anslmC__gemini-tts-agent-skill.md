# anslmC/gemini-tts-agent-skill

⭐ 4 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/anslmC/gemini-tts-agent-skill) · 个人维护

**让 AI 编码代理调用 Gemini TTS 生成语音旁白的 Agent Skill**

仓库本体即一个可安装的 Agent Skill：克隆整个仓库后，兼容的 AI 编码代理（OpenCode、Codex、Gemini CLI、Hermes、Claude Code、Cursor、GitHub Copilot）按 SKILL.md 指引运行捆绑的 Python tts.py CLI，调用 Gemini TTS 模型将文本合成为 WAV 语音，支持指定 speaker、风格、表情、文件名与输出目录。按文本+语音+风格本地缓存生成结果，重复运行不消耗 API 调用。安装方式为 git clone 到代理的 skills 目录，需配置 GOOGLE_API_KEY，依赖 google-genai==3.8.0。claude.ai 需走 ZIP 上传流程且沙箱内生成未经验证。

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

- 克隆即安装：仓库根目录本身就是 Agent Skill，含指令与 Python 实现模块
- 支持 OpenCode/Codex/Gemini CLI/Hermes/Claude Code/Cursor/Copilot 的安装路径与调用语法表
- 本地缓存复用：相同文本+语音+风格重跑直接复制缓存 WAV，不重复 API 调用
- 可通过 speaker/风格/表情标签定制语音旁白

## 适用场景

- 在编码代理会话中按需生成语音旁白并保存为 WAV
- 为演示视频或项目说明生成指定风格的配音
- 团队项目内提交 skill 目录共享给成员使用

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L5: `gemini-tts-agent-skill` turns text into expressive WAV voice narration using
> L33: The root `SKILL.md` (skill name `gemini-tts-agent-skill`, invocation
> L45: - run the bundled `tts.py` CLI (never reimplement synthesis);

## 星数曲线

```mermaid
xychart-beta
    title "anslmC/gemini-tts-agent-skill 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-18", "2026-12-23"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-12 3 → 2026-12-23 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `0cc23c963291` · [字段定义](../../DATASET.md)*
