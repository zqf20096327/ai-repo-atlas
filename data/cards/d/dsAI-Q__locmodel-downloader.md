# dsAI-Q/locmodel-downloader

⭐ 32 · C# · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/dsAI-Q/locmodel-downloader) · 个人维护 · 中文 README

**给 LocModel 等本地模型运行器下载模型的 Windows 工具**

Windows 桌面模型下载工具，从 HuggingFace、ModelScope、Civitai 三个站点获取模型文件，下载统一走 aria2c 多线程引擎。支持粘贴链接自动识别来源、批量队列混排、断点续传、下载后按文件大小或 sha256 校验；勾选 .gguf 主体时自动附带 mmproj 与分片，图片/视频模型按「主体+文本编码器+VAE」配方下齐并放入 LocModel 目录。便携解压即用，也可从源码 build.cmd 构建单文件 C# 程序。限制包括 260 字符路径上限、仅 64 位系统、令牌经 aria2 命令行可见等。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- HuggingFace / 魔塔 ModelScope / Civitai 三来源混合批量队列下载
- aria2c 多线程、断点续传、下载后 sha256 校验并删除坏文件重下
- 粘链接自动识别来源，.gguf 自动带 mmproj 与多分片
- 支持接管 LocModel 未完成的 .part 下载并从源码单文件构建

## 适用场景

- 为本地模型运行器批量下载 GGUF 大模型并自动补齐分片
- 从 Civitai 一次下齐图片/视频模型的三件套文件
- 校验已下载模型文件的完整性
- 国内网络下通过魔塔与镜像源下载 HuggingFace 模型

## 场景标签

 · 领域:AI基础设施/模型获取工具

## 证据(README 行号)

> L3: 给 LocModel 这类本地模型运行器配的模型下载工具（Windows）。可以同时从 **HuggingFace、魔塔 ModelScope、C站 Civitai** 三站下载，全部走 `aria2c` 多线程，支持断点续传、批量
> L22: - **不只给 LocModel 用**：主界面可以勾选任意文件；队列里 `repo :: *` 下载整个仓库（不限扩展名），ComfyUI 等工具的模型也能用它下；下载目录可改成任意路径
> L32: - `aria2c.exe` 下载引擎：便携包已内置；用单文件版时程序会问你要不要自动下载安装（约 2.4 MB）

## 星数曲线

```mermaid
xychart-beta
    title "dsAI-Q/locmodel-downloader 星数(近 17 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 7 --> 34
    line [9, 10, 13, 14, 16, 19, 20, 22, 23, 25, 27, 28, 29, 30, 31, 32, 32]
```

2026-11-26 9 → 2026-12-25 32（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5c8e8e9e2fe8` · [字段定义](../../DATASET.md)*
