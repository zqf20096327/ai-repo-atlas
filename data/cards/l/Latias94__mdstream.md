# Latias94/mdstream

⭐ 10 · Rust · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/Latias94/mdstream) · [官网](https://docs.rs/mdstream) · 个人维护

**给 Rust AI 应用用的流式 Markdown 解析引擎库**

纯 Rust 实现的流式 Markdown 解析库：通过 push() 增量喂入 UTF-8 文本块，输出带稳定节点标识的强类型 Document，最终结果与一次性 pulldown-cmark 解析在 652 个 CommonMark 0.31.2 规范示例上收敛一致。面向在终端或桌面应用中逐 token 渲染 LLM 输出的场景，提供已稳定块写入 scrollback、临时块实时重绘的分离机制，并支持通过 NodeRenderer 接入语法高亮、数学、Mermaid 等自定义块渲染，另有 Tokio 异步配套包 mdstream-tokio。需要 Rust 1.85+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 流式解析结果与一次性 pulldown-cmark 解析在 652 个 CommonMark 规范示例上收敛一致
- 容器感知的嵌套代码围栏闭合检测与 scrollback/实时尾部分离刷新
- NodeRenderer 扩展机制支持语法高亮、Mermaid、数学及自定义块渲染，零额外核心依赖
- 提供 mdstream-tokio 异步包，含缓冲合并与离线程渲染器执行

## 适用场景

- 在 Rust 编写的 AI CLI 或 TUI 中流式渲染 LLM 输出
- 在 GPUI/egui/Tauri 等桌面客户端中实时增量解析 Markdown
- 在流式 agent 网关中解析转发的 Markdown 内容

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: `mdstream` is a pure-Rust, local-first, container-aware streaming Markdown engine with stable node
> L34: - **Great fit:** Rust AI CLIs/TUIs (scrollback + live tail), native desktop AI clients (GPUI, egui,
> L35:  iced, Dioxus, Tauri Rust backends), and streaming agent gateways.

## 星数曲线

```mermaid
xychart-beta
    title "Latias94/mdstream 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-26 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a5d6796834bd` · [字段定义](../../DATASET.md)*
