# EXLLM/silky

⭐ 16 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/EXLLM/silky) · 个人维护 · 中文 README

**Rust + wgpu 实现的多平台 AI 对话客户端，含本地 Agent**

以 Rust 与 wgpu 自研 UI 框架 silky_flat 构建的 AI 对话客户端，覆盖 Linux/Windows/macOS/Android/iOS 五个平台。核心机制包括闭式弹簧动画、变高列表虚拟化检索、字形光栅化与液态玻璃渲染；内置本地 Agent 提供 13 个工具（bash、文件读写、搜索等），通过原生 Function Calling 或文本标记双轨与模型交互。API Key 仅存本机配置文件。提供预编译 APK/IPA 与桌面端源码构建，不接受外部 PR。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自研平表 UI 框架 silky_flat（Rust + wgpu），支持 Linux/Windows/macOS/Android/iOS
- 本地 Agent：13 个工具、原生 Function Calling 与文本标记双轨调用、子进程强杀与三层放行审核
- 弹簧动力学采用常微分方程闭式解析解，长列表虚拟化采用 O(log n) 视口二分检索
- API Key 与对话记录仅存本机设置与数据目录

## 适用场景

- 在桌面与移动端进行流式 AI 对话
- 通过本地 Agent 执行文件读写、命令与网页搜索等任务
- 在低端设备上侧载安装 iOS/Android 聊天客户端

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: > **最丝滑，特效最繁华的前端，AI 对话客户端**
> L67: |**本地 Agent（双轨工具调用与安全审核）**|`app/src/ai/agent/` + `native.rs` + `subagent.rs` + `review.rs`|**13 个本地工具**：`bash`/`pow

## 星数曲线

```mermaid
xychart-beta
    title "EXLLM/silky 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-20", "2026-12-24", "2026-12-29"]
    y-axis "stars" 2 --> 17
    line [3, 13, 14, 16, 16]
```

2026-12-13 3 → 2026-12-29 16（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `303dbde98ce4` · [字段定义](../../DATASET.md)*
