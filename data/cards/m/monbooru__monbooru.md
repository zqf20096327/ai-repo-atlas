# monbooru/monbooru

⭐ 206 · Go · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/monbooru/monbooru) · [官网](https://demo.monbooru.com) · 组织维护

**本地自托管的 Danbooru 风格图库，支持手动与 AI 自动打标**

面向个人收藏的本地 booru 图库应用：以 Danbooru 风格标签体系管理图片、视频、动图和漫画压缩包，支持标签合并/别名/含义链、标签来源溯源、SHA-256 去重、文件监视入库、重复图像检测、多图库与导入导出。自动打标通过本地 ONNX 模型（WD14 SwinV2、EVA02、JoyTag 等）完成，可由可选的 monworker 组件在本机或其他机器执行；本体不联网。技术上是单个 Go 二进制加 SQLite，无外部数据库，通过浏览器访问 localhost:8455，官方提示仅供可信局域网使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ONNX 本地自动打标（WD14/EVA02/JoyTag/Camie/PixAI），CPU 或 GPU，支持视频与存档页
- 标签来源溯源：按打标者过滤、映射、拒绝标签
- SHA-256 去重与近似重复检测，带并排审查工具
- 读取 A1111/Forge 与 ComfyUI 的生成元数据（提示词、模型、种子、工作流）

## 适用场景

- 把分散的动漫图片、视频和漫画整理进一个可搜索的本地标签图库
- 用本地模型给收藏自动打标签而无需上传到外部服务
- 从 Hydrus 等 booru 应用迁移或导入现有收藏
- 清理重复图片并管理标签别名与含义关系

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L5: Organize images, videos, animated GIFs and manga archives in one searchable library. Tag media by hand or automatica
> L83: Monbooru is a single self-contained Go binary, web assets embedded, with few dependencies. Each gallery is one SQLi
> L99: - **monworker**: Machine Learning worker; runs the auto-tagging models for monbooru and the models its plugins ask 

## 星数曲线

```mermaid
xychart-beta
    title "monbooru/monbooru 星数(近 23 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 159 --> 210
    line [163, 164, 166, 168, 170, 175, 178, 179, 182, 183, 185, 186, 187, 188, 190, 191, 192, 194, 195, 196, 198, 206, 206]
```

2026-12-02 163 → 2027-01-01 206（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `d4d5e437a1d1` · [字段定义](../../DATASET.md)*
