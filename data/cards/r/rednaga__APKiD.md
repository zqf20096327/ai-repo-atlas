# rednaga/APKiD

⭐ 2,664 · YARA · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/rednaga/APKiD) · 组织维护

**识别 APK 编译器/加固/混淆工具的静态分析工具**

APKiD 分析 APK/DEX 文件并识别其制作方式：编译器、加壳器、混淆器、反调试技巧及 AppShielding/RASP SDK 等特征，定位为 Android 版 PEiD。基于 yara-x（Rust）引擎并依赖修补版 yarax-python-dex 以读取 DEX proto 字段，规则经编译后随包分发。通过 pip 安装或 Docker 运行，CLI 支持扫描深度、超时、JSON 输出等参数。未识别的样本可提交 issue 与文件哈希贡献新规则。采用商业+GPL 双许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 识别 APK 的编译器、加壳器、混淆器与异常特征
- 可检测 AppShielding 产品与移动 RASP SDK
- CLI 支持扫描深度/超时/JSON 输出等参数
- 基于 yara-x 编译规则，依赖修补版 yarax-python-dex

## 适用场景

- 恶意样本分析时判断 APK 使用了哪种加固/混淆
- 排查盗版应用的重打包痕迹
- 批量识别移动应用中的 RASP/AppShielding SDK

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L9: APKiD gives you information about how an APK was made. It identifies many compilers, packers, obfuscators, and other
> L61: This tool is available under a dual license: a commercial one suitable for closed source projects and a GPL license

## 星数曲线

```mermaid
xychart-beta
    title "rednaga/APKiD 星数(近 16 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-28", "2027-01-01"]
    y-axis "stars" 2641 --> 2666
    line [2643, 2646, 2647, 2648, 2655, 2654, 2656, 2658, 2656, 2659, 2658, 2659, 2660, 2661, 2662, 2664]
```

2026-12-02 2,643 → 2027-01-01 2,664（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a4a2484d7332` · [字段定义](../../DATASET.md)*
