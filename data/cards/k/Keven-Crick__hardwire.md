# Keven-Crick/hardwire

⭐ 296 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Keven-Crick/hardwire) · [官网](https://kevencrick.com/p/hardwire/) · 个人维护 · 中文 README

**给电子爱好者的本地 AI 代理工作台：选件、布线、写固件、烧录**

本地运行的嵌入式开发工作台：用户在对话中提出需求，接入的 AI 代理读取用户已有的元件清单（支持 PDF/Excel/邮件/照片等来源导入元件库），生成 3D 面包板接线方案、编写并烧录固件、在虚拟或实体开发板上自测，并可生成可打印的搭建指南、KiCad 原理图与适配外壳。通过 MCP 向 Claude Code、Codex、Cursor、Grok Build、VS Code 等客户端暴露工具。以 uv 安装，亦支持源码运行、Linux AppImage 与无屏设备 SSH 访问。当前为 alpha 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 从元件订单/收据/照片整理出元件库存并据此规划项目
- 虚拟 Arduino/Pico/ESP32 开板运行与实体板相同的固件镜像
- Causal Logic Analyzer 将 I2C/SPI/串口/PWM 总线事件回溯到源代码行
- 经 MCP 向多种代理客户端提供工具

## 适用场景

- 用现有元件盒里的零件快速做出一个小型电子项目
- 不用实体开发板，先在页面内虚拟板上调试固件
- 排查传感器无响应等总线故障并定位到代码行

## 场景标签

`编码 Agent` `文档解析` · 领域:编码与开发

## 证据(README 行号)

> L5: **Say what you want to build. The AI agent you already use picks the parts, wires them in 3D, writes the firmware, f
> L29: - **Use it from your own agent.** Claude Code, Codex, Cursor, Grok Build and VS Code get its tools over MCP, with t

## 星数曲线

```mermaid
xychart-beta
    title "Keven-Crick/hardwire 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 310
    line [19, 247, 284, 284]
```

2026-12-30 19 → 2027-01-02 284（+265）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `8593cb1f1c3f` · [字段定义](../../DATASET.md)*
