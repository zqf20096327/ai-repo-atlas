# nialljmiller/SED_Tools

⭐ 25 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/nialljmiller/SED_Tools) · [官网](https://data.nialljmiller.com/sed_tools/) · 个人维护

**为恒星光谱与测光管线统一管理 SED、滤光片与合成星等**

从多个数据档案（SVO、MSG、MAST 及 NJM 镜像）获取恒星模型光谱与测光滤光片曲线，统一单位与探测器约定后计算 AB/Vega 合成星等，并输出 MESA colors 模块可直接读取的配置。命令行 `sed-tools` 与 Python API 两种方式均可使用；可选 `[full]` 安装启用机器学习模块，用于补全波长覆盖不完整的光谱和从 Teff/log g/[M/H] 生成光谱。数据默认存于 `~/.sed_tools/data`，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 SVO/MSG/MAST/NJM 镜像获取光谱网格与滤光片并统一单位
- 计算 AB 与 Vega 星等并输出 SVO 同口径的滤光片参数
- 为 MESA colors 模块打印可直接粘贴的 inlist 绝对路径
- 可选机器学习模块：光谱补全与按恒星参数生成光谱

## 适用场景

- 为测光管线批量将恒星光谱表转换为多波段星等表
- 为 MESA 恒星演化计算准备一致的滤光片与光谱网格数据
- 下载 Gaia 等滤光片并追溯数据来源与引用要求

## 场景标签

 · 领域:天文学/科研数据工具

## 证据(README 行号)

> L87: **Machine learning** (with `sed-tools[full]`)
> L21: pip install sed-tools            # Python 3.10 or newer

## 星数曲线

```mermaid
xychart-beta
    title "nialljmiller/SED_Tools 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-12-04 25 → 2027-01-02 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `ac59a76139d9` · [字段定义](../../DATASET.md)*
