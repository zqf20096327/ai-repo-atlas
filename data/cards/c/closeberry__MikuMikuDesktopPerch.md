# closeberry/MikuMikuDesktopPerch

⭐ 24 · C++ · MIT · 推送 2026-12-17 · [GitHub](https://github.com/closeberry/MikuMikuDesktopPerch) · 个人维护

**Windows 桌面 MMD 模型常驻桌面宠物，支持本地 LLM 对话**

基于 Win32 + Direct3D 12 + DirectComposition 的桌面常驻吉祥物，透明显示用户自备的 PMX 模型，以程序生成的动作行走、坐窗沿、悬挂，支持 VMD 待机/点击动作、物理演算、眨眼呼吸视线上叠加，最多同屏 6 个角色。AI 部分：通过 OpenAI 兼容 API 连接本机运行的 LLM（llama.cpp/Ollama/LM Studio）进行对话，配合 VOICEVOX/AivisSpeech 发声、日文 IME 口型同步、人物设定与记忆。更新通过 GitHub Releases 校验 SHA-256 后替换文件。模型与动作不随软件分发，需自行确认授权条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本机 LLM 对话（仅限 localhost 的 OpenAI 兼容 API），对话内容不外送
- 程序生成行走/坐/悬挂动作，支持 VMD 待机/走路/表情动作替换
- VOICEVOX/AivisSpeech 发声与基于 IME 读音的口型同步
- 最多 6 个角色同屏，各自独立记忆与人物设定

## 适用场景

- 在桌面上常驻展示自己的 MMD/PMX 模型角色
- 用本地 LLM 与桌面角色对话且数据不出本机
- 给角色配置人物设定，让多个角色互相闲聊

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: デスクトップ上にMMDモデル（PMX）を透過表示する常駐マスコットです。プログラムで生成したオリジナルのモーションで歩いたり、ウィンドウの縁に座ったりぶら下がったり、待機中にしぐさをしたり、クリックに反応したりします。VMDモーショ
> L64: このコンピューターで動くLLMとおしゃべりできます。返事はマスコットの頭の上に、漫画のような吹き出しで表示されます。会話の内容は、このコンピューターの外には送りません。
> L66: - **準備**：llama.cpp の `llama-server`、Ollama、LM Studio など、OpenAI互換のAPI（`/v1/chat/completions`）を持つLLMのサーバーを用意し、日本語が得意な

## 星数曲线

```mermaid
xychart-beta
    title "closeberry/MikuMikuDesktopPerch 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-29", "2026-12-03", "2026-12-23"]
    y-axis "stars" 21 --> 25
    line [22, 23, 24, 24]
```

2026-11-24 22 → 2026-12-23 24（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `7e67f756dac9` · [字段定义](../../DATASET.md)*
