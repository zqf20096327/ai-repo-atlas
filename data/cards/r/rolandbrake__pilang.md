# rolandbrake/pilang

⭐ 24 · C · MIT · 推送 2026-12-11 · [GitHub](https://github.com/rolandbrake/pilang) · [官网](https://pi-lang.netlify.app/) · 个人维护

**面向数值实验与可视化的轻量 C 实现脚本语言**

用 C 编写的通用脚本语言，定位为数值计算、模拟、可视化实验与小型交互程序的单一语言环境。内置张量、图像处理、2D 图表、交互式 3D 绘图、绘制与音频模块，语法覆盖集合、函数/闭包、类与继承、运算符钩子。运行时静态链接，无 SDL 动态库依赖；发布 Windows/Linux x64 二进制，提供源码构建包与 WebAssembly 浏览器构建，支持打包 Windows exe 与 .px 字节码项目。macOS 暂无官方构建。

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

- 内置张量、图像处理、2D/3D 绘图、绘制与音频模块
- 静态链接运行时，二进制与构建产物无 SDL 动态库依赖
- 支持 WebAssembly 浏览器构建与 Windows exe 应用打包
- 提供 .px 字节码编译与 fmt/min 等开发者工具

## 适用场景

- 不搭建多包技术栈快速做数值计算与模拟实验
- 将数据和函数画成 2D 图表或交互式 3D 曲面
- 用绘图、输入、图像与音频写小型交互游戏
- 浏览器端通过 WebAssembly 运行语言示例

## 场景标签

 · 领域:编程语言/开发工具

## 证据(README 行号)

> L21: first. It is a C-powered scripting language for numerical work, simulations,
> L108: Pilang includes native SDL-backed drawing and plotting modules for quick visual feedback while experimenting with 

## 星数曲线

```mermaid
xychart-beta
    title "rolandbrake/pilang 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-21"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-22 23 → 2026-12-21 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3e6b24eca710` · [字段定义](../../DATASET.md)*
