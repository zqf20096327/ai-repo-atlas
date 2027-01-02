# theCosmicCrafter/ComfyUI-Poser3D

⭐ 29 · JavaScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/theCosmicCrafter/ComfyUI-Poser3D) · 个人维护

**ComfyUI 内嵌多角色 3D 摆姿势编辑器，生成对齐控制图**

以 ComfyUI 自定义节点形式提供的 3D 摆姿势编辑器：在浏览器内对 0-4 个内置人偶或导入的 GLB/GLTF/FBX/OBJ 模型进行多角色摆位、朝向与光照控制，输出与相机对齐的 OpenPose、深度、法线、遮罩、色彩 ID、关键点等控制图，供图像生成工作流使用。零 ML 预处理器直接由 3D 几何生成控制图，不依赖姿态检测器反向推断关节。支持工作流持久化、模板画廊与弹出全屏窗口。安装方式为克隆仓库到 ComfyUI 的 custom_nodes 目录后重启。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多角色 3D 场景编辑，输出相机对齐的 OpenPose/深度/法线/遮罩等控制图
- 零 ML 控制预处理器，由 3D 几何精确生成控制图而非检测器推断
- 支持内置人偶与 GLB/GLTF/FBX/OBJ 模型导入、手型预设、照片转姿势
- 工作室光照与投影控制、多角色摆位预设、动画片段剪辑

## 适用场景

- 为多角色图像生成准备精确的姿势控制图
- 控制生成图中人物的站位、朝向与光照方向
- 编辑可保存复用的 3D 场景并持久化为 ComfyUI 工作流

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: **3D Poser** is a multi-character 3D posing editor embedded directly in ComfyUI. It turns exact 3D scene layout into
> L104: Restart ComfyUI. No separate Python package install is normally required because ComfyUI already provides Python, 
> L108: - A current ComfyUI build with V3 node API support (`io.ComfyNode` / `comfy_entrypoint`)

## 星数曲线

```mermaid
xychart-beta
    title "theCosmicCrafter/ComfyUI-Poser3D 星数(近 9 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 26
    line [12, 19, 20, 21, 22, 23, 24, 25, 25]
```

2026-12-20 12 → 2027-01-02 25（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `0eca583f0253` · [字段定义](../../DATASET.md)*
