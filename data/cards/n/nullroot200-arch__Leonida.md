# nullroot200-arch/Leonida

⭐ 3 · Python · GPL-3.0 · 推送 2026-11-25 · [GitHub](https://github.com/nullroot200-arch/Leonida) · [官网](leonida.now) · 个人维护

**把 Xbox 版 GTA VI 静态重编译到 Windows PC 的移植工具**

针对 Xbox Series 版 Grand Theft Auto VI 的静态重编译移植项目：主机的 x86-64 代码被原生加载运行，主机系统软件被重新实现，预编译的 RDNA2 GPU 程序翻译为 SPIR-V/Vulkan，模型、纹理与音频从用户自己的游戏副本读取。仓库不含游戏本体、密钥或可执行文件，需要用户自备 1.0.2.1 版副本。当前阶段早期，游戏尚未能启动；着色器翻译、资产导出等前置工作已就绪。通过 Build.bat 在用户 PC 上从副本构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 全部 26,503 个 RDNA2 着色器翻译为 SPIR-V 并通过 spirv-val 校验
- 模型（OBJ）、纹理（DDS）、音频（Ogg Opus/WAV）从用户副本导出
- Xbox D3D12 → Vulkan 层与 XDXR BVH4 布局的光追加速结构构建进行中
- 支持 Windows 原生运行时；翻译与测试工具可在 Linux/macOS 构建

## 适用场景

- 用自己的 Xbox Series 游戏副本在 PC 上构建原生移植
- 研究主机 RDNA2 着色器到 Vulkan SPIR-V 的翻译流程
- 在 PC 上提取并查看游戏的模型、纹理与音频资产

## 场景标签

 · 领域:游戏/系统兼容层

## 证据(README 行号)

> L7:  Grand Theft Auto VI (Xbox Series) running natively on Windows, built on your PC from your own copy.
> L18: Leonida is a static recompilation project. The Xbox Series CPU is x86-64 like a PC, so the game's code is loaded
> L33: **Early. The game does not boot yet.** Everything that can be done without the game's executable is in place, so

## 星数曲线

```mermaid
xychart-beta
    title "nullroot200-arch/Leonida 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-07"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-06 3 → 2026-12-07 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `e09222d82016` · [字段定义](../../DATASET.md)*
