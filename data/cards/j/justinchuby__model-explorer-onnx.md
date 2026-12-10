# justinchuby/model-explorer-onnx

⭐ 73 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/justinchuby/model-explorer-onnx) · [官网](http://onnxvis.justinchuby.com/) · 个人维护

**为 ONNX 模型提供 model-explorer 可视化的适配器**

google-ai-edge/model-explorer 的 ONNX 适配器，读取 ONNX 模型并生成可视化图，通过 model-explorer 的扩展机制加载（--extensions=model_explorer_onnx）。Python 适配器要求 Python 3.10+，经 PyPI 安装。仓库另含 web/ 目录下的静态 Web 应用，用 Pyodide 在浏览器内完成 ONNX 转换并渲染，可部署到 GitHub Pages、配置为 PWA 安装为桌面应用，并支持离线缓存资源。还支持加载 PyTorch ONNX 导出器的精度验证节点数据文件进行可视化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- model-explorer 的 ONNX 适配器扩展，pip 安装即用
- Pyodide + 纯 JS 前端的静态 Web 应用，浏览器内完成转换
- 配置为 PWA，可安装为桌面应用并离线使用
- 支持加载 PyTorch dynamo 导出精度验证结果可视化

## 适用场景

- 查看和理解 ONNX 模型的计算图结构
- 在浏览器中无需安装即可检查 ONNX 模型
- 可视化 PyTorch ONNX 导出器的逐节点精度误差

## 场景标签

 · 领域:深度学习/开发工具

## 证据(README 行号)

> L5: ONNX Adapter for google-ai-edge/model-explorer
> L16: pip install --upgrade model-explorer-onnx

## 星数曲线

```mermaid
xychart-beta
    title "justinchuby/model-explorer-onnx 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 72 --> 74
    line [73, 73]
```

2026-11-11 73 → 2026-12-10 73（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `705a3e4d41b6` · [字段定义](../../DATASET.md)*
