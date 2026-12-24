# greekr4/rever-browser

⭐ 87 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/greekr4/rever-browser) · [官网](https://github.com/greekr4/rever-browser/releases/latest) · 个人维护

**面向 Web 逆向工程的 agent 浏览器，让编码 agent 读取页面背后的 API**

用 Rust 与调优后的 Servo 引擎构建的 macOS 桌面浏览器，记录标签页发出的每个请求并提供两项扫描：API Scan 驱动站点并绘制 API 地图，未拥有站点上改数据的请求只记录不发送；Red Team 检查安全漏洞并输出报告。内置 agent 聊天运行 Claude Code 及任何讲 ACP 的 agent，外部 agent 通过应用内附带的 revb CLI 驱动浏览器；扫描结果可导出为命令行工具。发布版仅支持 macOS（Apple Silicon），Windows 需从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- API Scan 映射站点触达的全部端点，含点击/输入才触发的调用，并生成 HTML 报告
- 内置 agent 聊天运行 Claude Code 与任何 ACP 兼容 agent，外部 agent 通过 revb CLI 驱动
- Repeater 中编辑并发送请求；报告可导出为带逐端点命令的 CLI（api.json + rever 二进制）
- 安全围栏：未拥有站点上改数据请求仅记录不发送，登录/上传等操作需人工确认

## 适用场景

- 摸清一个网站搜索/翻译等功能实际调用的 API
- 为站点端点生成可直接调用的 CLI 客户端
- 对自己拥有或获授权的站点做安全检查
- 让编码 agent 代为浏览站点并读取请求流量

## 场景标签

`浏览器自动化` `编码 Agent` `网络安全` · 领域:效率与自动化

## 证据(README 行号)

> L5: **An agent browser built in Rust, with the Servo engine tuned for reverse engineering web APIs.**
> L25: Rever's own agent chat runs Claude Code, and Codex or any other agent that speaks ACP (Agent Client Protocol). Codi
> L134: Releases are macOS only (Apple Silicon). On Windows, build it from source.

## 星数曲线

```mermaid
xychart-beta
    title "greekr4/rever-browser 星数(近 17 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 59 --> 89
    line [61, 62, 63, 65, 73, 74, 75, 76, 77, 78, 79, 81, 82, 84, 85, 86, 87]
```

2026-11-25 61 → 2026-12-24 87（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `bdf4efe6b129` · [字段定义](../../DATASET.md)*
