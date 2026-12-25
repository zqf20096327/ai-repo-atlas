# rolandbrake/pilang

⭐ 24 · C · MIT · 推送 2026-12-23 · [GitHub](https://github.com/rolandbrake/pilang) · [官网](https://pi-lang.netlify.app/) · 个人维护

**C 实现的轻量脚本语言：面向数值、模拟与可视化实验**

用 C 编写的通用脚本语言，定位为数值计算、模拟、可视化实验与小型交互式程序的探索环境。语言机制包括集合、函数与闭包、类与继承、运算符钩子；内置张量、图像处理、2D 图表、交互式 3D 绘图、绘图与音频模块。运行时静态链接，Windows/Linux x64 提供预编译包，源码经 make release 构建；还支持 WebAssembly 浏览器构建、打包 Windows 应用与生成 .px 字节码项目。macOS 官方构建尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置张量、图像处理、2D/3D 绘图、音频等模块
- 类、闭包与运算符钩子等语言机制
- 静态链接运行时，无 SDL DLL/.so 依赖
- 支持 WebAssembly 浏览器构建与 .px 字节码项目打包

## 适用场景

- 快速做数值计算与模拟实验并直接绘图
- 开发带绘图、输入、音频的小型交互游戏
- 在浏览器中通过 WebAssembly 版运行脚本

## 场景标签

 · 领域:编程语言/数值与可视化工具

## 证据(README 行号)

> L21: first. It is a C-powered scripting language for numerical work, simulations,
> L25: are available as built-in modules. Pilang runs natively on Windows and Linux,
> L267: - `ML/`: numerical and machine-learning experiments written in Pilang.

## 星数曲线

```mermaid
xychart-beta
    title "rolandbrake/pilang 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-26 24 → 2026-12-25 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `1431b8b70a7c` · [字段定义](../../DATASET.md)*
