# lefinehq/nakkash

⭐ 97 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/lefinehq/nakkash) · [官网](https://nakkash.lefine.ai) · 组织维护

**面向 agent 的可编程动效与视频渲染引擎**

以 JSON 场景文件描述视频，引擎负责逐帧计算、数值化校验并原生渲染输出，无需浏览器与额外运行时。面向 AI agent 设计：一行式修改、以数字回答的检查项，并提供 `nakkash skill install` 安装 agent 技能与写作指南。支持 macOS Apple Silicon 与 Linux x86_64 预编译二进制、Colab 零安装演示及 Rust 源码构建；可导入 `.aep` 工程与 `.mogrt` 模板（兼容性声明）。Linux 需先执行 `nakkash codecs fetch` 启用 H.264。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 场景即数据：JSON 场景文件描述视频，引擎逐帧渲染
- 为 agent 设计：一行式编辑、数值化自动检查
- 原生渲染输出 H.264/HEVC/ProRes/AV1，无浏览器依赖
- 导入 .aep 工程与 .mogrt 模板

## 适用场景

- 让 AI agent 通过编辑场景文件生成动效视频
- 以代码方式批量生成模板视频变体
- 在 CI 或无 GUI 环境中程序化渲染视频

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **An open-source, AI-native engine for programmable motion graphics and video.**
> L10: - **Made for agents.** One-line edits, checks that answer in numbers, and no frames to look at.
> L56: - For agents: install the agent skills with `nakkash skill install` (scenes, templates, and gradient backgrounds), 

## 星数曲线

```mermaid
xychart-beta
    title "lefinehq/nakkash 星数(近 13 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1 --> 105
    line [9, 11, 14, 18, 19, 22, 23, 24, 25, 28, 40, 68, 97]
```

2026-11-25 9 → 2026-12-24 97（+88）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e33b1e4bd515` · [字段定义](../../DATASET.md)*
