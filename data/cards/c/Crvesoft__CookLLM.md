# Crvesoft/CookLLM

⭐ 42 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Crvesoft/CookLLM) · 个人维护 · 中文 README

**本地大模型桌面启动器：多引擎管理与显存智能预设**

基于 Tauri 2（Rust）+ React 的 Windows 桌面程序，用于管理本地推理引擎与模型：统一托管 llama.cpp、Basalt、PolyStrata、KVMem、NInfer 六类引擎分支，支持 GGUF/BASALT/NINFER 模型导入解析、按本机显存与内存自动测算生成三档运行预设、一键启停与进程树清理、Hugging Face/ModelScope 双源模型下载、性能监测与实时日志，并提供内嵌 WebUI 及 OpenAI 兼容 `/v1` 接口。面向在 Windows 本地运行大模型的用户；界面中英双语，数据全部保存在本地。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多引擎统一管理（llama.cpp/Basalt/PolyStrata/KVMem/NInfer），支持在线检查更新与一键升级
- 硬件感知智能推荐：自动测算显存生成「快速/均衡/质量」三档预设
- Hugging Face 与魔搭双源模型检索、断点续传下载与自动入库
- GGUF 转 .ninfer/.basalt 容器的实验性转换工作区

## 适用场景

- 在 Windows 上一站式管理本地大模型与多个推理引擎
- 按显卡显存自动生成启动预设，避免爆显存
- 从 Hugging Face/魔搭下载模型并本地起服务对接第三方客户端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: > **轻量本地大模型桌面启动器（支持 llama.cpp / Basalt / PolyStrata / KVMem / NInfer）** —— 面向 GGUF / BASALT / NINFER 模型打造的 Windows 桌
> L244: |**推理底层**|llama.cpp / Ninfer / Ninfer-KVMem / PolyStrata|本地高速运行 GGUF / Ninfer 大模型|
> L191: 统一管理 6 类本地推理引擎分支，引擎与运行预设可自由组合，启动时自动匹配对应引擎与环境：

## 星数曲线

```mermaid
xychart-beta
    title "Crvesoft/CookLLM 星数(近 11 点)"
    x-axis ["2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 28 --> 43
    line [29, 32, 33, 34, 35, 36, 38, 39, 40, 42, 42]
```

2026-12-07 29 → 2026-12-26 42（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c11e4120810d` · [字段定义](../../DATASET.md)*
