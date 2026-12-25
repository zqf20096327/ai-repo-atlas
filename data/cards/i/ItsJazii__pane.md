# ItsJazii/pane

⭐ 101 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/ItsJazii/pane) · [官网](https://trypane.xyz) · 个人维护

**Windows 托盘的 AI 订阅用量追踪器：汇总 24 家服务商额度与花费**

OpenUsage 的 Windows 移植版，一个 Tauri v2 托盘应用：读取本机各 CLI/编辑器的登录凭据文件或用户粘贴的 API key，定期向各厂商自有 usage API 查询会话、周窗口、额度余额与重置时间；同时扫描本地请求日志，按实时模型价格（LiteLLM/models.dev/OpenRouter 等）计算今日/昨日/30 天花费。全部数据留在本机，无账号。安装提供 winget、PowerShell 脚本与 .exe 安装包，也可从源码构建（Node.js 20+/Rust/VS C++ 构建工具）。仅支持 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取本地凭据文件接入 Claude、Codex、Copilot、Grok、Kimi 等 24 家服务商
- 按燃烧速率给出额度耗尽预测与 Windows 通知
- 扫描本地 CLI 日志并按实时模型价格生成花费环形图与模型明细
- 无账号、数据不出本机；安装包由 GitHub Actions 构建并可验证

## 适用场景

- 同时使用多个 AI 编码订阅时在一处查看剩余额度
- 在额度耗尽前收到速度预警
- 统计本地各模型请求折算成 API 价格的花费

## 场景标签

 · 领域:开发者工具/用量监控

## 证据(README 行号)

> L11: Pane is the OpenUsage port for Windows: a free
> L100: Pane is a small Tauri v2 app: a Rust core doing the data work, a vanilla
> L162: ## Providers (24 and counting)

## 星数曲线

```mermaid
xychart-beta
    title "ItsJazii/pane 星数(近 12 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-25"]
    y-axis "stars" 91 --> 103
    line [93, 92, 93, 94, 96, 97, 99, 100, 101, 102, 101, 101]
```

2026-11-26 93 → 2026-12-25 101（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `330eeaebdf80` · [字段定义](../../DATASET.md)*
