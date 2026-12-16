# snchimata/tokenfold

⭐ 744 · Rust · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/snchimata/tokenfold) · 个人维护

**给开发者用的本地无第三方调用的 LLM 上下文压缩 SDK/代理**

Tokenfold 提供可逆的无损压缩，将 JSON schema、日志与 provider 请求折叠到 token 预算内，全部在本机完成、零第三方调用；核心用 Rust 实现，Python/TypeScript SDK、CLI、MCP 服务器与 OpenAI 兼容本地代理为可选入口。默认路径离线且不加载模型；可选的 Select 组件提供查询感知的相关性排序（149.6M 参数评分器），需单独获取模型文件并按次授权，作者标注其为实验性。另有可恢复剪枝选项，省略行存于本地引用句柄。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无损结构压缩：两个 fixture 上 45.6-63.9% 压缩且精确恢复 JSON 值
- fit() 统一处理文本、JSON、分组上下文与 provider 请求，附可核验回执
- stdio MCP 服务器提供压缩/检查/检索/统计四工具，预置 Git、构建与测试日志过滤器
- 本地回环代理转发 OpenAI 兼容请求并在转发前应用无损变换

## 适用场景

- 编码代理读取大体积 shell 输出时压缩内容以适配上下文窗口
- 给现有 OpenAI 兼容客户端挂本地代理降低 prompt token 用量
- 在本地按 token 预算装填工具 schema 与 API 日志等上下文分组

## 场景标签

 · 领域:LLM 基础设施/开发者工具

## 证据(README 行号)

> L7:  Tokenfold Select brings query-aware relevance ranking to your LLM context. Fit complete context groups to a token b
> L161: Coding agents can exhaust context limits on large shell outputs. Tokenfold runs as a
> L187: Start the local proxy once, then point an existing client at it. The proxy

## 星数曲线

```mermaid
xychart-beta
    title "snchimata/tokenfold 星数(近 23 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 212 --> 792
    line [260, 290, 319, 349, 378, 395, 414, 440, 472, 492, 514, 479, 495, 573, 631, 636, 662, 694, 708, 724, 735, 740, 744]
```

2026-11-17 260 → 2026-12-16 744（+484）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `58ec01d13069` · [字段定义](../../DATASET.md)*
