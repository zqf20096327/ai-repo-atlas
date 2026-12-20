# RavanaYogan/kumbha

⭐ 4 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/RavanaYogan/kumbha) · [官网](https://ravanayogan.github.io/projects/#kumbha) · 个人维护

**Windows 离线语音助手：唤醒词+本地 Qwen3 执行语音命令**

面向 Windows 用户的个人语音助手，由免费组件构成：faster-whisper 在 GPU 上做语音识别，命令决策由本地 Ollama 运行的 Qwen3 4B 或 Gemini 免费档完成，语音用 Kokoro 本地合成，长期记忆存 SQLite 并以本地嵌入做 RAG 检索。双角色设计：Kumbha 执行操作电脑的命令（开关应用、音量、定时、经 Phone Link 拨号），Ravana 负责对话问答。依赖 NVIDIA GPU、Edge 与 uv，界面为带全息人脸的卡片窗口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 唤醒词/热键唤醒，语音命令经本地 Qwen3 4B（Ollama）离线执行
- RAG 长期记忆：SQLite 存储 + 本地嵌入按语义检索旧对话
- 模型链切换机制：单个模型配额耗尽自动换下一个 Gemini 模型
- 全息人脸界面带唇同步、状态动画与口令锁保护关机类操作

## 适用场景

- 离线用语音控制电脑：开关应用、调音量、设定时提醒
- 本地保存并按语义回忆个人计划、事项与人名偏好
- 通过手机经 Phone Link 语音拨打联系人电话
- 切换到对话角色进行问答与闲聊

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: A personal voice assistant for Windows, in the spirit of Siri or Bixby, built only from free tools.
> L10: Kumbha runs fully offline on a local model (Qwen3 4B through Ollama); without it he uses Google's Gemini on its fre
> L22: - ✅ **Voice commands.** Speech recognition on your GPU (faster-whisper); replies are spoken sentence by sentence as

## 星数曲线

```mermaid
xychart-beta
    title "RavanaYogan/kumbha 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-20"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-19 4 → 2026-12-20 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9c2fbc6f3bf9` · [字段定义](../../DATASET.md)*
