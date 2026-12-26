# EXLLM/silky

⭐ 16 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/EXLLM/silky) · 个人维护 · 中文 README

**Rust + wgpu 打造的物理动效 AI 对话客户端（五平台）**

用自研平表 UI 框架（Rust + wgpu + WGSL）实现的 AI 对话客户端，覆盖 Linux/Windows/macOS/Android/iOS。核心机制：三阶临界阻尼弹簧闭式解析解驱动交互动画、O(log n) 视口二分的长列表虚拟化、逐字节比对增量重绘、液态玻璃与大气光学等物理渲染。内置本地 Agent（13 个工具、双轨函数调用、AI 安全审核三层放行），API Key 仅存本机设置文件。不接受 PR，桌面端可源码构建或使用预编译产物，移动端提供 Releases 下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 Agent：13 个工具 + 原生 Function Calling 与文本标记双轨互转 + AI 安全审核
- 闭式弹簧解析解与 52+ 解耦弹簧的统一时间轴求值动画体系
- 自研平表 UI 框架：64 字节/行节点、逐字节比对增量重绘
- 支持 Linux/Windows/macOS/Android/iOS 五平台

## 适用场景

- 在桌面或手机上与多种大模型进行流式对话
- 通过内置本地 Agent 执行读写文件、搜索、后台命令等任务
- 本地保存对话记录，API Key 不出本机

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: > **最丝滑，特效最繁华的前端，AI 对话客户端**
> L67: |**本地 Agent（双轨工具调用与安全审核）**|`app/src/ai/agent/` + `native.rs` + `subagent.rs` + `review.rs`|**13 个本地工具**：`bash`/`pow
> L74: |平台|状态|

## 星数曲线

```mermaid
xychart-beta
    title "EXLLM/silky 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-20", "2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 17
    line [3, 13, 14, 16, 16]
```

2026-12-13 3 → 2026-12-26 16（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `2695bb79a0d5` · [字段定义](../../DATASET.md)*
