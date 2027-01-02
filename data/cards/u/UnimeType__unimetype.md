# UnimeType/unimetype

⭐ 25 · Shell · 推送 2026-12-29 · [GitHub](https://github.com/UnimeType/unimetype) · [官网](https://unimetype.com) · 组织维护 · 中文 README

**多语言混排输入法：ASCII 打字后一键转写母语**

跨 macOS/Windows/Linux/iOS/Android/ChromeOS 的输入法客户端，键盘始终保持 ASCII 输入，按 Caps Lock 或点击 Convert 将拼音/Romaji/Arabizi 等语音草稿就地转写为母语文字，保留英文词、URL、代码片段。桌面端通过 OpenAI 兼容本地运行时实现 100% 离线转写，官方发布 Apache-2.0 开源权重（9B/4B 中文等）于 Hugging Face，并附本地推理工具包、JSON 协议规范与 Smoke-60 基准；本仓库作为社区门户与公共 issue 跟踪器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 打字与转写分离：QWERTY 输入，Caps Lock 就地转写为母语
- 支持中文、日文、印地、阿拉伯、俄语等 12 种语言配对英文
- 开源离线模型（Apache-2.0）配合 Ollama/LM Studio/MLX/llama.cpp 本地运行
- 普通打字 0 字节上传，离线模式零网络请求

## 适用场景

- 中英混排写邮件或聊天时不想切换输入法
- 在 Figma/Vim/终端中避免候选窗吞掉单键快捷键
- 断网或隐私敏感环境下本地离线转写

## 场景标签

 · 领域:输入法/效率工具

## 证据(README 行号)

> L7:  One keyboard for all your languages, without switching keyboards across apps or mid-sentence.
> L28: UnimeType separates **typing** from **converting**: your keyboard stays in clean, predictable ASCII at all times, a
> L59: Desktop clients (`macOS`, `Windows`, `Linux`) support **100% offline on-device conversion** through any local OpenA

## 星数曲线

```mermaid
xychart-beta
    title "UnimeType/unimetype 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 27
    line [5, 7, 9, 11, 13, 14, 17, 18, 20, 21, 22, 23, 24, 23, 24, 25, 25]
```

2026-12-04 5 → 2027-01-02 25（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `956c95519749` · [字段定义](../../DATASET.md)*
