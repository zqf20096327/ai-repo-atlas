# Abhishek764/open-parakeet

⭐ 3 · Rust · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Abhishek764/open-parakeet) · [官网](https://open-parakeet.vercel.app) · 个人维护

**Windows 悬浮 AI 面试辅助工具，复用已登录的 Claude Code/Codex 作答**

Rust 编写的 Windows 悬浮窗口面试辅助工具：设置页录入简历（PDF/DOCX/TXT）、公司与职位描述，主窗口实时显示面试者发言转写并提供输入框提问；可截屏框选编码题（最多 7 张）交由 AI 求解，答案支持多语言代码改写、50 条历史翻阅、全局快捷键与屏幕共享隐藏（WDA_EXCLUDEFROMCAPTURE）。不自建服务端，通过本机已登录的 Claude Code 或 Codex CLI 调用模型，无需 API key；实时听写需自备 Deepgram key。会话本地保存在 ~/.openparakeet/sessions。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过已登录的 Claude Code / Codex CLI 作答，无需 API key
- 屏幕框选截图（最多 7 张）交 AI 解题，代码支持 Py/C++/Java/JS 改写
- 全局快捷键与屏幕共享隐藏（Windows 10 2004+）
- 可选系统音频回环实时转写，流式接入 Deepgram（自备 key）

## 适用场景

- 在线面试时悬浮窗口内让 AI 回答面试官提问
- 框选屏幕上的编程题让 AI 给出多语言解法
- 面试后回看本地保存的历史问答记录

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L14: An open-source, floating AI interview copilot for Windows, written in Rust.
> L25: - **Floating overlay** — a borderless, always-on-top window (700 px wide) with two boxes: what the
> L15: It answers with the **Claude Code** or **OpenAI Codex** command-line tool you already have

## 星数曲线

```mermaid
xychart-beta
    title "Abhishek764/open-parakeet 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-18"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-18 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `f10738bc9e9a` · [字段定义](../../DATASET.md)*
