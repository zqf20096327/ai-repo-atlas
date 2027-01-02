# lobehub/acceptance

⭐ 112 · JavaScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/lobehub/acceptance) · [官网](https://lobehub.com/acceptance) · 组织维护

**面向 coding agent 的开源验收测试：把提示转为可核验检查并出报告**

开源的 Agent 验收测试工具。使用者的 coding agent 按其 skill 将需求描述转成可观察的检查项，运行真实产品并逐项截图、录屏、记录日志，生成 report.html；无账号时报告在本地浏览器打开，登录 LobeHub 后可发布为团队评审链接。支持逐条退回检查项并保留已接受项，每轮沉淀退回原因供下一轮引用。覆盖 Web/CLI/Electron/macOS/iOS Simulator 五种界面，需 Node.js 22.15+ 的 lh CLI 渲染报告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 将自然语言需求转为可编辑检查项并逐项附截图/录屏/日志
- 检查项可单独退回，已接受项保留，退回意见进入下一轮
- 本地 report.html 无需账号即可评审，发布共享需 LobeHub 登录
- 覆盖 Web、CLI、Electron、macOS、iOS Simulator 五种运行面

## 适用场景

- 让 coding agent 交付功能后自动生成带证据的验收报告
- 团队在同一个报告链接上评审、圈注并接受各检查项
- 对深色模式、320px 窄屏、键盘 Tab 顺序等做视觉与交互检查

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: Acceptance is open-source acceptance testing for Agents. Your coding agent turns a request into observable checks, 
> L67: Any coding agent that can load skills and drive the surface you want to check. Use it with **LobeHub, OpenClaw, Cla

## 星数曲线

```mermaid
xychart-beta
    title "lobehub/acceptance 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-15", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 107 --> 113
    line [108, 109, 110, 111, 112, 112]
```

2026-12-04 108 → 2027-01-02 112（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `4cc68d11f595` · [字段定义](../../DATASET.md)*
