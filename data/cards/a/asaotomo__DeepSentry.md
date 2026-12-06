# asaotomo/DeepSentry

⭐ 42 · Go · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/asaotomo/DeepSentry) · [官网](https://www.hx0.store/products/deepsentry) · 个人维护 · 中文 README

**本机运行的 AI 安全应急与运维 Agent，用自然语言做巡检与处置**

用 Go 编写的安全应急/智能运维 Agent，跑在自有电脑或服务器上：用中文描述目标后由 Agent 规划步骤、调用 82 个内置工具（15 个协作角色），连接本地、SSH/SFTP、Telnet、FTP、串口 Console、Fleet 多机与 WebShell。覆盖系统巡检、SSH 登录日志审计、WebShell 排查、暴露面检查与 CTF/AWD 辅助。敏感内容可在发往模型前用正则或本地小模型脱敏；支持微信/QQ/飞书聊天指挥、高危操作分级确认，结果输出 Markdown/Word 报告与 SHA256 证据链。需自备大模型接口，仅限授权环境使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 82 个内置工具，支持本地/SSH/SFTP/Telnet/FTP/Console/Fleet 连接与热切换
- 敏感数据发往模型前在本机脱敏（正则或 LM Studio/Ollama/vLLM 本地小模型）
- 微信/QQ/企业微信/飞书/钉钉聊天渠道下发任务，高危操作分级确认
- 任务结果生成 Markdown/Word 报告，证据用 SHA256 串链

## 适用场景

- 对授权服务器做日常巡检，输出带证据的报告
- 审计 SSH 登录日志，排查爆破与异常来源 IP
- 排查 Web 目录中的 WebShell 和可疑外连
- CTF/AWD 比赛中做初筛、值守与多靶机批量检查

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L16: DeepSentry 是一个跑在你自己电脑或服务器上的 **AI 安全应急 / 智能运维 Agent**。用中文说清目标，它会规划步骤、调用工具、连本地或远程主机，并留下可审计的报告。
> L32: 本版新增 **智能脱敏、Console 串口管理、连接热切换与自然语言设置**，继续保留多 Agent、远程巡检、聊天机器人、Office/PDF 文档与审计证据。当前共 **82 个内置工具、15 个协作角色**。随附 Hawk
> L63: 1. **一个可用的大模型接口**（DeepSeek / 国产或国际云，或本机 Ollama、LM Studio 等）。云端通常需要 Key；本地无鉴权服务可按配置使用。

## 星数曲线

```mermaid
xychart-beta
    title "asaotomo/DeepSentry 星数(近 4 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-12-06"]
    y-axis "stars" 38 --> 43
    line [39, 40, 42, 42]
```

2026-11-06 39 → 2026-12-06 42（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `5e3fe601c0de` · [字段定义](../../DATASET.md)*
