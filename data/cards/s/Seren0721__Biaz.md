# Seren0721/Biaz

⭐ 143 · Go · AGPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/Seren0721/Biaz) · 个人维护 · 中文 README

**面向安全测试人员的 Android 应用与 API 本地审查工作台**

Go 后端 + React 前端的本地工作台，把移动应用安全审查拆成选样本、定范围、跑 Agent、留证据、出报告的步骤。支持 APK 解析、Frida Hook、MITM 流量采集、接口测绘与授权测试，多 Agent 按队列执行并受护栏策略约束，每个发现引用证据编号，输出 Markdown 与 Word 五章报告。服务只绑定本机回环地址，数据存于本地 SQLite；任务执行需配置外部模型，样本库、设备管理与流量采集可独立使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 客户端与服务端同任务联动：APK、Hook、明文流量与后端接口交叉核对
- 证据编号体系，报告区分已确认漏洞、候补漏洞、受阻项与测试缺口
- 命令与 HTTP 请求经护栏策略，破坏性方法默认拦截并写审计日志
- 支持 OpenAI Responses、Chat Completions 与 Anthropic Messages 三种模型协议

## 适用场景

- 对自有 Android 应用做内部安全审查
- 受委托的移动应用授权渗透测试
- 用合成数据进行移动安全教学演示

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L140: 3. **配置模型。** 在「设置 → 快速接入模板」填写模型服务，支持 OpenAI Responses、Chat Completions 和 Anthropic Messages 三种格式。任务执行需要模型；样本库、设备管理
> L32: - **本地优先。** Go 服务、React 工作台和 SQLite 都跑在测试人员自己的电脑上；只有你主动配置外部模型时，任务上下文才会发到对应服务地址。
> L169: |`internal/agent/`|Go 实现的 Agent 运行时：会话、turn 状态机、上下文预算、工具调度、子 Agent|

## 星数曲线

```mermaid
xychart-beta
    title "Seren0721/Biaz 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 0 --> 156
    line [5, 7, 21, 28, 143]
```

2026-12-10 5 → 2026-12-15 143（+138）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `a891d1c1b2f2` · [字段定义](../../DATASET.md)*
