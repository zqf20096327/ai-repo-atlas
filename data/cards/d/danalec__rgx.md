# danalec/rgx

⭐ 33 · Rust · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/danalec/rgx) · 个人维护

**读取 167 种文件格式内部文本的 ripgrep 兼容搜索 CLI**

rgx 是一个 ripgrep 兼容的全文搜索命令行工具：对 PDF、Office 文档、压缩包/磁盘镜像、SQLite/Parquet 等数据库、邮件、媒体元数据以及 ONNX/GGUF/Safetensors 等模型文件做进程内解码后按 rg 相同的 flags、输出格式与退出码检索，无需预先建索引。它为 AI agent 场景提供 MCP 服务器模式、--chunk 语义分块、--max-tokens token 预算裁剪与机密文件拦截；本体不依赖外部运行时。安装覆盖 winget/Homebrew/Nix/cargo 及多平台发行包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 进程内解码 167 种二进制/结构化格式，无需辅助子进程
- 与 ripgrep 兼容的 flags、path:line:text 输出与 0/1/2 退出码
- 内置 MCP 服务器模式（--mcp/--mcp-config）供 agent 接入
- --chunk/--max-tokens/--outline 按 token 预算输出相关性排序片段

## 适用场景

- 在脚本与 shell 中替代 rg 搜索文档/压缩包内部内容
- 为编码类 AI agent 提供可检索 PDF、数据库与模型文件的 MCP 工具
- 从 GGUF/ONNX/Safetensors 等模型文件中检索元数据
- 按元数据过滤并缓存提取结果做重复检索

## 场景标签

 · 领域:开发者工具/全文检索

## 证据(README 行号)

> L3: **`ripgrep` that reads inside 167 file formats — in-process, zero helper subprocesses.**
> L9: - **Rich metadata filtering & AI-ready** — query file attributes with `--filter`, inspect structure with `--outline`
> L35: ## Built for AI agents & LLMs

## 星数曲线

```mermaid
xychart-beta
    title "danalec/rgx 星数(近 10 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-19"]
    y-axis "stars" 26 --> 34
    line [27, 28, 29, 30, 29, 30, 31, 32, 33, 33]
```

2026-11-20 27 → 2026-12-19 33（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a09830513e57` · [字段定义](../../DATASET.md)*
