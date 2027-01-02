# fabiocolor/experimental-film-restoration-ml

⭐ 14 · Python · 推送 2027-01-01 · [GitHub](https://github.com/fabiocolor/experimental-film-restoration-ml) · [官网](https://fabiocolor.github.io/experimental-film-restoration-ml/) · 个人维护

**面向胶片修复者的 ML 修复研究与工作流文档站**

基于机器学习的实验性胶片修复研究项目，围绕七个方向展开：褪色色彩恢复、时序 CbCr 上色、扩散修复与全重建、黑白胶片上色、扩散放大与划痕修补。核心机制是以参考为依据、只补全缺失部分：提供 Nuke CopyCat 工作流模板、ComfyUI 本地/云端工作流与下载套件，每个示例记录来源、模型与设置。定位为研究状态文档而非成品工具，修复者需人工审核每个生成结果；无单一许可覆盖全部内容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七个研究方向：褪色恢复、参考上色、扩散修复/重建、黑白上色等
- 提供 Nuke CopyCat 工作流模板与 ComfyUI 本地/云端工作流
- 每个示例记录来源、模型与设置，下载套件可复现四个示例
- 五个免费胶片修复工具仓库覆盖抖动/闪烁/灰尘/褪色

## 适用场景

- 修复褪色胶片时用参考图像恢复原色
- 为硝酸片基损伤或缺帧做修复性补全
- 为 1920s 黑白胶片做基于光谱响应的上色研究

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L5: Research on machine learning for film restoration. What survives in the film is treated as evidence and kept. The mo
> L11: 1. **Faded Colour Recovery**: the original colour of faded film, from balanced and unbalanced scans. Examples: *Obs

## 星数曲线

```mermaid
xychart-beta
    title "fabiocolor/experimental-film-restoration-ml 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-02"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-28 14 → 2027-01-02 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `566a401ad6a9` · [字段定义](../../DATASET.md)*
