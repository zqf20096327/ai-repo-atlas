# LLYSH-HANNARI/antigravity-Codex-Claude-effort-slider

⭐ 26 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/LLYSH-HANNARI/antigravity-Codex-Claude-effort-slider) · 个人维护 · 中文 README

**给 Antigravity 桌面端/IDE 加 Codex&Claude 风格推理等级滑条的插件**

面向 Antigravity 桌面端与 IDE 的第三方注入式插件：在模型选择菜单底部加入「推理等级」滑条，拖拽经过 Low/Medium/High 边界即时切换模型配置档位，并按所选模型切换 Codex 风格圆点或 Claude Code 风格胶囊滑条皮肤。安装方式覆盖 PowerShell/curl 在线脚本、Windows 图形安装器、离线压缩包与运行期 CDP 热注入，支持每 12 小时校验 SHA-256 后自动更新。兼容桌面端 2.41.1（向下 2.32.1+）与 IDE 2.9.0，适配 Orchestrator 规划器与单档位锁定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拖拽跨档位边界即时生效，无需松手（调用 setModelConfigByLabelForConversation）
- Gemini/Claude 两套皮肤与动效，自动适配亮暗主题
- 四种安装途径含运行期 CDP 热注入，不修改磁盘 app.asar
- Orchestrator 规划器与同名模型各自独立记忆档位

## 适用场景

- 在 Antigravity 中快速切换模型的推理档位
- 为模型选择菜单添加可视化推理等级控制
- 开发调试时不改本地文件进行运行期注入体验

## 场景标签

 · 领域:开发工具/AI IDE 插件

## 证据(README 行号)

> L54: > - **一次安装，自动更新**：插件主体托管于原生插件目录，Desktop 与 IDE 仅注入轻量**外置动态加载器**。客户端启动时每 12 小时静默检查 GitHub Release，校验 SHA-256 后自动落盘更新，
> L95: - **拖到哪就切到哪，不用松手**：在模型选择菜单底部加了一条「推理等级」滑条，左右拖过档位边界就会立刻生效，手感跟手且不会在临界点乱跳。拖动滑条或在上方切换模型时，菜单会保持打开，不用反复点开。
> L106: - **`pointermove` 阶段即时切档**：拖拽经过档位边界时，直接调用 Antigravity 底层会话状态接口 `setModelConfigByLabelForConversation`，无需等待 `pointe

## 星数曲线

```mermaid
xychart-beta
    title "LLYSH-HANNARI/antigravity-Codex-Claude-effort-slider 星数(近 13 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24"]
    y-axis "stars" 10 --> 27
    line [11, 12, 13, 14, 15, 16, 17, 21, 22, 23, 25, 26, 26]
```

2026-11-25 11 → 2026-12-24 26（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3a48e02a455c` · [字段定义](../../DATASET.md)*
