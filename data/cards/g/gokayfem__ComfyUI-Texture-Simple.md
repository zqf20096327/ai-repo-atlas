# gokayfem/ComfyUI-Texture-Simple

⭐ 61 · JavaScript · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/gokayfem/ComfyUI-Texture-Simple) · 个人维护

**ComfyUI 节点集：从图像生成 PBR 贴图并实时预览材质**

一组 ComfyUI 自定义节点，组成离线的 PBR 贴图制作与材质验证流程：从普通图像或高度图生成法线贴图与 AO 贴图、无缝化处理（附 2×2 平铺证明与接缝报告）、通道打包/提取、按角色进行范围/裁剪/接缝/法线质量检查，并在 WebGL 3D 查看器中实时预览，支持加载本地 GLB/OBJ 与导出 GLB/GLTF/OBJ。计算节点用 NumPy/Pillow 在 CPU 运行，预览依赖浏览器 WebGL。通过 ComfyUI Manager 或 git clone 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 法线/AO 贴图生成、无缝化、通道打包与分析的节点化流程
- Texture Viewer Pro 支持 GLB/OBJ 加载、多贴图输入与色调映射控制
- 本地固定 Three.js 资源，无运行时 CDN 或遥测
- CPU 与多厂商 GPU 环境均可运行，Linux/Windows/macOS CI 测试

## 适用场景

- 为游戏/3D 引擎制作可平铺的 PBR 贴图集
- 在 ComfyUI 图中直接预览材质球效果
- 检查贴图的裁剪、接缝与法线质量
- 打包 ORM 通道供 glTF 引擎使用

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: A complete offline PBR texture-authoring and live material-validation toolkit for ComfyUI. It turns ordinary images 
> L40: Restart ComfyUI. The nodes are under `visualization/3D` and `texture/PBR`.

## 星数曲线

```mermaid
xychart-beta
    title "gokayfem/ComfyUI-Texture-Simple 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 60 --> 62
    line [61, 61]
```

2026-12-02 61 → 2027-01-01 61（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `86b3e04b4b6f` · [字段定义](../../DATASET.md)*
