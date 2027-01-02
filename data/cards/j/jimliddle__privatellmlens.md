# jimliddle/privatellmlens

⭐ 33 · HTML · BSD-3-Clause · 推送 2026-12-29 · [GitHub](https://github.com/jimliddle/privatellmlens) · 个人维护

**面向 Ollama 本地模型的零服务器单文件网页聊天界面**

单文件浏览器界面，无需应用服务器，页面直接与模型服务器通信：支持 Ollama、llama.cpp 服务器及浏览器内 WebGPU 模型的流式对话，多会话线程管理与版本切换；在浏览器内读取 PDF/DOCX/PPTX 等文档并结合 BM25 关键词检索与 all-MiniLM-L6-v2 语义检索定位相关段落并标注出处页码；聊天、文档与 API 密钥在浏览器存储中加密，可设口令锁与加密备份；可在桌面及 Android Termux 环境运行，另提供 GitHub Pages 托管版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件 index.html（约 850 KB）即可运行，无应用服务器
- 浏览器内读取 PDF/DOCX/PPTX/CSV 等格式并给出答案出处定位
- BM25 与 all-MiniLM-L6-v2 语义双路检索定位文档段落
- 本地存储加密、口令锁与加密备份；数据默认不出设备

## 适用场景

- 在本地通过浏览器与 Ollama/llama.cpp 模型对话
- 向本地模型提问并引用 PDF/DOCX 文档中的出处
- 在 Android + Termux 上获得可安装为应用的本地聊天界面
- 要求聊天记录与文档不上传设备的私有使用场景

## 场景标签

`聊天机器人` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L5: PrivateLLMLens is a single file browser interface for local Ollama, llama.cpp and optional in browser WebGPU models.
> L20: - Streams replies from Ollama, from a llama.cpp server, or from a small model running in the browser.

## 星数曲线

```mermaid
xychart-beta
    title "jimliddle/privatellmlens 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-12-03 33 → 2027-01-02 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `592490e484d8` · [字段定义](../../DATASET.md)*
