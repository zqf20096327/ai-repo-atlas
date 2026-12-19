# shali10/hermes-patches

⭐ 29 · Python · MIT · 推送 2026-11-25 · [GitHub](https://github.com/shali10/hermes-patches) · [官网](https://github.com/shali10/hermes-patches) · 个人维护 · 中文 README

**给 Hermes Agent 打补丁的工具：Token 计量、中文菜单、SQLite 防护**

对 Hermes Agent 源码做非侵入式 AST 级注入的补丁套件，提供 4 个可独立启停的补丁：运行时页脚展示 Prompt/缓存/输出 Token 与耗时、Telegram 命令菜单汉化、4096 字符以上消息按段落切分并保护代码块、引用块整块渲染。安装时自动初始化 config.yaml、清理字节码缓存、平滑重启 hermes-gateway，并支持 systemd ExecStartPre 守护以在 Hermes 升级后重应用；附带 .bak 备份与 --uninstall 一键回滚、幂等重入与 py_compile 预检。部分旧补丁已随上游原生实现而移除。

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

- AST 级注入前强制 py_compile 预检，原子置换并保留 .bak 备份可回滚
- 补丁可按编号/范围多选安装，支持 --status、--dry-run 检查应用状态
- 自动探测 Hermes 源码路径并平滑重启服务，systemd 守护升级后自动重应用
- v1.9.2/v2.0.0 起移除已被上游 v0.23+ 原生覆盖的补丁项

## 适用场景

- 在生产环境的 Hermes Agent 上查看完整的 Token 消耗与缓存命中数据
- 让 Telegram 机器人菜单与长消息排版适配中文场景
- 防止高并发写入时 SQLite 锁死与会话状态被误删

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: > **Non-intrusive Turnkey Production Enhancement Patches for Hermes Agent**
> L96: `hermes-patches` 采用 **非侵入式 AST 级安全代码注入** 与 **服务级生命周期预检守护**：
> L179: |`footer`|`runtime-footer`, `token`, `stats`|`gateway/runtime_footer.py` `gateway/run_turn_persistence.py` `gatewa

## 星数曲线

```mermaid
xychart-beta
    title "shali10/hermes-patches 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-05", "2026-12-19"]
    y-axis "stars" 28 --> 32
    line [31, 30, 29, 29]
```

2026-11-20 31 → 2026-12-19 29（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `d377156cb367` · [字段定义](../../DATASET.md)*
