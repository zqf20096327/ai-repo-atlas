# shanjeevrajendran/cloakroom

⭐ 20 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/shanjeevrajendran/cloakroom) · [官网](https://cloakroom.sh/) · 个人维护

**在 AI 编码代理读取前掩蔽本机密钥与个人数据的钩子工具**

以钩子形式嵌入 Claude Code、Codex、Gemini CLI、Cursor 等编码代理的工具调用前后：进入方向用模式规则加本地检测模型识别密钥与个人数据并替换为会话内一致的占位符，真实值存于本机加密保险库（密钥在 OS keystore）；写出方向在执行前还原真实值。除一次性模型下载外数据不出本机；无法检查的内容会被暂扣而非放行。1.4 起支持扫描旧会话泄露、macOS 免钥匙串提示；作者自述非沙箱，不覆盖 Cursor Tab 补全与服务端 web 搜索。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 入向掩蔽 + 出向还原的双向钩子机制，占位符会话内一致
- 加密保险库存于本机，密钥在 OS keystore（Keychain/Credential Manager/Secret Service）
- 自述测试集上 1,005 条个人数据与 77 个密钥零放行，代价是更多误报
- 提供 dashboard、exposure、give、proxy 等命令与 CLOAKROOM_MODE=rules 纯规则模式

## 适用场景

- 让编码代理处理含密钥的 .env 与日志而不泄露真实值
- 通过 exposure 命令盘点代理曾见过的密钥并轮换
- 防止代理在 git 提交或提示注入中把密钥发出

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L19: **Cloakroom masks API keys, passwords and personal data on your machine before your AI coding agent sees them, and
> L61: Cloakroom runs as hooks: checks the agent calls before and after each tool call. On the way in, pattern rules plus 
> L74: Nothing leaves the machine except the one-time model download. If Cloakroom can't check something, it holds it

## 星数曲线

```mermaid
xychart-beta
    title "shanjeevrajendran/cloakroom 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-12-04", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-26", "2026-12-27"]
    y-axis "stars" 13 --> 21
    line [14, 15, 17, 18, 19, 20, 20]
```

2026-11-28 14 → 2026-12-27 20（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `a046d3830ae9` · [字段定义](../../DATASET.md)*
