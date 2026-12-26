# ltspace/dowse

⭐ 54 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/ltspace/dowse) · [官网](https://lter.space/dowse/) · 个人维护 · 中文 README

**Windows 本地文件内容秒搜工具，为用户与 AI agent 提供离线检索**

约 15 MB 的 Windows 桌面搜索工具，对 PDF、Office 文档、代码与截图内容建立本地索引，支持拼音/CJK/GBK 查询、`Alt+`` 快捷键呼出预览、跳转到编辑器指定行。通过 Windows 内置 WinRT OCR 离线识别截图与扫描件（扫描 PDF 上限 25 页），索引自动排除 .env 与私钥等敏感文件。内置 `dowse mcp` MCP 服务器经 stdio 向 agent 提供检索工具；索引与配置全部留在本机，无网络请求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 100% 离线 OCR：截图与扫描 PDF 内容可搜索，无需下载模型或 Copilot+ NPU
- 内置 `dowse mcp` MCP 服务器，向 AI agent 提供只读检索工具与内置 prompts
- 支持拼音首字母/全拼、CJK、GBK 编码与精确短语等查询语法
- 索引自动排除 .env、SSH/AWS 配置与私钥，严格只读

## 适用场景

- 在电脑里按内容秒搜 PDF、Office 文档与代码
- 搜索截图里的报错信息并直接定位到原文件
- 让 Claude 等 agent 通过 MCP 检索本地文档与代码
- 中文环境下用拼音搜文件内容

## 场景标签

`OCR` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L7:  Instantly search inside your files — PDFs, Office docs, code, and screenshots — in ~15 MB, 100% offline, for you an
> L95: Stop burning context tokens with blind filesystem greps or heavy 1 GB local vector stacks. `dowse mcp` serves your 
> L186: - **Two crates**: `dowse` (Tantivy BM25 + RRF core, `jieba`/pinyin, `chardetng`, extractors, Secret Firewall, WinR

## 星数曲线

```mermaid
xychart-beta
    title "ltspace/dowse 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 51 --> 55
    line [52, 53, 54, 54]
```

2026-12-21 52 → 2026-12-26 54（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `05cbd934486d` · [字段定义](../../DATASET.md)*
