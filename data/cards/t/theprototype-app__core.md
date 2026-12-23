# theprototype-app/core

⭐ 39 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/theprototype-app/core) · [官网](https://theprototype.app) · 个人维护

**浏览器内协作 P2P 3D 原型编辑器，可选 AI 场景助手**

完全运行在浏览器中的协作 3D 编辑器：放置基础体或导入模型，通过节点图接线行为，开启 Rapier 物理，并以 WebXR 在 VR 中编辑和漫游。会话经 WebRTC（peerjs mesh）点对点同步对象、节点图、语音与光标，无账号即可使用；信令/TURN、账户云存档与社区页面等浏览器无法独立完成的部分由可选服务端承担，引擎本身可自托管。AI 为可选功能：场景助手按提示生成与移动物体，支持 ComfyUI/TRELLIS、Meshy 文生 3D 及 MCP 客户端 agent 加入会话，需自行配置端点与密钥。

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

- P2P 会话实时协作：对象、材质、节点图、物理、语音全量复制，每次加入需审批
- 完整 WebXR 编辑（手柄/手势），非仅查看模式
- 节点编辑器驱动事件、物理、声音与脚本，Rapier 物理仿真
- 可选 AI：提示词建场景、ComfyUI/TRELLIS/Meshy 文生 3D、MCP agent 入会协作

## 适用场景

- 与同事实时协作搭建并演示 3D 原型场景
- 在 VR 头显中以手势/手柄直接编辑场景
- 通过提示词或文生 3D 快速填充场景物体
- 自托管引擎并指向自己的信令服务器

## 场景标签

 · 领域:3D 设计/浏览器协作工具

## 证据(README 行号)

> L3: **Build 3D prototypes in your browser, alone or together.**
> L19: A collaborative 3D editor that runs entirely in the browser. Drop in primitives or your
> L68: **AI, if you want it 🤖**

## 星数曲线

```mermaid
xychart-beta
    title "theprototype-app/core 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 38 --> 40
    line [39, 39]
```

2026-11-24 39 → 2026-12-23 39（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4d02d00c3a9a` · [字段定义](../../DATASET.md)*
