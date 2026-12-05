# samdev5338/chipformer

⭐ 10 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/samdev5338/chipformer) · [官网](https://samdev5338.github.io) · 个人维护

**面向普通玩家：在 Windows 上用 transformer 实时运行 Tetris 等 CHIP-8 游戏**

面向终端用户的 Windows 应用，用 transformer 模拟 CHIP-8 计算机：不执行传统模拟器指令，而是逐 token 预测每次内存写入，让整台计算机在神经网络内运行，支持 Tetris、Pong 等 CHIP-8 游戏。定位为探索神经网络模拟计算机的研究项目，同时是可直接下载即玩的复古游戏工具。以独立 Windows 可执行文件从 GitHub Releases 提供，无需安装 Python/Rust/PyTorch 等工具、无额外依赖、无需编译配置；键盘映射 CHIP-8 十六进制键位；技术栈为 Rust + WebAssembly + PyTorch。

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

- transformer 逐 token 预测内存写入，整台 CHIP-8 在神经网络内运行，无传统模拟器
- 独立 Windows 可执行文件，无需安装额外软件、无需编译与配置
- 键盘映射 CHIP-8 十六进制键位，支持 Tetris、Pong 等 CHIP-8 游戏
- 技术栈为 Rust + WebAssembly，机器学习部分使用 PyTorch

## 适用场景

- 在 Windows 上下载即玩 Tetris、Pong 等 CHIP-8 复古游戏
- 体验一台由神经网络逐 token 模拟运行的计算机
- 作为 transformer 模拟计算能力的研究演示案例

## 场景标签

 · 领域:游戏/AI 研究

## 证据(README 行号)

> L9: chipformer is an end-user application that lets you run classic CHIP-8 games on Windows. It is a transformer that wo
> L15: What makes chipformer special is that it does not use a traditional emulator. Instead, it predicts what the compute
> L66: A traditional emulator is a program that pretends to be another computer. It reads the game's instructions and exec

## 星数曲线

```mermaid
xychart-beta
    title "samdev5338/chipformer 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-05"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-03 10 → 2026-12-05 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `a6656c2f5008` · [字段定义](../../DATASET.md)*
