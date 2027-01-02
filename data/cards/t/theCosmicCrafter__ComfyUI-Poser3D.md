# theCosmicCrafter/ComfyUI-Poser3D

⭐ 25 · JavaScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/theCosmicCrafter/ComfyUI-Poser3D) · 个人维护

**ComfyUI 内嵌多角色 3D 摆姿编辑器，生成对齐姿态控制图**

以 ComfyUI 自定义节点形式提供的 3D 摆姿编辑器：在浏览器内嵌编辑器中放置 0–4 个内置人偶或导入 GLB/GLTF/FBX/OBJ 模型，调节姿态、朝向、相机后，输出与相机对齐的 OpenPose、深度、法线、遮罩、keypoint 等控制图，供图像生成工作流使用。状态为 beta；后端工作流模板依赖外部模型与第三方 ComfyUI 节点。安装方式为克隆仓库到 custom_nodes 目录并重启 ComfyUI，需支持 V3 节点 API 的 ComfyUI 和支持 WebGL 的浏览器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 输出 OpenPose/深度/法线/遮罩等共享同一相机与尺寸的控制图
- 支持 0–4 个内置人偶及 GLB/GLTF/FBX/OBJ 自定义模型导入
- 确定性解析式两骨 IK 求解，带迭代求解回退
- 工作流状态序列化进 ComfyUI 工作流并可在重载后恢复

## 适用场景

- 为多人物图像生成准备精确的姿态与构图控制图
- 替代从参考图检测姿态的方式，直接在 3D 场景中指定人物数量与位置
- 导入自定义绑定模型并导出姿态 JSON 复用

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: **3D Poser** is a multi-character 3D posing editor embedded directly in ComfyUI. It turns exact 3D scene layout into
> L38: - The native Krea pose-control path uses normal ComfyUI model/memory management and the normal `KSampler` rather th
> L79: - A current ComfyUI build with V3 node API support (`io.ComfyNode` / `comfy_entrypoint`)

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `840f5a1571ae` · [字段定义](../../DATASET.md)*
