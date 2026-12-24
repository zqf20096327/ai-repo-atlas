# zhang1564253869/phone-relay

⭐ 48 · Kotlin · MIT · 推送 2026-12-18 · [GitHub](https://github.com/zhang1564253869/phone-relay) · 个人维护 · 中文 README

**给 AI 助手或远程控制端提供安卓手机读屏与操作的执行工具**

由三部分组成：安卓无障碍服务应用作为瘦执行器（读屏、点击、滑动、输入、截图），可互换的中继实现（Cloudflare Workers 或 Node.js，token 鉴权、长轮询命令队列），以及 Python 命令行控制端。手机仅主动外发 HTTPS 连接，不暴露端口。控制端可以是脚本，也可以是接入此接口的 AI 助手。限制包括一个中继只连一台手机、命令 60 秒过期、v1 不支持多设备与命令取消。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无障碍服务执行读屏、点击、滑动、输入、截图，界面树最多 30 层/2000 节点
- 手机只向中继发起 HTTPS 连接，不暴露任何端口
- Cloudflare Workers 与 Node.js 两套可互换中继实现
- v1.2 起支持多步打包为单命令，一次网络往返

## 适用场景

- 让 Linux 主机上的 AI 助手通过界面树与截图远程操作安卓手机
- 远程读取手机屏幕内容并代为点击、输入、打开应用
- 自托管中继实现手机不经公网端口的远程控制

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: 手机只主动向中继发起 HTTPS 连接，从不暴露任何端口。控制端（比如 Linux 主机上的 AI 助手）把命令提交给中继，再等待结果返回。
> L21: - **安卓应用**（`android/`）：一个瘦执行器。`RelayService` 以前台服务运行，向中继长轮询取命令并回传结果；`PhoneAccessibilityService` 通过安卓无障碍 API 真正执行读屏、
> L25: - **控制端**（`client/phone_ctl.py`）：提交命令并等待结果。配置来自 `--server` / `--token` 参数，或 `PHONE_RELAY_SERVER` / `PHONE_RELAY_TOK

## 星数曲线

```mermaid
xychart-beta
    title "zhang1564253869/phone-relay 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-23", "2026-12-24"]
    y-axis "stars" 46 --> 54
    line [53, 47, 48]
```

2026-12-16 53 → 2026-12-24 48（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `3dfa99927c5a` · [字段定义](../../DATASET.md)*
