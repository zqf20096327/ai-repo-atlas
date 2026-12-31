# federicolaterra/canfit

⭐ 14 · Rust · MIT · 推送 2026-11-24 · [GitHub](https://github.com/federicolaterra/canfit) · [官网](https://canfit.space) · 个人维护

**本地 LLM 用户的内存体检终端命令：判断模型/应用能否启动**

跨平台终端系统监视器，面向本地推理用户（llama.cpp/Ollama/LM Studio）与重型应用（Docker Desktop、虚拟机、IDE）用户。除显示 RAM、CPU、压力外，用自然语言回答：当前能否加载该 GGUF 模型、该应用是否有内存空间、实际占用多少、该关闭什么、机器为何变慢。每个数值标注为实测、读配置或估算，估算保守且不冒充实测。单一二进制，无运行时依赖，无遥测。通过退出码（0/1/2）给出可脚本化的判定结果。限制：暂不支持读取 NVIDIA/AMD VRAM，Apple Silicon 统一内存已覆盖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GGUF 模型当前内存适配检查，支持 --ctx 指定上下文长度
- 应用适配判断（Docker、VM、IDE 从设置读取，其他应用来自历史或目录）
- "该关闭什么"建议并在确认后关闭，附带压力事件本地历史
- 每个数值标注 measured/read from config/estimated

## 适用场景

- 启动 GGUF 模型前判断当前内存是否够用
- 查看哪些进程占用内存并决定关闭什么
- 排查本地推理时机器变慢的原因

## 场景标签

 · 领域:系统监控/本地 LLM 工具

## 证据(README 行号)

> L3:  The top command for people running local LLMs and apps
> L22: People running local inference (llama.cpp, Ollama, LM Studio) and heavy apps (Docker Desktop,
> L26: canfit is a cross-platform system monitor that, besides showing RAM, CPU and pressure, answers:

## 星数曲线

```mermaid
xychart-beta
    title "federicolaterra/canfit 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-16", "2026-12-31"]
    y-axis "stars" 9 --> 15
    line [10, 11, 12, 13, 14, 14]
```

2026-12-02 10 → 2026-12-31 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `edb321edc3c3` · [字段定义](../../DATASET.md)*
