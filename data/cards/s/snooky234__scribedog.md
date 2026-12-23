# snooky234/scribedog

⭐ 24 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/snooky234/scribedog) · [官网](https://sourceforge.net/projects/scribedog/) · 个人维护

**本地 AI 的所见即所得 Markdown 笔记编辑器，含语音听写**

一个以纯 Markdown 文件为存储的 WYSIWYG 编辑器，支持标题/表格/图片格式化渲染、笔记链接与反向链接、版本历史、段落提醒、Zen 模式、涂鸦与主题定制。AI 部分默认走本地模型（Ollama、Jan.ai、LM Studio 开箱即用），提供选中文本改写、跨库 agentic 聊天（改动需确认后才写入）、基于自身笔记的知识库问答与离线 whisper.cpp 语音听写；云服务商为可选项。提供 Windows/Linux 桌面版、Docker 自托管 Server Edition 及 VS Code 扩展。聊天需约 9B 以上参数模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 AI：Ollama、Jan.ai、LM Studio 开箱即用，云端严格可选
- whisper.cpp 离线语音听写，音频不出设备
- agentic 聊天可跨笔记提出编辑，改动经确认后生效
- Server Edition 支持 Docker 自托管与多人共享库

## 适用场景

- 在本地保存隐私笔记与日记，不经过云服务
- 用本地模型改写、翻译、润色文稿
- 基于自己的笔记库向 AI 提问并查看引用来源
- 在自有服务器/NAS 上自托管并从手机访问笔记

## 场景标签

`知识库管理` `文档问答` `AI 写作` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L19: ScribeDog is an editor where you write and format like in a document, with no
> L31: - 🤖 **Supported by local AI.** Ollama, Jan.ai and LM Studio work out of the box. Cloud providers are strictly opt-i
> L130: Dictate into a note or into an AI prompt. Speech recognition runs locally with

## 星数曲线

```mermaid
xychart-beta
    title "snooky234/scribedog 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-11-29", "2026-12-05", "2026-12-23"]
    y-axis "stars" 20 --> 25
    line [21, 22, 23, 24, 24]
```

2026-11-24 21 → 2026-12-23 24（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `be793412dbad` · [字段定义](../../DATASET.md)*
