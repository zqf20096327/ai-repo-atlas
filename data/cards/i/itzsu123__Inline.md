# itzsu123/Inline

⭐ 3 · HTML · MIT · 推送 2026-10-20 · [GitHub](https://github.com/itzsu123/Inline) · 个人维护 · 中文 README

**单文件 AI 阅读工具：在原文旁就地问答，数据存本地**

单个 Inline.html 文件的阅读工具，零依赖，无需安装部署：选中正文文本即在原处打开问答面板，追问以链式堆叠，折叠后以划线批注形式留在原文中。文章与问答存于浏览器 localStorage，API key 亦存本地，请求由浏览器直连 API、无后端。默认接入 DeepSeek，通过文件顶部两个常量可替换为任何 OpenAI 兼容 /chat/completions 服务。不处理 PDF，无账户、云同步与移动端应用，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 HTML 文件、零依赖，下载双击即用
- 选中文本就地弹出问答面板，追问链式堆叠并折叠为划线批注
- 数据全部存 localStorage，浏览器直连 API，无后端
- 修改两个常量即可切换任意 OpenAI 兼容端点，含本地 ollama

## 适用场景

- 阅读中英文文章时随时就地提问不打断注意力
- 本地 ollama 模型配合实现全离线问答
- 手机浏览器打开即用，文章与问答本地留存
- 将文章连同问答导出为 Markdown 归档

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: A single-file reading tool. Select text, a Q&A panel opens right there. Follow-ups stack into a chain. When you're d
> L43: - Your API key lives in `localStorage` too. Requests go straight from the browser to the API; there is no server in
> L58: **Any service exposing an OpenAI-compatible `/chat/completions` endpoint works.** For example:

## 星数曲线

```mermaid
xychart-beta
    title "itzsu123/Inline 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-30 3 → 2026-12-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `b1f2b23e4c55` · [字段定义](../../DATASET.md)*
