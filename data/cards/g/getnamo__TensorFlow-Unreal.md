# getnamo/TensorFlow-Unreal

⭐ 1,220 · C++ · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/getnamo/TensorFlow-Unreal) · 个人维护

**让 Unreal Engine 开发者从蓝图/C++ 运行和训练 TensorFlow/Keras 模型**

面向 Unreal Engine 5.9 的插件，把 TensorFlow 与 Keras 接入蓝图和 C++：模型在 Python 中编写，插件在嵌入的解释器（每项目虚拟环境，基于 PythonCLI/CLISystem）中运行脚本、执行训练、接收输入/渲染目标/音频并回传结果与事件。2.0 架构中 Python 在进程外运行，TensorFlow 崩溃不影响编辑器，GIL 不占用游戏线程，1.x 的 TFPluginAPI 脚本保持兼容。提供 Blueprint 组件（训练控制、张量/纹理/渲染目标输入、异步节点）、渲染目标/音频/游戏数据流以及打包支持（Win64/Linux）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TFPluginAPI Python API：训练/停止、保存/加载模型、自定义函数调用与事件回调
- 蓝图组件支持纹理、渲染目标、张量与 JSON 输入，含异步节点
- 三种环境 profile：CPU、Linux CUDA、Windows 上 Keras 3 + PyTorch 后端
- 打包时按目标平台安装对应 wheel，或改为首次运行时安装

## 适用场景

- 在 Unreal 项目中用蓝图调用 Python 编写的模型并读取预测结果
- 训练并保存 Keras 模型（如内置 MNIST 示例）用于游戏内分类
- 把渲染目标画面流式送入模型做逐帧推理
- 将带 TensorFlow 的项目打包为 Win64/Linux 游戏

## 场景标签

 · 领域:游戏引擎/机器学习集成

## 证据(README 行号)

> L8: TensorFlow and Keras for Unreal Engine 5.9, from Blueprints and C++. You write the model in Python. The plugin runs 

## 星数曲线

```mermaid
xychart-beta
    title "getnamo/TensorFlow-Unreal 星数(近 7 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-11-21", "2026-11-23", "2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1219 --> 1226
    line [1224, 1225, 1224, 1223, 1221, 1220, 1220]
```

2026-11-17 1,224 → 2026-12-16 1,220（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `7a2fa2670a44` · [字段定义](../../DATASET.md)*
