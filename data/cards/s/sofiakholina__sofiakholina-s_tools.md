# sofiakholina/sofiakholina-s_tools

⭐ 4 · Python · GPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/sofiakholina/sofiakholina-s_tools) · [官网](https://sofiakholina.taplink.ws/) · 个人维护

**ComfyUI 的 3D 模型加载/保存/纹理烘焙自定义节点集**

一组 ComfyUI 自定义节点，覆盖 3D 模型的读写与预览：Save 3D 节点将模型导出为 FBX/OBJ/GLB 并保留真实尺寸与纹理；Path to a 3D model 支持 OBJ/FBX/GLB/PLY/STL 的拖拽加载与 UV 重展平；UltraTex Bake 6/10 按 6 或 10 个视图烘焙纹理；另有 Clay 灰模预览与分割部件保存节点。文本节点需 ComfyUI 0.47.1+ 并依赖 ComfyUI-UltraTex 及 trimesh、moderngl、xatlas、scipy 库，旧 GGUF 节点保留以兼容旧工作流。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Save 3D 导出 FBX/OBJ/GLB，保留真实尺寸与纹理，GLB 内嵌纹理
- 支持 OBJ/FBX/GLB/PLY/STL 文件路径或拖拽加载，可选新建或保留 UV
- UltraTex Bake 6/10 按 6 或 10 个视图烘焙纹理
- 通过 sofiakholina-3D-Generation 与 3D-Texturing 仓库的安装器自动安装

## 适用场景

- 在 ComfyUI 工作流中将生成的 3D 模型导出为带纹理的 FBX/OBJ/GLB
- 把自己的 3D 模型按 1–4 张参考图做纹理生成与烘焙
- 在节点图中预览无纹理的灰模（Clay）并重展平 UV

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L8: - sofiakholina-3D-Texturing — текстурирование своей 3D-модели по 1–4 референсам в ComfyUI.
> L18: |**UltraTex Bake 6/10**|Запекание текстуры по 6 или 10 видам.|
> L20: |**UltraTex — matched native conditioning** / **UltraTex — native Euler / UNO / atlas noise**|Служебные ноды подгот

## 星数曲线

```mermaid
xychart-beta
    title "sofiakholina/sofiakholina-s_tools 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-12"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-05 3 → 2026-12-12 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `c3214ad730de` · [字段定义](../../DATASET.md)*
