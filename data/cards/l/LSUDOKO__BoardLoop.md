# LSUDOKO/BoardLoop

⭐ 3 · Python · MIT · 推送 2026-11-21 · [GitHub](https://github.com/LSUDOKO/BoardLoop) · [官网](https://boardloop.pages.dev) · 个人维护

**为 ESP32/Arduino 固件编写与修复代码的编码 agent**

面向嵌入式固件的编码 agent：生成并修复 ESP32/Arduino 代码，每轮修复须通过编译加 Wokwi 模拟电路行为测试才算完成。为控制 token 消耗，先由确定性代码修复编译器可解释的错误，缓存已验证的修复并在复现时零调用重放，提示词只包含首个编译错误及上下文行。所有模型调用经 Bifrost 网关，支持 provider fallback 链、按用户预算限制、--confidential 时仅用本地 Ollama，文件写入与烧录前需人工确认。由 Python 源码运行，工具层可打包为 Hermes Agent 插件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性修复优先+修复缓存，重复 bug 零模型调用
- mcu_verify：编译+模拟电路行为测试通过才算完成
- Bifrost 网关提供 fallback 链、虚拟 key 预算与请求日志
- 文件写入与烧录前强制 diff 审批

## 适用场景

- 让 agent 修复 ESP32 项目中的编译与逻辑 bug
- 机密代码仅走本地模型完成固件修复
- 为团队按开发者分配 LLM 花费预算
- 用模拟电路验证固件行为后再烧录真实开发板

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L24: **BoardLoop is a coding agent for embedded firmware that gets the job done on the fewest tokens.**
> L190: The model is asked only for what code can't decide: which source line to change, and to what.
> L197: The agent drives BoardLoop's tool layer: compile with `arduino-cli`, behaviour tests on the

## 星数曲线

```mermaid
xychart-beta
    title "LSUDOKO/BoardLoop 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-05"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-05 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `874a39d6b499` · [字段定义](../../DATASET.md)*
