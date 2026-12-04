# wquguru/rea-anything

⭐ 55 · Go · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/wquguru/rea-anything) · [官网](https://rea.wqu.guru) · 个人维护 · 中文 README

**上传应用的静态逆向分析平台，产出带出处的架构与权限图谱**

面向安全研究与学习者的二进制静态分析在线平台：拖入 APK/IPA/PE/Mach-O/ELF 等文件，在一次性沙箱中调用 Ghidra、JADX 与 DeepSeek 模型生成架构、外联与权限的证据图谱。每条发现标注实证或推断并关联到类、文件、函数。平台侧设计包括：只读不执行、结果默认私有、原始文件到期删除、公开前脱敏、单次与每日费用上限。本地可用 Docker Compose 部署，支持用户自带 ZenMux 密钥。当前开发中，尚未公开部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 APK、IPA、PE、Mach-O、ELF、DEB/RPM、JAR、Electron 等多类格式
- 证据图将每条发现关联到类/文件/函数，实证与推断分开绘制
- 沙箱非 root、只读根文件系统、无网络出口，仅放行静态分析工具
- 支持用户自带密钥（BYOK），密钥加密暂存、用完即焚

## 适用场景

- 分析一个 APK 的整体架构、外联与权限，再决定深挖方向
- 安全研究中快速浏览桌面程序或 Linux 包的结构
- 对比同一应用不同版本间的变更
- 回到 jadx/Ghidra 深挖前先获得带出处的第一遍梳理

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5:  拖入应用，几分钟生成架构、外联与权限图谱。只读分析，不运行。
> L16: 平台在一次性沙箱中使用 rea（Ghidra + JADX）与 DeepSeek 模型对上传文件做**静态分析**，发现实时呈现在图谱上。结果默认私有，可由上传者主动公开分享。仅供学习与安全研究参考。

## 星数曲线

```mermaid
xychart-beta
    title "wquguru/rea-anything 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-04"]
    y-axis "stars" 50 --> 56
    line [51, 55]
```

2026-12-03 51 → 2026-12-04 55（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `8c65fdd1cb33` · [字段定义](../../DATASET.md)*
