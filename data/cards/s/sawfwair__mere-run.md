# sawfwair/mere-run

⭐ 102 · Swift · MIT · 推送 2026-12-22 · [GitHub](https://github.com/sawfwair/mere-run) · [官网](https://mere.run) · 个人维护

**在 Mac 本地运行多模态 AI 模型与 API 服务的 CLI 工具**

面向 Apple Silicon Mac 的本地模型运行工具，提供 CLI 与 Studio 两种界面，共享模型与运行历史。覆盖聊天、图像生成与编辑、视频与音频生成、语音合成/转录、视觉定位与 OCR、嵌入、LoRA 训练、评测等任务；模型经 `model pull` 下载，带预检报告显示磁盘与内存需求及许可条款确认。另含环回地址的 OpenAI 兼容 API 服务器与远程执行/中继工作流。macOS 15+ 为起点，Linux 提供无头主机包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 与 Studio 两种界面共享模型与运行历史
- OpenAI 兼容 API 服务器，支持 embeddings/图像/视频/语音/视觉路由
- model pull 带 --preflight 预检：来源、磁盘需求、阻塞项
- 支持 LoRA 适配器训练、评测包运行与模型基准

## 适用场景

- 在 Mac 上离线聊天、生成图像/语音/音乐/视频
- 本地启动 OpenAI 兼容 API 供其他客户端调用
- 对本地媒体做转录、说话人分离、OCR 与目标跟踪
- 下载模型前预检内存、磁盘与许可条件

## 场景标签

`图像生成` `语音合成` `视频生成` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L12: Run AI models on your Mac with the `mere.run` command-line interface (CLI)
> L121: |API serving|`api serve`, `open-webui quickstart`, `model runtime`, `status`|Serve local models, connect clients, 

## 星数曲线

```mermaid
xychart-beta
    title "sawfwair/mere-run 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-11-29", "2026-12-04", "2026-12-12", "2026-12-16", "2026-12-23"]
    y-axis "stars" 96 --> 103
    line [97, 98, 99, 100, 101, 102, 102]
```

2026-11-24 97 → 2026-12-23 102（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `9f7cae8db927` · [字段定义](../../DATASET.md)*
