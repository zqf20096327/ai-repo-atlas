# dsAI-Q/locmodel-downloader

⭐ 45 · C# · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/dsAI-Q/locmodel-downloader) · 个人维护 · 中文 README

**给本地模型运行器 LocModel 配的三源模型下载工具**

面向 LocModel 本地模型运行器的 Windows 下载工具，支持从 HuggingFace、ModelScope、Civitai 三站下载模型文件，统一走 aria2c 多线程引擎，具备断点续传、批量队列、重复任务跳过、下载后校验（大小/sha256）等机制；可自动补齐 .gguf 分片与 mmproj、按配方下载图片/视频模型三件套，并提供 --doctor/--selftest 等命令行入口。便携解压即用，需 64 位 Windows 与 .NET Framework 4.x，路径超 260 字符会失败。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三来源（HF/ModelScope/Civitai）混队列下载，aria2c 多线程与断点续传
- 下载后校验：默认比大小，verify=hash 时算 sha256，坏文件删除重下
- 勾选 .gguf 主体自动带上 mmproj 与多分片，图片/视频模型按三件套配方下齐
- 可接管 LocModel 未完成的 .part 文件，也能给 ComfyUI 等工具下模型

## 适用场景

- 给 LocModel 提前批量下载本地模型文件
- 从 HuggingFace 镜像或魔塔站下载大模型分片
- 校验本地已有模型文件是否完整
- 给 ComfyUI 等其他工具批量拉取模型仓库

## 场景标签

 · 领域:本地模型工具链/下载工具

## 证据(README 行号)

> L3: 给 LocModel 这类本地模型运行器配的模型下载工具（Windows）。可以同时从 **HuggingFace、魔塔 ModelScope、C站 Civitai** 三站下载，全部走 `aria2c` 多线程，支持断点续传、批量
> L22: - **不只给 LocModel 用**：主界面可以勾选任意文件；队列里 `repo :: *` 下载整个仓库（不限扩展名），ComfyUI 等工具的模型也能用它下；下载目录可改成任意路径

## 星数曲线

```mermaid
xychart-beta
    title "dsAI-Q/locmodel-downloader 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 11 --> 48
    line [14, 16, 19, 20, 22, 23, 25, 27, 28, 29, 30, 31, 32, 36, 40, 45]
```

2026-12-03 14 → 2027-01-01 45（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `ee7d5cd42b34` · [字段定义](../../DATASET.md)*
