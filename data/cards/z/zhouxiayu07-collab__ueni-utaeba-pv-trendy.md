# zhouxiayu07-collab/ueni-utaeba-pv-trendy

⭐ 5 · JavaScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/zhouxiayu07-collab/ueni-utaeba-pv-trendy) · 个人维护 · 中文 README

**AI agent 脚本搭建的 AE 歌词 PV 工程技术演示**

一个原生 After Effects 工程文件（203 合成 / 3519 图层 / 284.5 秒的日文歌词 PV），画面素材由 Blender 与 ComfyUI 生成，工程搭建、渲染与质量验证由 AI agent 通过 ExtendScript 与 Python 脚本调用无头 AfterFX.exe、aerender.exe 与 Blender 命令行完成，并用逐帧抽取加逐像素比对判定保真度。仓库提供 .aep 工程与素材快速开始步骤、素材重接脚本、字体清单及 3 个可复用 skill，定位为非商业技术演示，不含歌曲音频与歌词。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI agent 以 ExtendScript/Python 驱动无头 AE 与 Blender 命令行完成工程构建与渲染
- 114 帧逐像素比对验证工程保真度（113 帧完全一致）
- 提供 3 个可复用 skill：jp-ae-pv-director、ae-pv-transition-and-pipeline、ae-manga-collage-pv
- 附 17 天迭代记录、634 条需求原话等文档

## 适用场景

- 在 AE 2024 中打开并研究 AI agent 搭建的大型歌词 PV 工程
- 复用 skills/ 中的 skill 生成歌词 PV 或动漫拼贴 PV
- 参考 ExtendScript + Python 无头构建与逐像素质检流程

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: 画面素材由 Blender 与 ComfyUI 生成。工程搭建、渲染与质量验证均由 AI agent **编写并执行脚本**完成
> L7: `aerender.exe` 与 Blender 命令行，再用逐帧抽取 + 逐像素比对判定结果。方法论沉淀为

## 星数曲线

```mermaid
xychart-beta
    title "zhouxiayu07-collab/ueni-utaeba-pv-trendy 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-17", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-14 3 → 2026-12-26 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `0d0aed05d763` · [字段定义](../../DATASET.md)*
