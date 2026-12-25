# superfang-119/DirectCut

⭐ 21 · C++ · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/superfang-119/DirectCut) · [官网](https://github.com/superfang-119/DirectCut/releases/tag/v1.0.0) · 个人维护 · 中文 README

**让 AI Agent 通过 MCP 控制全部功能的本地视频剪辑器**

开源的本地运行非线性视频编辑器，C++20 + WebGPU 渲染，内置 FFmpeg 9.1 共享库。核心机制是通过 MCP（Streamable HTTP /mcp 与 stdio directcut-cli --mcp）暴露 87 个工具，覆盖时间线剪辑、调色、转场、字幕、多机位切换与导出，供 Claude Code、Cursor 等 Agent 客户端驱动；Agent 编辑在 ?draft= 沙箱中暂存，支持预览、提交与一键回滚。本地 AI 部分含 sherpa-onnx 语音识别生成动态字幕、MODNet 人像抠图等 9 个本地模型。Windows x64 提供安装包与便携版，macOS/Linux 需从源码构建；二进制未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 87/87 全软件 MCP 工具，经自动化 E2E 覆盖门验证
- ?draft= 沙箱暂存 Agent 编辑，支持 diff 检查与原子回滚
- 内置 sherpa-onnx（SenseVoice-Small + Silero-VAD）离线语音识别与动态字幕
- 无损 .room/.dcut 项目互操作，另支持 FCPXML 1.10 导出

## 适用场景

- 让 AI Agent 按自然语言指令完成粗剪、去静默、字幕与导出
- 本地离线环境处理素材，不上传云端
- 批量生成竖屏 9:16 重构图与社媒字幕预设的视频
- 多机位音频对齐同步切换剪辑

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: **Open-source, local-first AI-native video editor — native C++20 & WebGPU at 4K 128 FPS, full-software 87-tool MCP c
> L34: - 🤖 **100% Full-Software MCP (`87 / 87` Tools + OS GUI Parity)**: Every timeline edit, color grade, 112-item WGSL s

## 星数曲线

```mermaid
xychart-beta
    title "superfang-119/DirectCut 星数(近 8 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 5 --> 22
    line [6, 11, 13, 16, 18, 19, 20, 21]
```

2026-12-18 6 → 2026-12-25 21（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0e3fc974d853` · [字段定义](../../DATASET.md)*
