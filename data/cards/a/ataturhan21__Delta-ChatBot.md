# ataturhan21/Delta-ChatBot

⭐ 24 · Python · 推送 2026-12-22 · [GitHub](https://github.com/ataturhan21/Delta-ChatBot) · 个人维护

**上传 PDF/TXT 文档后用 RAG 对话问答的 Streamlit 应用**

基于 Streamlit 的本地单用户文档问答应用：上传 PDF 或 UTF-8 TXT 文件后，文档被解析、按 256 字符（重叠 32）分块、生成嵌入并存入 Chroma 向量库，用户在聊天界面提问并可展开来源面板查看检索到的原文段落。模型选择 OpenAI 或 Hugging Face，密钥在侧边栏输入并直接传给 provider client，不写入环境变量；每次上传使用独立临时目录并在解析后删除，文档集对应独立 Chroma collection。需要 uv 与外网连接，无在线演示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PDF/TXT 上传→分块→嵌入→Chroma 检索→对话问答的完整链路
- 支持 OpenAI 与 Hugging Face 两种模型来源，侧边栏切换并输入密钥
- API key 直接传入 provider client，不写入环境变量
- 检索片段可在来源文档面板中查看

## 适用场景

- 本地对自己上传的 PDF 报告或文档提问
- 查看回答所引用的原文片段以核对出处
- 单用户会话中切换模型与密钥做文档问答实验

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: A Streamlit application for asking questions about uploaded PDF and plain-text documents. It combines document loadi
> L37: Embedding and language-model calls use the selected external provider. The original model list and API integrations

## 星数曲线

```mermaid
xychart-beta
    title "ataturhan21/Delta-ChatBot 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-27 24 → 2026-12-26 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `85245762f7ad` · [字段定义](../../DATASET.md)*
