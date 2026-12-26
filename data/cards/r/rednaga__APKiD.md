# rednaga/APKiD

⭐ 2,661 · YARA · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/rednaga/APKiD) · 组织维护

**识别 APK 构建来源的检测工具：判断打包器/混淆器**

APKiD 分析 Android APK/DEX 文件，识别其编译器、打包器、混淆器及反调试等特征，README 将其定位为 Android 版 PEiD。规则基于 yara-x（Rust）引擎运行，依赖其打过 DEX 补丁的 PyPI 构建 yarax-python-dex，规则编译产物与引擎版本绑定。通过 pip 安装或 Docker 构建运行，提供 CLI 参数控制扫描深度、超时、JSON 输出等。许可证为商业许可与 GPL 双许可。维护者接受通过 GitHub issue 提交新的检测规则。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 识别 APK 的编译器、打包器、混淆器等构建特征
- 基于 yara-x（Rust）引擎及 DEX 补丁构建运行规则
- 支持 pip 安装与 Docker 构建两种运行方式
- 接受社区提交新检测规则与文件哈希

## 适用场景

- 恶意 APK 分析中识别其使用的打包或混淆手段
- 检测 Android 应用是否使用了 AppShielding 或 RASP SDK
- 对未知 APK/DEX 提交新特征规则以扩充检测范围

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L9: APKiD gives you information about how an APK was made. It identifies many compilers, packers, obfuscators, and other
> L84: APKiD uses yara-x (Rust). Stock yara-x
> L43: usage: apkid [-h] [-v] [-t TIMEOUT] [-r] [--scan-depth SCAN_DEPTH]

## 星数曲线

```mermaid
xychart-beta
    title "rednaga/APKiD 星数(近 15 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2642 --> 2662
    line [2643, 2646, 2647, 2648, 2655, 2654, 2656, 2658, 2656, 2659, 2658, 2659, 2660, 2661, 2661]
```

2026-11-27 2,643 → 2026-12-26 2,661（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `d2a02bac977d` · [字段定义](../../DATASET.md)*
