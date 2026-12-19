# kareem-g/swooplet

⭐ 68 · Rust · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/kareem-g/swooplet) · [官网](https://huggingface.co/kareemgameel/Swooplet-Omni-2B) · 个人维护

**本地运行的小型语音/文本控制电脑模型与桌面应用**

Swooplet 提供一个 2.2B 参数（约1.4 GB）的本地模型与 Mac/Linux 桌面应用：用户用语音或文字下达指令，应用读取屏幕控件列表并执行点击、输入、滚动、拖拽、画标注等操作，简单命令不经模型直接执行。状态为早期测试版，Windows 上应用尚不能控制电脑，但模型可在自有程序中调用。模型可指向任意本地模型文件，或改用云端 provider；模型官方版数据不出本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单一本地模型（Swooplet-Omni-2B）完成看屏、听语音、点击、输入、绘图
- 说话中途可打断/改指令，边说边执行
- 简单命令无模型、百毫秒级执行；长任务分步执行并在失败时报告
- 支持 OpenAI 格式的其他 provider 与 Ollama/LM Studio/vLLM 等本地运行时

## 适用场景

- 在 Mac/Linux 上用语音控制应用打开、切换与操作
- 无网络环境下本地执行桌面指令
- 在自己的程序里调用该模型（Windows 亦可用）

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Tell your computer what to do. Type it or say it, and Swooplet does it.
> L114: OpenAI · Anthropic · Google Gemini · OpenRouter · Ollama · LM Studio · vLLM · anything that speaks the OpenAI form
> L16: > **Status: early test version.** The model is finished and free to download. The app runs on Mac and Linux for tes

## 星数曲线

```mermaid
xychart-beta
    title "kareem-g/swooplet 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 10 --> 73
    line [15, 68]
```

2026-12-18 15 → 2026-12-19 68（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `14d700871af7` · [字段定义](../../DATASET.md)*
