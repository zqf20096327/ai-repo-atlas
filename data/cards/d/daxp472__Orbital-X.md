# daxp472/Orbital-X

⭐ 13 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/daxp472/Orbital-X) · [官网](https://daxp472.github.io/Orbital-X/) · 个人维护

**基于本地模型的桌面 AI 编码 IDE，主打低内存占用**

基于 Tauri 2 与 Rust 构建的桌面编码 IDE，前端使用 Monaco 编辑器，支持 Windows/macOS/Linux 安装包。通过 Ollama 运行本地模型（qwen3、qwen2.5-coder、llama3.2），也可配置 OpenAI、Anthropic、Gemini、OpenRouter 等云 API。内置多组 Rust 引擎处理任务锚定、重复循环检测、JSON 修复与质量校验；提供 VFS 检查点、/rewind 回退、1–4 GB 虚拟内存上下文分页（VRAM↔RAM）以及三档安全策略模式。开发过程在 YouTube 直播。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Ollama 支持 100% 本地模型推理，密钥存于 OS Keychain
- 多个 Rust 引擎：goal/convention/loop_guard/parser/quality/recovery/verification
- VFS 检查点与 /rewind 回退，Monaco 内联红绿 diff 逐文件接受/拒绝
- 1–4 GB 虚拟内存上下文分页器，VRAM 65% 触发、90% 自动压缩

## 适用场景

- 在离线或隐私敏感环境下用本地模型做代码编辑与重构
- 让 Agent 模式自动执行多步编码任务并逐步审查 diff
- 在低内存机器上运行 AI 编码工具

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: # Orbital X — Local-AI Desktop Coding IDE
> L5: **High-performance, memory-conscious autonomous AI coding IDE powered by your own local models.**
> L64: - **Ollama + Multi-Provider Support:** Works offline-first with Ollama (`qwen3`, `qwen2.5-coder`, `llama3.2`) or cl

## 星数曲线

```mermaid
xychart-beta
    title "daxp472/Orbital-X 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-28", "2027-01-02"]
    y-axis "stars" 2 --> 14
    line [3, 10, 11, 12, 13, 13]
```

2026-11-23 3 → 2027-01-02 13（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `45701e659c7a` · [字段定义](../../DATASET.md)*
