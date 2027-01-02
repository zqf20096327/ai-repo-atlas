# smallchao/EvoForge

⭐ 84 · 推送 2026-12-29 · [GitHub](https://github.com/smallchao/EvoForge) · [官网](https://evoforge.cc) · 组织维护 · 中文 README

**本地优先的 agent 驱动游戏世界生成工作台，可导出 Godot/UE5**

Rust + Tauri 构建的桌面应用，核心是程序化世界引擎与自演化 agent 内核的组合：agent 通过与玩家相同的协议驱动引擎，按 8 层制作管线从种子与参数生成 2D/3D 世界，执行回放、时间线分叉、逐像素对象 ID 检查与遮挡修复，最终交付为原生桌面可执行文件、单文件 WebGPU 页面或可编辑的 Godot/UE5 工程。仓库声明其非开源、采用非商业许可，提供 Windows/macOS 安装包，运行需自行配置模型 provider 的 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 层世界美术与视觉 QA 管线，含自动遮挡检测与区域修复
- 同一 game 目录可交付 Native/WebGPU/Godot 4.8/UE5 四种目标，Godot/UE5 输出可编辑工程
- 运行后反思沉淀 skills 与 memory，带审核队列、账本与回滚机制
- 三档沙箱（read-only/workspace-write/full-access），macOS Seatbelt 与 Windows Job Objects 隔离

## 适用场景

- 用自然语言描述并生成可玩的 2D/3D 游戏世界
- 将程序化世界导出为 Godot/UE5 可编辑工程继续开发
- 在本地运行长期自动化 agent 任务并审计其学习产物

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  The Agent-Native World Engine & Self-Evolving Desktop Workbench
> L5:  Describe a world. An agent builds it, plays it, visually inspects and repairs it, and ships editable projects to Na
> L99: ## 🧠 The Self-Evolving Agent Kernel & Workbench

## 星数曲线

```mermaid
xychart-beta
    title "smallchao/EvoForge 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-16", "2027-01-02"]
    y-axis "stars" 83 --> 95
    line [94, 84, 84]
```

2026-12-04 94 → 2027-01-02 84（-10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `6a8372a045c8` · [字段定义](../../DATASET.md)*
