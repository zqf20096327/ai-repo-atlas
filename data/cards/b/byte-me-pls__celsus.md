# byte-me-pls/celsus

⭐ 4 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/byte-me-pls/celsus) · 个人维护

**保持排版翻译整本 PDF 书籍的桌面应用/MCP/自托管服务**

Celsus 接收 PDF 书籍并输出目标语言（约 130 种）的同版式译本：解析页面文本块并保留字体、样式、表格与图片位置，代码、公式和数字不送翻；逐块送入所选模型翻译，本地校验答案（漏译、加注释、行数不符则重试），并在页面内自动排版容纳更长译文。提供桌面应用（Windows/macOS/Linux 安装包）、面向 Claude/ChatGPT 等 MCP 聊天应用的接入、以及 Docker 自托管服务端（含账号与审计日志）。暂只支持 PDF，扫描件需 OCR 或自带文本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐块翻译并在本地校验结果，不合格的块附带原因重试
- 保留栏位、表格、页眉脚注与段内样式，字型按宽度就近匹配
- 约 130 种语言，支持阿拉伯语连写、RTL 排版、CJK 断行
- 三种使用形态共享同一引擎：桌面应用、MCP 聊天接入、Docker 服务端

## 适用场景

- 把英文技术书整本翻译成中文并在内置阅读器对照阅读
- 用已有的 Claude/ChatGPT 订阅通过 MCP 让助手代为翻译书页
- 家庭服务器上部署共享书库，多人从浏览器访问

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3:  A library that translates books without breaking their layout.
> L32: 3. **A model translates block by block.** Each block goes to the model you chose with a little of the text around
> L114: The desktop app can add Celsus to the chat and coding apps it finds on your computer: Claude, OpenAI Codex, Gemini

## 星数曲线

```mermaid
xychart-beta
    title "byte-me-pls/celsus 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-18"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-04 3 → 2026-12-18 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `ff48c7796bb2` · [字段定义](../../DATASET.md)*
