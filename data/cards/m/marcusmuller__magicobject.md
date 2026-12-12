# marcusmuller/magicobject

⭐ 7 · C++ · GPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/marcusmuller/magicobject) · 个人维护

**面向建筑师的 3D 模型整理工具：优化网格、UV、2D 符号并打包 Archicad 库**

Windows x64 桌面应用，用于把 3D 模型整理为建筑库可用的对象：并排对比原始与优化网格、调整尺寸/单位/原点/枢轴、用 UV Checker 审查贴图投影、创建平面/立面/等轴测 2D 符号并导出 DXF、批处理并生成含产品图的 GSM/LCF 库文件。可选接入本地 Ollama 模型建议符号命名与映射改进，应用前需人工确认。核心支持 FBX/GLB/OBJ/STL/DAE 导入，GSM/LCF 依赖 Graphisoft 本地转换器，BLEND 需 Blender，RFA 需 Revit 2026。发布于 2026 年 12 月（beta），安装包通过 GitHub Releases 分发，自有代码 GPL-3.0-only。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 并排对比网格并提供 Clay/线框/X 光材质查看
- 创建 4 类视图 2D 符号并导出含符号的 DXF
- 批处理并生成带作者与产品图的 GSM/LCF 库文件
- 可选本地 Ollama 模型建议符号改进，应用前人工确认

## 适用场景

- 为 Archicad 建筑库准备和整理 3D 对象
- 生成项目文档用的 DXF 2D 符号图
- 把其他工具里的几何体重用于建筑库

## 场景标签

 · 领域:建筑/BIM 工具

## 证据(README 行号)

> L19: - Usar um modelo local no Ollama para sugerir melhorias de simbologia, nomes e mapeamento, com revisão antes de apl
> L47: O núcleo roda em Windows x64 e importa FBX, GLB/glTF, OBJ, STL e DAE sem instalar outros editores 3D. GSM/LCF usam 

## 星数曲线

```mermaid
xychart-beta
    title "marcusmuller/magicobject 星数(近 6 点)"
    x-axis ["2026-11-29", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 8
    line [3, 4, 5, 6, 7, 7]
```

2026-11-29 3 → 2026-12-12 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `db3407b5b6d8` · [字段定义](../../DATASET.md)*
