# MaliosDark/AetherAV

⭐ 10 · Rust · NOASSERTION · 推送 2026-06-22 · [GitHub](https://github.com/MaliosDark/AetherAV) · [官网](https://aether.aswss.com) · 个人维护

**本地优先的开源杀毒引擎：离线检测多类恶意软件**

用 Rust 编写的开源杀毒引擎，采用 10 层独立检测机制：160 万+ 哈希比对、自维护 YARA-X 规则、9.4 万+ 特征签名、abuse.ch/CIRCL 威胁情报，以及 50M 参数的本地模型 Aegis-50M 在 CPU 上做威胁分类；最严重判定生效。含实时防护（进程哨兵、勒索软件回滚、内存扫描、威胁防火墙、剪贴板劫持防护）、Ed25519 签名的防篡改更新、零遥测。提供 Windows/macOS/Linux 原生安装包，支持可复现构建。处于早期 beta，建议与 Microsoft Defender 并行运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 10 个独立检测引擎分层投票，最严重判定生效
- 50M 参数本地模型 Aegis-50M 在 CPU 上分类威胁，数据不出本机
- Ed25519 离线签名更新与可复现构建的验证路径
- 实时防护：勒索软件快照回滚、无文件代码检测、钱包/凭据诱饵

## 适用场景

- 需要可审计、零遥测的离线杀毒方案
- 在黑盒杀毒软件之外增加一层本地行为检测
- 防范剪贴板加密地址劫持与钱包窃取木马

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L41: |🧠 **On-device AI**|A compact 50M model (**Aegis-50M**) classifies threats on your CPU - no data leaves your machin
> L42: |🧬 **Multi-layer**|10 independent detection engines; beating one isn't enough.|

## 星数曲线

```mermaid
xychart-beta
    title "MaliosDark/AetherAV 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-19"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-14 10 → 2026-12-19 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `a5896492bea6` · [字段定义](../../DATASET.md)*
