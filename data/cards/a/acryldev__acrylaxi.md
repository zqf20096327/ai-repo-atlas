# acryldev/acrylaxi

⭐ 3 · JavaScript · NOASSERTION · 推送 2026-11-27 · [GitHub](https://github.com/acryldev/acrylaxi) · [官网](https://acryl.dev/acrylaxi) · 组织维护

**给 agent 的 HTML 交互式评审界面：把用户批注反馈回传给 agent**

一个 CLI 工具，将 agent 生成的 HTML 工件在本地浏览器中打开为交互式评审页面：用户可点选元素、选中文字、在白板上绘制、排队布局修复或输入消息，反馈以带 CSS 选择器与锚点的文本 prompt 形式回传给 agent，而非截图。工件在沙箱 iframe 中运行并保留脚本与控件；本地注入的 SDK 处理批注、快照与渲染时布局检查，布局问题按指纹去重并带生命周期状态。面向使用 Claude Code、Codex、OpenCode 等 agent 的开发者，npm 包尚未发布时需从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 反馈以文本 prompt（选择器+锚点+用户原话）回传，token 成本低于截图方式
- 工件在沙箱 iframe 中运行，脚本与交互控件保持可用
- Skill、Session hook、Agent Plugin 三种接入方式，覆盖多类 agent 客户端
- 被动式布局问题检测与生命周期管理（Open/Resolved/Still present 等）

## 适用场景

- 让 agent 生成方案、对比表或图表后，在浏览器里直接圈点并回传修改意见
- 审查 agent 产出的交互式 mockup 而非静态截图
- 多轮迭代中保留滚动位置与未发送批注，续接进行中的评审

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L23: ACRYL AXI closes that loop. Your agent writes one HTML file. `acrylaxi` opens it in your local browser as an intera
> L30: - **Agent-agnostic.** Acrylaxi is an AXI, a CLI any capable agent can run with no setup. Claude Code, Codex, OpenCo
> L35: - It is a CLI any capable agent runs directly. No install is required to try it.

## 星数曲线

```mermaid
xychart-beta
    title "acryldev/acrylaxi 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-17"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-13 3 → 2026-12-17 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `bc4afc1c7420` · [字段定义](../../DATASET.md)*
