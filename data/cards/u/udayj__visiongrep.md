# udayj/visiongrep

⭐ 28 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/udayj/visiongrep) · 个人维护

**面向编码 agent 的本地语义图片搜索 CLI，基于 CLIP**

用 Rust 编写的单二进制命令行工具：对文件夹内的图片建立 CLIP 嵌入索引（存于 .visiongrep.db），之后可用文本描述、参考图片或两者组合检索相似图片，输出 JSON、纯文本路径或 NUL 分隔路径，便于接入 jq/xargs 等 shell 工具。主要面向可执行 shell 命令的编码 agent（附 SKILL.md 技能文件与 AGENTS.md 示例），也可人工使用。模型首次下载约 376–433 MB，之后可离线运行；支持断点续索引、contact sheet 网格图、多参考图与可调阈值。不支持 Intel Mac。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文本+参考图组合检索，输出 JSON/纯文本/NUL 分隔路径
- 嵌入索引持久化，重复查询毫秒级返回，支持断点续跑
- 提供 agent skill 文件与 AGENTS.md 集成说明
- 预编译二进制支持 Apple Silicon（Core ML/Neural Engine）与 Linux（ONNX INT8）

## 适用场景

- 让编码 agent 在项目图片库中按内容描述找图
- 从示例图批量找出风格相近的图片填入 mood board
- 在几千张照片中离线筛选封面图候选并生成对照网格

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: visiongrep searches a folder of images by what is in them. You describe what you want, show it
> L10: It is written mainly for coding agents such as Claude Code and Codex, though it works just as
> L20: The CLIP models run on your machine. The initial download is about 433 MB on macOS
> L235: On Apple Silicon, visiongrep uses native Core ML to run the FP16 DataComp CLIP vision

## 星数曲线

```mermaid
xychart-beta
    title "udayj/visiongrep 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 20 --> 28
    line [21, 24, 27, 27]
```

2026-12-30 21 → 2027-01-02 27（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `6e39288cf6cb` · [字段定义](../../DATASET.md)*
