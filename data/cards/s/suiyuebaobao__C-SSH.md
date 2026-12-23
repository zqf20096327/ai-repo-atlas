# suiyuebaobao/C-SSH

⭐ 189 · Rust · 推送 2026-12-01 · [GitHub](https://github.com/suiyuebaobao/C-SSH) · [官网](https://c-ssh.com) · 个人维护 · 中文 README

**跨平台 SSH/RDP 主机管理客户端，内置 AI 助手与会话**

将主机管理、终端、文件管理、监控与 AI 助手集成在同一客户端中，提供 Windows、macOS、Linux 和 Android 四端安装包。支持 Agent 与普通 SSH 连接、批量文件传输（默认同时传输两个文件，断点续传）、主机监控与云端配置同步，可在全局、项目或单台主机维度运行多个并行 AI 会话。更新采用手动下载方式，仅提供提示，并给出各平台包的 SHA256 校验值；iOS 版暂停维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四端安装包（Windows/macOS/Linux/Android）均附 SHA256 校验值
- 同一主机可并行运行多个 AI 会话
- 批量传输支持中断后继续原任务
- 支持 Agent 与普通 SSH 连接及端口转发类主机管理功能

## 适用场景

- 在桌面和手机上统一管理 SSH/RDP 主机与终端
- 在主机运维流程中调用 AI 会话处理任务
- 自托管服务器监控与加密配置同步

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: C-SSH 将主机管理、终端、文件、监控和 AI 助手放在同一个客户端中。0.9.10 提供 Windows、Mac、Linux 和 Android 四端下载。
> L18: - 在全局、项目或单台主机中使用 AI，查看任务进度和结果。

## 星数曲线

```mermaid
xychart-beta
    title "suiyuebaobao/C-SSH 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-23"]
    y-axis "stars" 187 --> 190
    line [188, 189, 189]
```

2026-11-24 188 → 2026-12-23 189（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `b58e37fe5bf6` · [字段定义](../../DATASET.md)*
