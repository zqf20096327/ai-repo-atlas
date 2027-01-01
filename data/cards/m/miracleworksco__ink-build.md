# miracleworksco/ink-build

⭐ 5 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/miracleworksco/ink-build) · [官网](https://ink.build) · 组织维护

**面向 AI agent 的开源硬件设计桌面应用**

Ink Build 是一个开源硬件设计应用，用户通过编码 agent（如 Claude Code、Codex）编辑硬件模型，变更实时显示在 3D 查看器中。agent 会运行 Ink 检查并报告通过、已估算或未验证的需求项，查看器展示部件清单。提供 macOS (Apple Silicon) 与 Linux (x64) 安装脚本，桌面应用内含 Ink 引擎与示例项目；也可从源码构建，Linux 桌面构建需要编译工具链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编码 agent 编辑硬件模型，3D 查看器实时显示变更
- 运行 Ink 检查并报告已验证/估算/未检查项
- 提供安装脚本与从源码构建两种途径
- 独立 fork 自 T3 Code，MIT 许可

## 适用场景

- 用自然语言让 agent 修改相机云台等硬件设计参数
- 在 3D 查看器中核对设计变更与需求验证状态
- 硬件工程项目中结合编码 agent 做设计迭代

## 场景标签

 · 领域:工程/硬件设计工具

## 证据(README 行号)

> L3: **Design hardware with your coding agent and see each change in a live 3D viewer.**
> L7: Ask for a wider tilt range on a camera gimbal. Your agent edits the model, runs Ink checks and explains what it veri
> L35: Miracle Works maintains Ink Build as an independent fork of T3 Code. The source is available under the MIT License.

## 星数曲线

```mermaid
xychart-beta
    title "miracleworksco/ink-build 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-21 3 → 2027-01-01 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `52c178a57326` · [字段定义](../../DATASET.md)*
