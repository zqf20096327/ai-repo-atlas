# danalec/rgx

⭐ 35 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/danalec/rgx) · 个人维护

**面向开发者/Agent 的全文本搜索 CLI：可检索 167 种二进制文档格式**

ripgrep 兼容的命令行全文搜索工具，以进程内解码方式读取 PDF、Office 文档、压缩包、磁盘镜像、邮件、媒体元数据、数据库与 ONNX/GGUF 等模型文件，共 167 种格式，使用与 rg 相同的参数、输出格式与退出码，零外部依赖。面向需要检索二进制/结构化文件的开发者与编码 Agent：提供 --chunk/--max-tokens 按 token 预算截取片段、--outline 目录提取、--filter 元数据布尔过滤，并通过 --mcp 以 JSON-RPC 2.0 提供 MCP 服务器，含工作区限定与密钥文件拦截。基准表显示在压缩包语料上命中数多于 ripgrep。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `dual` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 进程内解码 167 种格式，ripgrep 兼容参数与 path:line:text 输出
- --mcp 提供 MCP 服务器（search/multi_search/outline/inspect/artifact_query 等）
- --chunk --max-tokens 按相关性排序并适配 token 预算，含密钥文件拦截与 --mcp-root 工作区限定
- 多渠道安装：winget/Scoop/Homebrew/AUR/Nix/Cargo，多架构与 SIMD 档位自动选择

## 适用场景

- 在含 PDF/Office/压缩包的文档目录里做命令行全文搜索
- 为 Claude Code/Cursor 等编码 Agent 提供可检索二进制文件的 MCP 搜索工具
- 检索本地 ONNX/GGUF/Safetensors 模型文件的元数据
- 按 MIME/作者/EXIF 等元数据条件过滤搜索结果

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: **`ripgrep` that reads inside 167 file formats — in-process, zero helper subprocesses.**
> L11: - **Rich metadata filtering & AI-ready** — query file attributes with `--filter`, inspect structure with `--outline
> L98: - **Built for AI agents & LLMs (`--mcp`)** — workspace-confined JSON-RPC 2.0 MCP server with secret-file blocking, 

## 星数曲线

```mermaid
xychart-beta
    title "danalec/rgx 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-10", "2026-12-21", "2026-12-22", "2027-01-02"]
    y-axis "stars" 30 --> 36
    line [31, 32, 33, 34, 35, 35]
```

2026-12-04 31 → 2027-01-02 35（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `8a65c527ea56` · [字段定义](../../DATASET.md)*
