# cosimo-curri/pulse-virtual-clothing-shop

⭐ 6 · C# · MIT · 推送 2026-11-25 · [GitHub](https://github.com/cosimo-curri/pulse-virtual-clothing-shop) · 组织维护

**面向服装电商的 Unity 3D 虚拟试衣与数字化学术平台**

由 Politecnico di Bari 学位课程项目演化来的多组件平台：Unity 桌面 3D 商店、Unity Android 服装拍摄应用、React 商户门户、Node.js/Express API、MongoDB 与 Python 回归实验模块。服装数字化不重建网格，而是将拍摄图映射为 UMA 兼容模型上的 UV 纹理，并通过 WebSocket 实时同步目录变更；另含 BodyPix/PoseNet + 回归的体型测量估计与可选动画虚拟助手。PIFuHD 仅在研究讨论中，未实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 拍摄服装图映射为 UMA 兼容模型的 UV 纹理，实时推送目录变更
- BodyPix 分割 + PoseNet 17 关键点 + 回归模型估计身体尺寸
- 反馈数据人工审核后累积纳入后续回归训练
- 可选虚拟助手依赖 Google Gemini API 与 Rhubarb Lip Sync

## 适用场景

- 在 Unity 虚拟商店中用 3D 化身试穿商品
- 商户通过 Web 门户管理服装目录并实时同步到 3D 店
- 用手机拍摄衣物正反面生成可上传的服装纹理
- 从人体图像估计身体尺寸用于试衣

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: **Pulse** is a multi-component academic virtual-clothing-shop platform that connects a Unity 3D store, a Unity Andro
> L5: The project explores a practical alternative to generating a complete garment mesh from photographs: it maps capture
> L97: The backend stores clothing metadata in MongoDB and serves uploaded textures from a local runtime directory. New cl

## 星数曲线

```mermaid
xychart-beta
    title "cosimo-curri/pulse-virtual-clothing-shop 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-09"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-03 6 → 2026-12-09 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `be05d85b2556` · [字段定义](../../DATASET.md)*
