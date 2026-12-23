# ataturhan21/Delta-ChatBot

⭐ 24 · Python · 推送 2026-12-22 · [GitHub](https://github.com/ataturhan21/Delta-ChatBot) · 个人维护

**对上传 PDF/TXT 文档提问的 Streamlit 问答应用**

基于 Streamlit 的单用户本地文档问答应用：加载上传的 PDF 与 UTF-8 文本，按 256 字符/32 重叠切分，经嵌入与 Chroma 向量库检索后交给对话式 LangChain 链生成回答，并可展开面板查看被检索的原文段落。模型与嵌入调用外部的 OpenAI 或 Hugging Face 服务，API key 仅传入对应客户端不写入环境变量，上传文件在独立临时目录解析后删除。需 Poetry 与 provider 凭据方可运行，仓库无开源许可。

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

- PDF/TXT 上传、分块、Chroma 检索与对话式问答的完整流程
- 支持在侧栏选择 OpenAI 或 Hugging Face 模型
- 回答可展开查看检索到的源文档段落
- API key 按会话传入客户端，上传文档使用隔离的 Chroma collection

## 适用场景

- 对上传的 PDF 报告或文本资料进行问答
- 本地单用户环境下检索并核对文档出处

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: A Streamlit application for asking questions about uploaded PDF and plain-text documents. It combines document loadi
> L20: 1. Choose an OpenAI or Hugging Face model in the sidebar.

## 星数曲线

```mermaid
xychart-beta
    title "ataturhan21/Delta-ChatBot 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-24 24 → 2026-12-23 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3353efa04119` · [字段定义](../../DATASET.md)*
