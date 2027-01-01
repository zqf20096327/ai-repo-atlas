# messaoud-pgr/ai-voice-changer-latest

⭐ 54 · MIT · 推送 2026-12-31 · [GitHub](https://github.com/messaoud-pgr/ai-voice-changer-latest) · 个人维护

**Windows 便携版 AI 变声工具包，本地配置与实时语音管线**

面向 Windows x64 的便携式音频工具包：ZIP 解压即用、免安装器、不写入系统目录，配置档案存放在可执行文件旁实现多副本隔离，各副本可保留独立预设。支持热重载配置、轮转日志、缓存路径环境变量重定向、extensions 目录插件模块，以及可选 GPU 后端（缺驱动时软失败回退 CPU）。核心构建无需账户，崩溃转储与诊断导出留在本地。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 便携 x64 ZIP 包，无安装器，配置与二进制同目录隔离
- 可选 GPU 后端由 profile 标志选择，缺驱动时回退 CPU
- extensions 目录插件机制，仅从激活 profile 启用
- SHA-256 校验随发布资产公布，支持多版本文件夹并存回滚

## 适用场景

- 在 Windows 上免安装使用 AI 变声工具
- 多版本并存测试并快速回滚到旧版文件夹
- 无 GPU 环境下以 CPU 路径运行语音管线

## 场景标签

 · 领域:音频/语音工具

## 证据(README 行号)

> L7: > 📁 **Portable Windows build** for clean installs, local profiles and side-by-side version folders.
> L27: |GPU optional backends|Supported|Profile flag|

## 星数曲线

```mermaid
xychart-beta
    title "messaoud-pgr/ai-voice-changer-latest 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 53 --> 55
    line [54, 54]
```

2026-12-31 54 → 2027-01-01 54（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `8d8a1e79c1e8` · [字段定义](../../DATASET.md)*
