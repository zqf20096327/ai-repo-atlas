# anbutheslayr/Extensa-studio

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/anbutheslayr/Extensa-studio) · 个人维护

**为本地 LLM 服务器自动生成、编译并修复多文件代码的工具**

面向本地 OpenAI 兼容 LLM 服务器（如 Extensa）的自主代码构建工具，提供 Tkinter GUI 与 CLI 两种入口。流程为：先生成架构合同（BUILD_CONTRACT.md），再规划拓扑排序任务队列，逐文件原子写入，运行真实编译/测试命令，并自动诊断和修补编译/链接错误。自动检测 9 类工具链（Make/CMake/Python/Node/Rust/Go/Maven/Gradle/dotnet 等），GUI 探测 GPU/VRAM/RAM 并推荐服务器参数，OOM 时可重启服务器进程树。依赖 Python 3.10+ 与目标语言的编译器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 合同锁定→拓扑任务规划→原子写文件→编译验证→自主修复的全流程
- 自动检测 9 类语言工具链，可用 --language/--build-cmd 覆盖
- GUI 探测 GPU/VRAM/RAM 并按显存分档推荐 --ctx/--kv-mode 等参数
- OOM 自动重启服务器进程树，最多 50 轮修复预算

## 适用场景

- 让本地大模型通宵无人值守生成并修复完整项目
- 从 Markdown 规格文件批量生成多文件代码库
- 对已有构建失败的工作区只跑诊断-修复循环

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: An autonomous, contract-first multi-file software builder and zero-intervention repair studio for **Extensa** (and a
> L5: Extensa-builder turns a high-level project specification into a complete, compiled, and verified multi-file codebase

## 星数曲线

```mermaid
xychart-beta
    title "anbutheslayr/Extensa-studio 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `29b1af63c014` · [字段定义](../../DATASET.md)*
