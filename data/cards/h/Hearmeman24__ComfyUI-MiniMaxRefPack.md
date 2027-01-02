# Hearmeman24/ComfyUI-MiniMaxRefPack

⭐ 57 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Hearmeman24/ComfyUI-MiniMaxRefPack) · [官网](https://hearmemanai.com/runpod-templates/minimax-h3/) · 个人维护

**ComfyUI 节点包：管理 MiniMax H3 图生视频参考素材并自动写提示词**

面向 ComfyUI 的自定义节点包，围绕 MiniMax H3 Reference-to-Video 提供参考素材管理：通过节点自带 UI 上传图片/视频/音频，18 个参考输出加 prompt 一次性接线，另含面向 MiniMax H3 Image 编辑的图像参考管理节点（最多 9 图）。提示词生成支持三种路径：OpenRouter 托管多模态模型、本地 OpenAI 兼容服务器（自动扫描常见端口）、或直通不调用。配置可导出 JSON 在不同安装间迁移，带 debug 输出显示完整请求内容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 参考素材上传/预览/裁剪，18 个参考输出一次接线
- 自动提示词：OpenRouter / 本地 OpenAI 兼容服务器 / 直通三种路径
- Local LLM 按钮扫描 loopback 常见端口并一键填入 URL 与模型 id
- 配置导出 JSON 跨安装迁移，debug 输出完整请求

## 适用场景

- 在 ComfyUI 中做 MiniMax H3 参考到视频生成时免接线管理素材
- 本地运行 OpenAI 兼容服务器离线生成提示词，素材不出机器
- 在 RunPod 等云实例间携带节点配置复现工作流

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: Install it from **ComfyUI Manager**: search for *MiniMax References Manager*.
> L7: One node that manages every reference for **MiniMax H3 Reference to Video**, writes the prompt for you, and saves th
> L18: - **Run it on your own machine.** `prompt_provider: local` points the prompt writer at any OpenAI-compatible server

## 星数曲线

```mermaid
xychart-beta
    title "Hearmeman24/ComfyUI-MiniMaxRefPack 星数(近 7 点)"
    x-axis ["2026-12-18", "2026-12-22", "2026-12-24", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 46 --> 58
    line [47, 48, 49, 51, 56, 57, 57]
```

2026-12-18 47 → 2027-01-02 57（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `c3a80001ea4e` · [字段定义](../../DATASET.md)*
