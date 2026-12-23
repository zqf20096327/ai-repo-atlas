# YanWenKun/ComfyUI-WinPortable-XPU

⭐ 128 · Python · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/YanWenKun/ComfyUI-WinPortable-XPU) · 个人维护 · 中文 README

**英特尔显卡用户的 ComfyUI Windows 免安装整合包**

基于 ComfyUI-Windows-Portable 派生的 Intel GPU（XPU）独立整合包：预配置 200+ 兼容 Python 依赖（含需编译的 insightface、dlib），预装 40+ 常用自定义节点及部分模型文件，用户自备 SD 模型放入 checkpoints 目录后运行 bat 启动脚本，通过浏览器访问本地服务。列出支持的 Arc/Panther Lake/Lunar Lake 等代际具体型号，提供 GitHub CI/CD 自构建方案与外部模型目录、刷新式升级等配置说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免安装解压即用，预配置含需编译依赖在内的 200+ Python 包
- 预装 40+ 自定义节点（Manager、ControlNet、Impact Pack、视频类等）
- 支持 Arc、Panther Lake、Lunar Lake、Arrow Lake、Meteor Lake 等具体型号清单
- 提供 fork 仓库后经 GitHub CI/CD 自行构建整包的流程

## 适用场景

- 在 Arc B580 等 Intel 显卡上本地运行 ComfyUI 出图
- 避免手动配置 XPU 版 PyTorch 与节点依赖
- 多实例共享一套外部模型文件目录

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L4: # ComfyUI Windows Portable Package for Intel GPU|XPU
> L43: * Only a few functional models are pre-installed. Users please prepare SD models of your favorite.
> L82: . Run `RUN_Launcher.bat` to start.

## 星数曲线

```mermaid
xychart-beta
    title "YanWenKun/ComfyUI-WinPortable-XPU 星数(近 9 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-23"]
    y-axis "stars" 122 --> 130
    line [124, 123, 124, 125, 126, 128, 129, 128, 128]
```

2026-11-24 124 → 2026-12-23 128（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `08c339ca10d6` · [字段定义](../../DATASET.md)*
