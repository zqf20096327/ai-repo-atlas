# wiltodelta/remove-ai-watermarks

⭐ 6,851 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/wiltodelta/remove-ai-watermarks) · [官网](https://raiw.cc) · 个人维护

**检测并去除图像/视频/音频/文本中的 AI 水印与溯源元数据**

Python 库、CLI 与 agent skill 三种形态：用 identify 读取文件的 AI 溯源信号，用 metadata/visible/audio/text 等子命令剥离 AI 元数据（C2PA、SynthID 签名、TC260 AIGC 标签等）、去除可见 AI 标记（Gemini、Sora、豆包等），可选配合公共音频水印模型检测与基于扩散的像素再生去除不可见水印。声明仅限对自己拥有内容依法使用，部分司法辖区限制去除 AI 标签。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- identify 只读检测，支持 C2PA、SynthID 签名、TC260 AIGC 元数据与 Unicode 隐写识别
- 可见水印去除覆盖 Sora/Veo/Seedance/Doubao/Kling 等多种视频标记，支持目录批处理与选择性 GOP 流复制
- 多种 pip extras 拆分安装模式，从纯 CPU 元数据处理到 CUDA 扩散再生
- 同时提供 agent skill 与 MCP server 集成形态

## 适用场景

- 检查自己生成图像的 AI 溯源与水印情况
- 批量清理 AI 生成视频中的可见标记与元数据
- 剥离生成文件中的 C2PA 内容凭证与 AIGC 标签

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: Check provenance and remove AI watermarks from images, video, audio, and text you generated or edited.
> L82: |Goal|Command|GPU|
> L133: ## Installation modes

## 星数曲线

```mermaid
xychart-beta
    title "wiltodelta/remove-ai-watermarks 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 6455 --> 6881
    line [6490, 6520, 6540, 6558, 6570, 6584, 6601, 6618, 6633, 6650, 6655, 6665, 6671, 6696, 6713, 6725, 6753, 6765, 6777, 6780, 6786, 6793, 6800, 6805, 6814, 6828, 6846]
```

2026-11-25 6,490 → 2026-12-24 6,846（+356）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `0522da74323d` · [字段定义](../../DATASET.md)*
