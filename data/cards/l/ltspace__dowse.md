# ltspace/dowse

⭐ 56 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/ltspace/dowse) · [官网](https://lter.space/dowse/) · 个人维护 · 中文 README

**Windows 离线全文搜索工具：搜 PDF/Office/代码/截图内容并接入 MCP**

约 15 MB 的 Windows 桌面应用与 CLI，基于 Tantivy BM25 建立本地索引，检索 PDF（含扫描件 OCR）、Office Open XML、Jupyter、78 种代码/配置格式与图片 OCR 文本；支持拼音/中文/日韩查询语法、Alt+` 快捷悬浮窗与跳转 file:line 到所选编辑器。通过 `dowse mcp` 以 stdio 提供只读 MCP 工具（multi_search/recent_files/search/preview 等）供 AI agent 调用，内置 Secret Firewall 排除 .env 与私钥。索引与数据全部留在本机，无遥测。安装器未签名，需绕过 SmartScreen 或校验 SHA-256。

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

- 本地 BM25 索引，热查询 <15 ms，OCR 扫描 PDF 至多 25 页
- 内置 MCP server（multi_search/recent_files/read_file_chunk 等 6 个工具与 3 个内置 prompt）
- 拼音/中文/GBK 编码查询，跳转 file:line 到 VS Code/JetBrains 等编辑器
- Secret Firewall 默认不索引 .env*、.ssh、私钥等敏感文件

## 适用场景

- 在大量 PDF/截图/代码文件里按内容秒搜并跳到具体行
- 给本地 AI agent 提供现成文件内容索引，代替逐文件 grep
- 中文/拼音混合文件名的桌面检索
- 离线环境下扫描件文字提取与检索

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L7:  Search the text inside your PDFs, Office docs, code, and screenshots. A ~15 MB Windows app that works offline, for 
> L95: Left alone, an agent greps the disk file by file, or leans on a local vector stack that weighs a gigabyte. `dowse m

## 星数曲线

```mermaid
xychart-beta
    title "ltspace/dowse 星数(近 6 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-25", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 51 --> 57
    line [52, 53, 54, 55, 56, 56]
```

2026-12-21 52 → 2027-01-02 56（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `d84d8f2d7352` · [字段定义](../../DATASET.md)*
