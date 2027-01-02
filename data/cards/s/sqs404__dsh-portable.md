# sqs404/dsh-portable

⭐ 33 · C# · MIT · 推送 2026-12-26 · [GitHub](https://github.com/sqs404/dsh-portable) · 个人维护 · 中文 README

**DeepSeek Harness 的 Windows 免安装便携封装包**

对官方 DSH npm 包的非官方 Windows x64 便携化封装：内置 Node.js、DSH、原生 Office 引擎与 npm 依赖，解压后双击 exe 即可运行，无需单独安装 Node.js。提供端口修改、日志排查、每 24 小时一次的自动更新检查、SHA-256 校验、增量包下载与回滚机制，用户数据通过 data 目录迁移。调用在线模型需自行配置模型服务与凭据，仅维护完整版（Full）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 Node.js 与 DSH，解压后双击 exe 即用
- 自动更新支持增量包、SHA-256 校验与回滚
- 端口自定义、更新停用开关与日志排查入口
- 提供 PowerShell 构建脚本与回归/更新测试脚本

## 适用场景

- 在无管理权限或不想装 Node.js 的 Windows 电脑上运行 DSH
- 把 DSH 拷贝到任意 64 位 Windows 机器离线携带使用
- 需要可控版本更新与回滚的 DSH 部署

## 场景标签

 · 领域:开发工具/软件分发

## 证据(README 行号)

> L5: 这是 DeepSeek Harness 的非官方 Windows 便携封装。仅维护**完整版（Full）**，内置 Node.js、DSH、原生 Office 引擎和完整的 npm 依赖。适用于 Windows 10 / 11 x6
> L11: 3. 浏览器会打开本机登录页。按提示配置模型服务，选择工作区。调用在线模型需要网络和相应的服务凭据。

## 星数曲线

```mermaid
xychart-beta
    title "sqs404/dsh-portable 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-30", "2027-01-02"]
    y-axis "stars" 29 --> 33
    line [30, 31, 32, 32]
```

2026-12-04 30 → 2027-01-02 32（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `d6c8ca1d7d1e` · [字段定义](../../DATASET.md)*
