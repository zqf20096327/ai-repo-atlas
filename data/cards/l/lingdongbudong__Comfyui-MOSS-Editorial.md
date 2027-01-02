# lingdongbudong/Comfyui-MOSS-Editorial

⭐ 21 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/lingdongbudong/Comfyui-MOSS-Editorial) · [官网](https://space.bilibili.com/516891894) · 个人维护 · 中文 README

**ComfyUI 节点：MOSS-Image 中文提示词与画框深度图自动装配**

面向 ComfyUI 的自定义节点插件，将 MOSS-Image 官方规范的中文提示词、画框布局 JSON 与姿势深度图装配流程整合进五页可视化面板：内置 103 条场景母题、2,515 位动漫角色词库、320 套中文映射服装、1,439 套离线深度图与 9 档画面风格，输出符合 abs_centralized/yxyx 规范的单行 JSON 与对齐深度图。插件本身不内置模型、不上传数据，图像生成由本地 ComfyUI 与模型完成；采用 PolyForm Strict License，未经许可禁止商用与二次分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 103 母题 × 2,515 角色 × 320 服装 × 1,439 内置深度图 × 9 档风格的可视化装配
- 输出严格遵循 MOSS-Image 官方 4 根字段单行紧凑 JSON 与自动对齐画框
- 纯本地离线运行，不内置模型、不上传用户数据
- 内置 8 步加速 + 25 步原版双轨超分工作流（OmniSR/AnimeJaNai）

## 适用场景

- 在 ComfyUI 里按 MOSS-Image 官方规范快速出中文提示词与画框 JSON
- 二次元/写实插画创作中按角色、服装、场景母题批量出图
- 用内置姿势深度图控制人物姿态与构图

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L24: > 1. 本插件仅负责本地组装 **MOSS-Image 提示词** 与 **姿势深度图**，不内置大模型、不上传任何用户数据；所有图像由你本地的 ComfyUI 与模型生成，请自行确认生成内容符合所在地法律法规与平台规范。
> L43: **MOSS-Image**（基于 Qwen3.5-9B 文本编码器与 5B 单流 DiT）原生支持高质量中文长文描写与 `abs_centralized / yxyx` 结构化画框 JSON 控制，但手工编写中心化像素坐标、管理
> L67: - **节点位置**：右键菜单 → `MOSS/提示词` → **★ MOSS 提示词 · 场景换装**（类名 `MOSSEditorialBuilder`）。

## 星数曲线

```mermaid
xychart-beta
    title "lingdongbudong/Comfyui-MOSS-Editorial 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 7 --> 22
    line [8, 15, 21, 21]
```

2026-12-30 8 → 2027-01-02 21（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 low · 依据 README sha `8268795e9091` · [字段定义](../../DATASET.md)*
