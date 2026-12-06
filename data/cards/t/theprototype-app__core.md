# theprototype-app/core

⭐ 39 · JavaScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/theprototype-app/core) · [官网](https://theprototype.app) · 组织维护

**浏览器内多人协作 3D 原型编辑器，P2P 无后端**

运行于浏览器的协作 3D 编辑器：放置基础体或导入 glTF/OBJ/FBX 等模型，用节点图驱动事件、物理与音效，配合 Rapier 物理与 WebXR VR 编辑；场景通过 WebRTC（peerjs mesh）在浏览器间直接同步，加入需逐次批准。服务器仅承担信令、TURN 中继、可选账号与云保存（PocketBase）、资源分发等浏览器无法独立完成的工作，引擎可自托管并指向自己的信令服务器。AI 场景助手与 text-to-3D 为可选功能，需用户自行配置端点与密钥。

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

- P2P 实时协作：对象、材质、节点图、物理、语音全量同步
- WebXR VR 编辑支持手部/控制器，含激光键盘与头显内网格编辑
- 节点图 flow 编辑器驱动事件、物理、声音与脚本
- 可选 AI 场景助手与 ComfyUI/TRELLIS、Meshy text-to-3D 导入

## 适用场景

- 与伙伴通过 peer ID 实时共同编辑同一 3D 场景
- 在 VR 中以第一人称构建并预览 3D 原型
- 自托管信令与资源服务搭建私有协作环境
- 通过提示词生成 3D 资产并直接导入场景

## 场景标签

 · 领域:3D 工具/原型设计

## 证据(README 行号)

> L19: A collaborative 3D editor that runs entirely in the browser. Drop in primitives or your
> L68: **AI, if you want it 🤖**
> L88: **Just use it:** open theprototype.app. Nothing to install, no

## 星数曲线

```mermaid
xychart-beta
    title "theprototype-app/core 星数(近 6 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-11", "2026-11-14", "2026-11-20", "2026-12-06"]
    y-axis "stars" 33 --> 40
    line [34, 36, 37, 38, 39, 39]
```

2026-11-06 34 → 2026-12-06 39（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `74b92b185d52` · [字段定义](../../DATASET.md)*
