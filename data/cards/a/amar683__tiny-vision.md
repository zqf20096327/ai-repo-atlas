# amar683/tiny-vision

⭐ 16 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/amar683/tiny-vision) · [官网](https://huggingface.co/amartomar683/tiny-vision) · 个人维护

**36M 参数本地图片/视频描述器，让 AI 助手能看懂视频**

一个 36M 参数的图像与视频 captioner：冻结的 DINOv2-small 编码器加上在 COCO 上从头训练的 adapter 与解码器（14M 可训练参数），可在笔记本 CPU 上运行，视频全程本地处理不上传。通过 MCP server（stdio）暴露 summarize_video、caption_image、describe_video 三个工具，接入 Claude Desktop、Claude Code 等 MCP 客户端；也提供 CLI 命令与 Colab/Gradio demo。附带评测（BLEU/CIDEr）、基准对比脚本、自定义训练与 Hugging Face 导出流程。语音与音频尚不在支持范围。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 冻结 DINOv2-small 编码器 + COCO 训练的 caption 解码器，CPU 可运行
- MCP server 提供三个工具：整段视频分镜摘要、图片描述、带时间戳的视频时间线
- 镜头切换检测与场景分组，长视频合并相似场景并限制最多 100 个场景
- 提供 eval.py/bench.py 评测脚本、训练预设与 Hugging Face 模型导出

## 适用场景

- 让 Claude 等 MCP 助手回答关于本地视频内容的问题
- 为视频生成分镜文本摘要后粘贴给任意 LLM 使用
- 在 COCO 类图像描述数据集上训练并导出自己的小模型

## 场景标签

`图像视频处理` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L11: Under the hood it's a **36M-parameter** image and video captioner, small enough to run on
> L14: It plugs into any MCP app (Claude Desktop, Claude Code, Cursor, VS Code, LM Studio and
> L133: `mcp_server.py` exposes three tools over stdio:

## 星数曲线

```mermaid
xychart-beta
    title "amar683/tiny-vision 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-18", "2026-12-25", "2026-12-31"]
    y-axis "stars" 7 --> 17
    line [8, 9, 12, 13, 14, 15, 16, 16]
```

2026-12-02 8 → 2026-12-31 16（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `6a06f801efd9` · [字段定义](../../DATASET.md)*
