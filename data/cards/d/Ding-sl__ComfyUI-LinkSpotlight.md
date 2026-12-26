# Ding-sl/ComfyUI-LinkSpotlight

⭐ 23 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Ding-sl/ComfyUI-LinkSpotlight) · [官网](https://www.patreon.com/Dingsl) · 个人维护

**给 ComfyUI 用户的连线聚焦插件：一键只显示选中节点相关连线**

纯前端的 ComfyUI 扩展，不添加任何节点与 Python 依赖：通过可重映射快捷键 Alt+H（另有顶栏按钮、右键菜单、命令面板入口）隐藏或调暗与所选节点无关的连线，支持 1–3 跳或全链路深度、上/下游方向限定、悬停跟随模式、连线加粗与金色高亮、可选节点变暗。实现方式为非破坏性包装画布连线渲染路径，随选区实时更新，清空选区自动退出；兼容前端包 1.45–1.61 并支持 Vue nodes，内部 API 变更时会自行禁用而非破坏画布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 快捷键/按钮/右键菜单/命令面板四处入口，快捷键可重映射
- 深度与方向控制：1/2/3 跳或全链路，上游/下游限定，reroute 节点不计跳数
- 隐藏或调暗两种模式，可选连带变暗无关节点与分组
- 非破坏性：不改写工作流，无状态泄漏到序列化 JSON

## 适用场景

- 编辑大型 ComfyUI 工作流时只看选中节点的连线
- 接手不熟悉的工作流时用悬停模式逐节点探索连线关系
- 排查上游/下游依赖链路，追踪数据来源或去向

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L10: Press **Alt+H** (or click the 👁 button in the selection toolbox) and
> L66: Restart ComfyUI (or reload the browser page). No Python dependencies — this
> L144: - Verified against `comfyui-frontend-package` **1.45 – 1.61** (ComfyUI

## 星数曲线

```mermaid
xychart-beta
    title "Ding-sl/ComfyUI-LinkSpotlight 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-25", "2026-12-26"]
    y-axis "stars" 18 --> 24
    line [19, 20, 21, 22, 23, 23]
```

2026-11-27 19 → 2026-12-26 23（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `84a747291139` · [字段定义](../../DATASET.md)*
