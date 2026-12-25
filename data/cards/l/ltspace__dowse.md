# ltspace/dowse

⭐ 54 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/ltspace/dowse) · [官网](https://lter.space/dowse/) · 个人维护 · 中文 README

**Windows 本地全盘搜索工具：文件名、文档内容与截图 OCR，供用户与 AI agent 使用**

基于 Rust + Tantivy + Tauri 的 Windows 全盘搜索工具，以 Alt+` 唤起的命令面板形式提供，索引文件名、PDF/Office/代码文档内容与截图离线 OCR 文字（调用 Windows 内置 WinRT OCR，不下载模型），支持中文拼音、GBK 编码查询与编辑器 file:line 跳转。安装器自带 CLI 与 `dowse mcp` MCP 服务器，将本地索引以 6 个只读工具暴露给 AI agent，并内置 Secret Firewall 阻止索引 .env、私钥等敏感文件。零联网、零遥测。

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

- 离线 OCR 截图与扫描 PDF（WinRT 内置，0 B 模型）
- Tantivy BM25 全文索引，支持拼音与 GBK 查询
- MCP 服务器以 6 个只读工具向 agent 提供本地搜索
- Secret Firewall 索引期拦截 .env*/私钥等文件

## 适用场景

- 在大量截图和扫描合同里搜文字内容
- 用拼音或首字母检索中文文件名并跳到编辑器对应行
- 让 Claude 等 agent 通过 MCP 检索本地文件与最近截图

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L7:  Search inside PDFs, scanned contracts, code, and screenshots as fast as filenames — ~15 MB, 100% offline, for you a
> L35: ### Connect Your AI Agent (`dowse mcp`)

## 星数曲线

```mermaid
xychart-beta
    title "ltspace/dowse 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 51 --> 55
    line [52, 53, 54]
```

2026-12-21 52 → 2026-12-25 54（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `b334570657d4` · [字段定义](../../DATASET.md)*
