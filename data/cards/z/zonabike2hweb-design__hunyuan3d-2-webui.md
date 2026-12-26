# zonabike2hweb-design/hunyuan3d-2-webui

⭐ 81 · HTML · 推送 2026-12-25 · [GitHub](https://github.com/zonabike2hweb-design/hunyuan3d-2-webui) · 个人维护

**浏览器界面的 Hunyuan3D 2 图生 3D 资产工具**

面向 Windows 桌面的 Hunyuan3D 2 网页界面：上传参考图后先生成基础几何网格，再合成表面纹理，两阶段流水线可在生成的网格或既有手工网格上单独执行贴图阶段。提供标准、mini、multiview 三种形状模型变体切换，浏览器内渲染预览并可导出网格与纹理文件。要求 Windows 10/11 x64 与联网获取应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 上传参考图生成几何网格（image-driven shape generation）
- 两阶段流水线：几何生成后可选执行纹理合成
- 标准/mini/multiview 三种形状模型变体可选
- 浏览器内渲染预览并导出网格与纹理文件

## 适用场景

- 从一张参考图快速得到带纹理的 3D 模型
- 给已有手工建模的网格补充高分辨率贴图
- 导出网格与纹理文件用于后续 3D 工作流

## 场景标签

 · 领域:3D 内容生成

## 证据(README 行号)

> L15: To create a textured 3D mesh, upload a reference image and let Hunyuan3D 2 WebUI generate a bare shape before synth
> L19: - **Image-Driven Shape Generation** — Upload a reference image and create a bare mesh whose geometry follows the im

## 星数曲线

```mermaid
xychart-beta
    title "zonabike2hweb-design/hunyuan3d-2-webui 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-25", "2026-12-26"]
    y-axis "stars" 79 --> 82
    line [80, 81, 81]
```

2026-12-10 80 → 2026-12-26 81（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `22adfb4338f2` · [字段定义](../../DATASET.md)*
