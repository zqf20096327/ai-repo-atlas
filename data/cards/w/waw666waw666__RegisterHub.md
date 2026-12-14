# waw666waw666/RegisterHub

⭐ 503 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/waw666waw666/RegisterHub) · [官网](https://waw666waw666.github.io/registerhub-demo/) · 个人维护 · 中文 README

**给账号自动化开发者的 AI 驱动注册工作台框架**

以 Playwright 为核心的账号自动化注册框架，内置零依赖 Web 可视化工作台、流式 AI Agent 与邮箱池/代理池。Agent 通过 URL 探测、HAR 分析、AST 校验写入适配器、单线程试跑核验的流程为新站点生成注册流程；邮箱池支持 Outlook OAuth2/iCloud/IMAP 提取验证码，代理池支持静态与住宅网关并做出口 IP 打分。主仓库 Apache 2.0、零商业站点硬编码，另有 AutoRegister Pro 商业版提供多并发与定时补货。README 声明仅限授权环境使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置流式 AI Agent：16 项工具自动探测站点、写适配器、试跑并自愈
- 零 Docker、纯 Python 标准库驱动的 Web 工作台，含 Token 消耗看板
- 内置加密邮箱池（Outlook/iCloud/IMAP）与代理池（含 IP 纯净度打分）
- 内置 OpenCV 滑块求解，可桥接 AdsPower/BitBrowser/本地 Chrome CDP

## 适用场景

- 在授权环境下为新站点自动生成注册流程适配器
- 批量管理注册用邮箱与代理资源并验活
- 通过外部 AI IDE 一句话自动配置环境并开发新站

## 场景标签

`浏览器自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  零依赖可视化 Web 工作台 · 全自主流式 AI Agent · 工业级账号自动化注册框架
> L46: - **真能自主跑通新站的内置流式 AI Agent**：

## 星数曲线

```mermaid
xychart-beta
    title "waw666waw666/RegisterHub 星数(近 16 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 379 --> 511
    line [390, 400, 411, 417, 423, 434, 441, 450, 458, 459, 460, 466, 482, 487, 496, 500]
```

2026-11-26 390 → 2026-12-14 500（+110）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `c0ef118ef53b` · [字段定义](../../DATASET.md)*
