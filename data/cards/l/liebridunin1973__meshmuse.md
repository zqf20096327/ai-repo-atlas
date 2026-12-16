# liebridunin1973/meshmuse

⭐ 1,458 · MIT · 推送 2026-12-10 · [GitHub](https://github.com/liebridunin1973/meshmuse) · 组织维护

**Blender 内置 AI 助手与 MCP 桥：对话驱动建模布光**

运行在 Blender 4.2+ 内的插件，用户用自然语言描述需求，接入的本地或云端模型逐步执行真实 Blender 操作：创建网格、编辑变换、调材质、布置灯光，并拍视口快照核对。每次改动前保存 checkpoint，改动进入撤销历史；内置 MCP 服务器允许桌面聊天应用或代码编辑器 Agent 连接同一场景，配合按工具组的权限控制与活动日志。发布包面向 Windows x64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言生成计划并逐组执行 Blender 对象/材质/灯光操作，改动可撤销
- 内置 MCP 服务器，外部 AI 客户端可连接并操作当前场景
- 按工具组的权限控制（允许/每次询问/关闭）与 checkpoint、Review 模式
- 支持本地模型服务器或云 provider 的连接配置，一键切换

## 适用场景

- 快速搭建房间/产品镜头等场景再手动精修
- 游戏关卡 greybox 布局、道具与灯光预览
- 让外部 AI 客户端通过 MCP 查询和修改 Blender 场景
- Blender 新手描述想要的效果让助手代为操作

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  An AI assistant and MCP bridge that lives inside Blender.
> L6: Describe what you want in plain words, and a local or cloud model builds the objects, materials and lights for you, 
> L43: Meshmuse also runs a small **MCP server** (Model Context Protocol) inside Blender. That means other AI tools you al

## 星数曲线

```mermaid
xychart-beta
    title "liebridunin1973/meshmuse 星数(近 7 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 389 --> 1555
    line [486, 1419, 1429, 1435, 1438, 1448, 1458]
```

2026-12-09 486 → 2026-12-16 1,458（+972）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `6b2f3e8180e2` · [字段定义](../../DATASET.md)*
