# tsenoner/protspace

⭐ 19 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/tsenoner/protspace) · [官网](https://protspace.app/) · 组织维护

**在浏览器中探索蛋白质语言模型嵌入的可视化工具**

ProtSpace 是一个在浏览器中运行的蛋白质语言模型（pLM）嵌入探索工具：将嵌入投影为交互式二维图，支持叠加生物学注释、以置信度分数向未注释蛋白质迁移标签（EAT）、查看 3D 结构并导出出版级图片。数据以 .parquetbundle 文件形式在客户端处理，文件不上传服务器；FASTA 路径则上传至后端计算浏览器无法完成的嵌入计算。提供在线站点（protspace.app）、Google Colab 笔记本与 pip 安装的 Python 包三种使用方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 嵌入投影为交互式地图，支持注释叠加与 EAT 标签迁移
- .parquetbundle 在浏览器端处理，文件不离开本机
- 支持 ProtT5、ProstT5、Ankh、ESM2、ESM C 等 pLM 嵌入
- 提供 Python CLI（pip install protspace）构建可视化 bundle

## 适用场景

- 在序列相似性之外探索蛋白质间的关系
- 为未注释蛋白质迁移注释标签并查看置信度
- 导出出版级蛋白质空间可视化图片
- 用 Colab 免安装生成嵌入与可视化文件

## 场景标签

 · 领域:生命科学/生物信息学

## 证据(README 行号)

> L12: ProtSpace is a free, in-browser tool for exploring protein language model (pLM) embeddings. Project embeddings into
> L16: **protspace.app**, drag & drop a `.parquetbundle` file to start exploring. Loading, exploring and exporting a bundl
> L27: per-residue embeddings (ProtT5, ProstT5, Ankh, ESM2, ESM C) on a free Colab GPU, for any use:

## 星数曲线

```mermaid
xychart-beta
    title "tsenoner/protspace 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-27 19 → 2026-12-26 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `3aad22b2a693` · [字段定义](../../DATASET.md)*
