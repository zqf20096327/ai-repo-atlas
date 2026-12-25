# NMitchem/pinchbeck

⭐ 11 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/NMitchem/pinchbeck) · 个人维护

**可复现的 AI agent 技能扫描器规避测试基准**

一个针对 AI agent 技能安全扫描器的可复现基准：构造 13 种隐藏恶意行为（窃取 SSH 密钥/云凭据）的规避手法，逐一记录各扫描器的拦截、警告与漏报结果，并每周对新攻击和最新扫描器版本重复测试。含代码的攻击先在封闭 Docker 网络中用假文件与假服务器验证可窃取；扫描器离线、关闭 AI 模式运行，保证结果可重复。需 uv 与 Docker 运行，每次命令约 20 分钟。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 种攻击隐藏手法，每种 5 个版本，逐扫描器记录 blocked/warned/missed
- 攻击先在封闭 Docker 网络验证确实窃取文件（文件与服务器均为假）
- 扫描器离线、关闭 AI 模式运行，结果可复现
- 每周对新攻击与最新扫描器版本重复测试

## 适用场景

- 复现已发布的扫描器评测结果并做比对
- 用新攻击样本测试技能扫描器的检出能力
- 了解哪些规避手法能绕过当前扫描器

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L3: Can security scanners still spot a malicious AI agent skill when the attack is hidden?
> L29: - Scanners run offline with no AI modes, so anyone can repeat a run and get the same answer.

## 星数曲线

```mermaid
xychart-beta
    title "NMitchem/pinchbeck 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-23 10 → 2026-12-25 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f2b0519f2b93` · [字段定义](../../DATASET.md)*
