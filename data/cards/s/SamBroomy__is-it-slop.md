# SamBroomy/is-it-slop

⭐ 18 · Rust · MIT · 推送 2026-12-28 · [GitHub](https://github.com/SamBroomy/is-it-slop) · 个人维护

**检测 AI 生成文本的 Rust/Python 文本分类器**

is-it-slop 是一个检测 AI 生成文本的文本分类器，基于 BPE 分词上的小型卷积网络（ConvLexV2，约 8.7 MB），用 Rust 的 Burn 框架原生运行，无需 Python 运行时与 GPU，GPU 加速为可选。文档被切成 256-token 块，输出校准后的 Human/AI/Mixed/Uncertain 四方判定、各状态 token 占比及对应文本片段。提供 CLI、Rust、Python、Node.js/WASM、Kotlin/JVM/Android 与 C99 多种接口，支持脚本友好的 json/jsonl/tsv 等输出格式与 coding-agent 场景的 agent 输出。短文本（<64 token）判定可信度下降并在输出中警告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一约 18 MB Rust 二进制内嵌模型，构建与运行时不下载任何内容
- 可选 GPU 后端：CUDA、ROCm、Metal、wgpu、Vulkan，失败时自动回退 CPU
- 四种判定（Human/AI/Mixed/Uncertain）与 3-state token 片段标注
- CLI、Python、Rust、Node/WASM、Kotlin/Android、C99 多语言接口

## 适用场景

- 检查一篇文章是否为 AI 生成
- 批量给文档打 Human/AI 标签并导出 jsonl/tsv
- 在 coding-agent 工作流中自动读取检测结果

## 场景标签

 · 领域:机器学习/文本检测

## 证据(README 行号)

> L15: `is-it-slop` is a small, fast, and accurate text classifier that detects AI-generated text. A small convolutional n
> L17: **No transformers, no Python runtime, and no GPU required. Just a single ~18 MB Rust binary with embedded model art
> L29: - **Long documents and mixed text**: reads every 256-token chunk, and reports the share of tokens that look AI, hum

## 星数曲线

```mermaid
xychart-beta
    title "SamBroomy/is-it-slop 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-03 18 → 2027-01-02 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4dbc4b6447a8` · [字段定义](../../DATASET.md)*
