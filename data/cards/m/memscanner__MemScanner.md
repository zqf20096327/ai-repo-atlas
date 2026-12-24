# memscanner/MemScanner

⭐ 6 · 推送 2026-11-15 · [GitHub](https://github.com/memscanner/MemScanner) · [官网](https://memscanner.nixiang.tech) · 组织维护 · 中文 README

**给 Android 开发者与安全研究者的内核级内存调试台，可交 AI 操作**

面向 Android 开发者与安全研究人员的内核级内存调试工具，通过 KPM 内核模块读写进程内存，不依赖 ptrace、不注入目标进程。功能覆盖内存搜索与再筛、硬件断点、调用栈回溯、指令级 Trace、ARM64 反汇编/汇编、指针扫描与 SO 云端反编译。AI 部分：悬浮窗内置助手使用用户自备 API 密钥，电脑端经 MCP（Streamable HTTP）开放 80+ 个调试工具给各类客户端。需 Root 且加载 KPM 模块（APatch/SukiSU），仅支持 ARM64。本仓库仅发布版本与文档，暂不开源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内核层读写进程内存，无需 ptrace、不注入目标进程
- 悬浮窗 AI 助手支持多厂商与任意 OpenAI 兼容接口
- MCP over HTTP 远程调试，80+ 工具开放给 AI 客户端
- ARM64 硬件断点覆盖全部线程，含调用栈与指令级 Trace

## 适用场景

- 在授权设备上定位数值的写入来源并验证内存修改
- 对目标 so 做反编译、交叉引用与语义搜索的逆向分析
- 通过电脑端 AI 客户端执行多步骤深度调试

## 场景标签

`语义搜索` `网络安全` · 领域:知识与检索

## 证据(README 行号)

> L24: MemScanner 是一款面向 **Android 开发者与安全研究人员** 的 **内核级内存调试工具**。
> L81: ### 🤖 悬浮窗 AI 助手
> L89: ### 🖥️ MCP 远程调试（电脑端 AI）

## 星数曲线

```mermaid
xychart-beta
    title "memscanner/MemScanner 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-12-12", "2026-12-13", "2026-12-21", "2026-12-24"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-11-29 3 → 2026-12-24 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `9420283f6aa5` · [字段定义](../../DATASET.md)*
