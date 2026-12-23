# tangosdev/sm64ds-decomp

⭐ 296 · C++ · MIT · 推送 2026-12-22 · [GitHub](https://github.com/tangosdev/sm64ds-decomp) · [官网](https://tangos.dev) · 组织维护

**将《超级马里奥64 DS》逆向反编译为 C/C++ 并按字节匹配的社区项目**

从零开始的 Super Mario 64 DS 反编译工程，目标是生成可逐字节匹配原 ROM 的 C/C++ 源码，当前函数匹配率 100%（11,389 个函数，其中 107 个为手写汇编），数据部分 82.7%。仓库提供配套匹配工具与实时进度可视化（GitHub Pages 上的交互式 treemap，可按函数查看名称/地址/状态），并含贡献者匹配计数。要求用户自备卡带 dump，仓库本身不含 ROM 与任天堂资产。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 函数 100% 匹配（11,389/11,389，含 107 个字节级汇编）
- GitHub Pages 交互式进度 treemap，按翻译单元分组
- 自备卡带 dump 运行，仓库不含 ROM 与官方资产
- per-function 贡献者匹配计数（contributions.json）

## 适用场景

- 研读 NDS 游戏的反编译源码与重构结构
- 为反编译项目贡献未匹配函数的分析
- 在自备 ROM 基础上本地构建整个游戏代码

## 场景标签

 · 领域:逆向工程/游戏反编译

## 证据(README 行号)

> L7: A decompilation of Super Mario 64 DS
> L39: This repo contains only original work: the tooling, the hand-written source, and the

## 星数曲线

```mermaid
xychart-beta
    title "tangosdev/sm64ds-decomp 星数(近 16 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-23"]
    y-axis "stars" 263 --> 299
    line [266, 267, 269, 271, 274, 281, 282, 281, 283, 284, 286, 287, 288, 294, 295, 296]
```

2026-11-24 266 → 2026-12-23 296（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `ee53d6fe52a2` · [字段定义](../../DATASET.md)*
