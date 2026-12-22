# Mahiron-hq/ai-dns

⭐ 28 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/Mahiron-hq/ai-dns) · 个人维护

**为 ChatGPT/Claude/Gemini 用户自动挑选可用 smart DNS 并精确回滚的 Windows/Linux 工具**

用 Rust 编写的桌面与命令行工具：并行检测数十个已知 smart DNS 服务器，逐个验证其代理能否真正打开 ChatGPT、Claude、Gemini 等服务（检查区域、API 响应、证书、TLS 重置），启用其中最优者并设备用服务器。仅接管被检服务的域名路由，其余流量走原 DNS；所有系统改动先记录后应用，关闭时精确还原自身改动。支持 zapret/GoodbyeDPI/VPN 共存的审慎模式、ISP 端口 53 劫持时改用 DNS-over-HTTPS、定时自动复检，提供 GUI 与 CLI（enable/update/disable/status/report）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 并行检测数十个 smart DNS 服务器并逐服务实测代理可用性
- 每次系统改动先记录，关闭时精确回滚自身改动
- 检测到 ISP 劫持端口 53 时自动改用 DNS-over-HTTPS
- GUI（俄/英双语、系统托盘）与 CLI 两套操作方式

## 适用场景

- 访问 ChatGPT/Claude/Gemini 时提示区域不可用，需要换 DNS 出口
- 希望退出程序后系统 DNS 设置精确还原、不影响其他软件
- 已在运行 zapret/GoodbyeDPI/VPN，需要与之共存的 DNS 方案
- 用脚本定时执行 ai-dns enable/status 维护服务可用性

## 场景标签

 · 领域:网络工具/访问性

## 证据(README 行号)

> L3:  Подбор рабочего smart DNS для ChatGPT, Claude, Gemini и других AI-сервисов с точным откатом
> L19: Smart DNS отвечает на запросы к сервисам с региональными ограничениями адресом своего прокси, и
> L38: - Одна кнопка «Включить»: поиск, проверка и включение лучшего сервера с запасным.

## 星数曲线

```mermaid
xychart-beta
    title "Mahiron-hq/ai-dns 星数(近 11 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 6 --> 30
    line [8, 9, 10, 11, 13, 14, 15, 17, 26, 28, 28]
```

2026-11-22 8 → 2026-12-22 28（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `19bb47f38d99` · [字段定义](../../DATASET.md)*
