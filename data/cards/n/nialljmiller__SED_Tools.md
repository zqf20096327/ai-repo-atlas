# nialljmiller/SED_Tools

⭐ 25 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/nialljmiller/SED_Tools) · [官网](https://data.nialljmiller.com/sed_tools/) · 个人维护

**天体物理研究者：统一获取恒星光谱并计算合成测光**

从主要存档（SVO、MSG、MAST、NJM 镜像）获取恒星模型光谱与测光滤光片曲线，统一单位与探测器约定后计算 AB/Vega 合成测光，并以 MESA colors 模块可读取的形式输出。支持命令行 sed-tools 与 Python API 两种方式，可按 Teff/log g/[M/H]/波长范围部分下载光谱网格，记录数据出处与引用信息。可选 [full] 安装加入机器学习工具（补全不完整波长覆盖、由恒星参数生成光谱）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一单位与探测器约定，输出可直接粘贴进 MESA &colors inlist 的路径行
- 光谱网格支持整体或按参数范围部分下载，可重建、合并、加密与插值
- 滤光片区分光子/能量计数探测器，光学与 QE 分开保存按需相乘
- 可选机器学习扩展：补全波长覆盖、由 Teff/log g/[M/H] 生成光谱

## 适用场景

- 为 MESA 恒星演化计算准备一致的滤光片与光谱网格数据
- 从一条星表批量生成一表多波段星等
- 查询 Gaia 等滤光片属性及其出处引用信息

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L11: SED_Tools fetches stellar model spectra, i.e. spectral energy distributions
> L87: **Machine learning** (with `sed-tools[full]`)
> L123: - AI assistants: the Claude skill, `AGENTS.md`, `CLAUDE.md` and `llms.txt`

## 星数曲线

```mermaid
xychart-beta
    title "nialljmiller/SED_Tools 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-04", "2026-12-23"]
    y-axis "stars" 24 --> 29
    line [28, 25, 25]
```

2026-11-24 28 → 2026-12-23 25（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2cee34c8260a` · [字段定义](../../DATASET.md)*
