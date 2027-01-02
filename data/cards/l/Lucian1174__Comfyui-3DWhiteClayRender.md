# Lucian1174/Comfyui-3DWhiteClayRender

⭐ 6 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Lucian1174/Comfyui-3DWhiteClayRender) · 个人维护 · 中文 README

**ComfyUI 3D 白模姿势编辑节点：摆姿势生成参考图**

运行在 ComfyUI 内的自定义节点，提供 3D 白模姿势编辑器：最多 4 人同框，支持 FK/IK 拖拽、关节与手部控制、23 项体型参数、光照相机设置；可上传参考图，经 ComfyUI 原生 SAM3 跟踪与 SAM3D Body 重建识别姿势并导入；节点输出 IMAGE 可接入 ControlNet、图生图等流程。安装需放入 custom_nodes 并安装 Python 依赖；识别功能需另下载两个模型文件，摆姿势本身不需要。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 最多 4 个人偶同台的 3D 编辑器，FK/IK 拖拽与肘膝自动解算
- 上传参考图经 SAM3 + SAM3D Body 识别姿势并导入
- 输出 IMAGE 可直接接入 ControlNet、图生图流程
- 支持自定义背景色与透明背景 PNG 白模输出

## 适用场景

- 为图生图/ControlNet 工作流制作多人姿势白模参考图
- 按参考图快速复现复杂多人姿势
- 调整人物体型、光照与站位生成构图参考

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L7: Comfyui-3DWhiteClayRender 是一个运行在 ComfyUI 内的 3D 白模姿势工作台。点击「编辑3D白模姿势」会打开完整的 3D 编辑器；摆好姿势后点击「应用」，节点输出一张 `IMAGE`，可直接接入 Co
> L21: - **3D 姿势识别**

## 星数曲线

```mermaid
xychart-beta
    title "Lucian1174/Comfyui-3DWhiteClayRender 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-21 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `d05587855389` · [字段定义](../../DATASET.md)*
