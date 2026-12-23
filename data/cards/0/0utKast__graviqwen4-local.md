# 0utKast/graviqwen4-local

⭐ 4 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/0utKast/graviqwen4-local) · [官网](https://videotutoriales.com/) · 个人维护

**Windows 11 本地离线编码 Agent：Qwen4 MoE 驱动，可撤销 diff**

基于 llama.cpp CUDA 运行 Qwen4-35B-A3B（35B 总参/约 3B 激活）的本地多模态编码 Agent 环境，后端 FastAPI + WebSocket，前端 React + TypeScript。提供 Plan/Ejecutar 双模式、Revisar/Auto 变更策略、PowerShell 命令逐条审批、可回滚的统一 diff、图像/短视频输入、VRAM/RAM/tokens/s 实时遥测面板。脚本自动下载 ripgrep、llama.cpp 与 GGUF 权重，一键三终端启动；附不同 VRAM 档位的配置表与基准结果。仅支持 Windows 11，模型量化后约需 8-16 GB VRAM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地运行 Qwen4-35B-A3B GGUF，无按 token 成本
- PowerShell 命令审批与一键回滚的可撤销 diff
- 支持截图与短视频输入的多模态对话
- VRAM/RAM/tokens/s/上下文占用实时遥测面板

## 适用场景

- 在本地无 API 成本地运行编码 Agent 改代码
- 逐步人工审批并回滚 Agent 的文件改动
- 低 VRAM 显卡上按配置表调整 MoE 卸载参数

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Entorno de desarrollo agéntico multimodal **100 % local y sin coste por token**, impulsado por **`Qwen4-35B-A3B` (`U
> L35:  - Diffs unificados línea a línea (`+` verde / `-` rojo) con **`Descartar` / `Aplicar diff`** y botón **`Revertir`*
> L82: |GPU / Memoria de vídeo|Perfil recomendado|Ejemplo de comando|

## 星数曲线

```mermaid
xychart-beta
    title "0utKast/graviqwen4-local 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-17", "2026-12-23"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-09 3 → 2026-12-23 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `7947c9cc4365` · [字段定义](../../DATASET.md)*
