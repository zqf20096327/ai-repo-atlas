# LLYSH-HANNARI/antigravity-Codex-Claude-effort-slider

⭐ 28 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/LLYSH-HANNARI/antigravity-Codex-Claude-effort-slider) · 个人维护 · 中文 README

**为 Antigravity 桌面端/IDE 增加推理等级滑条的插件**

面向 Antigravity 桌面端与 Antigravity IDE 的第三方界面增强插件，在模型选择菜单底部注入一条推理等级（Low/Medium/High/Extra）滑条，拖拽跨档位边界即时生效，并通过调用底层会话状态接口切换模型配置。支持 Gemini 系列 Codex 风格与 Claude 系列 Claude Code 风格两套皮肤，自动适配亮暗主题，Orchestrator 规划器与主列表模型各自记档，单档位模型自动锁定。提供 PowerShell/curl 一行安装、Windows 图形安装器、离线包与运行期 CDP 热注入四种安装方式，插件托管于原生插件目录并通过 GitHub Release 自动更新。README 含免责声明与光敏性癫痫警告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型选择菜单内嵌推理等级滑条，拖拽跨边界即时切档（调用 setModelConfigByLabelForConversation）
- Gemini（Codex 风格圆点滑条）与 Claude（胶囊点阵滑条）两套皮肤，适配亮暗主题
- Orchestrator 规划器与主列表同名模型独立记忆档位，单档位模型自动锁定
- 托管于原生插件目录，每 12 小时校验 SHA-256 后自动更新，官方更新后自动重新注入

## 适用场景

- 在 Antigravity 中快速切换模型推理档位而无需进入子菜单
- 为不同模型分别记住各自的推理档位偏好
- 不修改磁盘 app.asar 的前提下通过 CDP 热注入试用插件

## 场景标签

 · 领域:开发工具/IDE 插件

## 证据(README 行号)

> L1: # Antigravity Codex&Claude风格推理等级滑条 (`antigravity-codex&Claude-effort-slider`)
> L107: - **拖到哪就切到哪，不用松手**：在模型选择菜单底部加了一条「推理等级」滑条，左右拖过档位边界就会立刻生效，手感跟手且不会在临界点乱跳。拖动滑条或在上方切换模型时，菜单会保持打开，不用反复点开。
> L118: - **`pointermove` 阶段即时切档**：拖拽经过档位边界时，直接调用 Antigravity 底层会话状态接口 `setModelConfigByLabelForConversation`，无需等待 `pointe

## 星数曲线

```mermaid
xychart-beta
    title "LLYSH-HANNARI/antigravity-Codex-Claude-effort-slider 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 20 --> 29
    line [21, 22, 23, 25, 26, 27, 28, 28]
```

2026-12-04 21 → 2027-01-02 28（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `8c8c96257802` · [字段定义](../../DATASET.md)*
