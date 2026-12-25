# danalec/rgx

⭐ 35 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/danalec/rgx) · 个人维护

**ripgrep 兼容 CLI：搜索 PDF/Office/压缩包/邮件等 167 种文件格式内部文本**

纯 Rust 编写的全文搜索 CLI，兼容 ripgrep 的参数、输出格式与退出码，可在 PDF、Word/Excel/PowerPoint、ZIP 等压缩包、邮件、媒体元数据以及 GGUF/ONNX 等模型文件内执行文本搜索。全部格式解析在进程内完成，无需外部辅助工具。面向 AI agent 场景提供 --chunk/--max-tokens 片段截取、--outline 目录提取与 --mcp 服务器模式；Windows/macOS/Linux/FreeBSD 等多平台提供安装包，自动检测 CPU SIMD 档位。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ripgrep 兼容 CLI，相同的 rg 参数、path:line:text 输出与退出码
- 进程内解码 167 种格式，无外部辅助子进程与外部运行时
- 面向 LLM 的 --chunk/--max-tokens、--outline、--mcp ArtifactStore 分页输出
- 内置密钥文件拦截与 --mcp-root 工作区限定

## 适用场景

- 在文档和压缩包中查找 ripgrep 跳过的二进制内容
- 让编码类 agent 直接搜索 PDF/Office/数据库文件而无需临时脚本
- 按 token 预算提取相关性排序的文本片段供模型使用
- 搜索 GGUF/ONNX 等模型文件与邮件归档中的文本

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: **`ripgrep` that reads inside 167 file formats — in-process, zero helper subprocesses.**
> L9: - **Rich metadata filtering & AI-ready** — query file attributes with `--filter`, inspect structure with `--outline`
> L37: Coding agents (Claude Code, Cursor, Codex, Antigravity, DeepSeek Harness) rely on `ripgrep` for fast codebase searc

## 星数曲线

```mermaid
xychart-beta
    title "danalec/rgx 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-21", "2026-12-22", "2026-12-25"]
    y-axis "stars" 27 --> 36
    line [28, 29, 30, 29, 30, 31, 32, 33, 34, 35, 35]
```

2026-11-26 28 → 2026-12-25 35（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `5e2a15de7a7a` · [字段定义](../../DATASET.md)*
