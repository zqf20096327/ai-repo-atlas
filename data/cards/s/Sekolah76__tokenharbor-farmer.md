# Sekolah76/tokenharbor-farmer

⭐ 14 · Python · MIT · 推送 2026-08-25 · [GitHub](https://github.com/Sekolah76/tokenharbor-farmer) · [官网](https://github.com/Sekolah76/tokenharbor-farmer) · 个人维护

**批量注册 TokenHarbor 账号生成 API key 并注入 9Router 的 CLI 工具**

Python CLI 工具，自动化完成：通过 Next.js Server Action 批量注册 TokenHarbor 账号、临时邮箱轮询自动验证邮件、启用 free models 开关、每账号生成一个 API key 并测试调用，再将 key 注入用户自己的 9Router 数据库（新增连接、不删除旧 key）。通过 Tor exit node 轮换绕过同网络注册频率限制，支持多 Tor 并行批量注册、崩溃后从 state JSON 恢复、账号导出，提供 Rich TUI 菜单与直接 CLI 两种运行方式。依赖 Python 3.10+、requests/pysocks 与 Tor expert bundle。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Tor exit node 轮换绕过注册频率限制（NEWNYM per circuit）
- 多 Tor 并行批量注册，崩溃后从 state JSON 恢复
- 1 账号 = 1 API key，自动注入本地 9Router SQLite DB
- Rich TUI 菜单 + 直接 CLI 脚本两种运行方式

## 适用场景

- 批量获取 TokenHarbor free tier 模型的 API key
- 将多个 key 汇聚到自己的 9Router 做请求分发
- 需要绕过 IP 注册限制的自动化注册流程

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Tool CLI untuk membuat akun TokenHarbor secara massal/otomatis:
> L11: 6. **Inject ke 9Router** — conn baru GABUNG ke node existing (tidak hapus key lama)
> L49: |Python 3.10+|`pip install requests pysocks`|

## 星数曲线

```mermaid
xychart-beta
    title "Sekolah76/tokenharbor-farmer 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-21", "2026-12-23", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 15
    line [12, 11, 12, 13, 14, 14]
```

2026-12-04 12 → 2027-01-02 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `0d0b258c4488` · [字段定义](../../DATASET.md)*
