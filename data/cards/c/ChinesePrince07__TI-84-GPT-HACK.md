# ChinesePrince07/TI-84-GPT-HACK

⭐ 10 · C · GPL-3.0 · 推送 2026-10-29 · [GitHub](https://github.com/ChinesePrince07/TI-84-GPT-HACK) · [官网](https://api.andypandy.org/gpt/ask?question=HI) · 个人维护

**给 TI-84 图形计算器加 Wi-Fi 与 GPT 聊天的 ESP32 扩展**

一个硬件与协议研究项目：用 ESP32 模拟 TI 链路协议设备，作为计算器的网络侧车，将网页请求结果以 TI 变量形式（文本、程序、96×63 图像）回传计算器，计算器端无需理解 HTTP。功能包括与 OpenAI 兼容模型的持久会话、Wi-Fi 扫描与 captive portal 配网、程序/图片下载、固件与启动器 OTA 更新。需要自制 PCB 与精细焊接，后端需 Node.js 18+ 与 S3 兼容存储；链路通信对时序敏感，图像传输为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ESP32 通过 TICL/CBL2/TIVar 实现 TI 链路协议桥接
- 与 OpenAI 兼容模型的持久聊天会话与分页显示
- 固件与计算器启动器的 OTA 无线更新
- KiCad 原理图、Gerbers、固件与程序源码完整开源（GPL v3）

## 适用场景

- 为 TI-84 图形计算器增加 Wi-Fi 联网与模型问答能力
- 自建后端私有化运行计算器的 GPT 服务
- 通过计算器下载程序与单色图片等资源

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L14: - Ask an OpenAI-compatible model questions with persistent chat sessions
> L34: The ESP32 uses `CBL2`, `TICL`, and `TIVar` to behave like another calculator. The launcher sends a command ID and a
> L73: The backend requires Node.js 18 or later, an OpenAI-compatible API, and S3-compatible object storage for chat and f

## 星数曲线

```mermaid
xychart-beta
    title "ChinesePrince07/TI-84-GPT-HACK 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-26", "2026-12-27"]
    y-axis "stars" 9 --> 12
    line [10, 11, 10, 10]
```

2026-11-30 10 → 2026-12-27 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `f5aa309c8fcb` · [字段定义](../../DATASET.md)*
