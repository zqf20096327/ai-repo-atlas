# SeojunRoth/facefusion-3-1-studio-x64

⭐ 199 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/SeojunRoth/facefusion-3-1-studio-x64) · 个人维护

**FaceFusion 3.1 的 Windows x64 便携分发与安装包**

该仓库提供 FaceFusion 3.1 Studio（v2.2.4）的 Windows 10/11 x64 独立发行版，含安装引导器与离线 zip 压缩包两种获取方式；内置 Visual C++ 2022 运行库实现开箱启动，配置与缓存集中在本地 settings/runtime.json 管理，声明无后台服务与遥测。README 未描述 FaceFusion 本身的模型功能细节，仅聚焦分发形态与安装步骤，并附多语言搜索关键词索引。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Windows 10 (22H2)/11 x64 独立打包与便携工作区
- 内置 Visual C++ 2022 运行库，开箱启动
- 安装引导器单行命令或离线 .zip 两种分发方式
- 本地 profile 管理，配置集中在 settings/runtime.json

## 适用场景

- 在 Windows 10/11 x64 上本地安装运行 FaceFusion 3.1
- 需要免安装便携版、配置集中在本地目录
- 离线获取压缩包进行部署

## 场景标签

 · 领域:桌面工具/AI 应用分发

## 证据(README 行号)

> L11: **FaceFusion 3.1 Studio** is a standalone 64-bit desktop utility and portable workspace distribution for Windows 10
> L29: |**Runtime**|Visual C++ 2022 (`vcruntime140.dll` included)|
> L36:  - **Package Bootstrapper**: Copy the one-line Windows package command on the release page.

## 星数曲线

```mermaid
xychart-beta
    title "SeojunRoth/facefusion-3-1-studio-x64 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 198 --> 212
    line [211, 199]
```

2026-12-02 211 → 2026-12-03 199（-12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `1c87faa0e5fb` · [字段定义](../../DATASET.md)*
