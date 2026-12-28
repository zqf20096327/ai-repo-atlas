# PerryLink/dsh-mask

⭐ 23 · JavaScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/PerryLink/dsh-mask) · [官网](https://www.npmjs.com/package/dsh-mask) · 个人维护 · 中文 README

**面向 DeepSeek Harness 的 PII 脱敏插件：进模型前遮蔽、显示层还原**

dsh-mask 是运行在 DeepSeek Harness 上的主机端中间件插件：在用户消息进入模型前（agent/pre-step）及可选工具结果回喂前（tools/post-execute），用正则将手机号、邮箱、身份证、银行卡、密钥与可选 IP 替换为编号占位符；占位符→原文映射仅驻留本机内存与受控存储域，还原需用户显式执行 /mask restore 并写入 0600 权限文件。纯正则实现、零网络请求，覆盖中国大陆格式 PII；姓名、诊断、地址等自由文本未脱敏，且在无持久化存储的 profile 下恢复表会退化为仅内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型边界自动脱敏：正则将结构化 PII 重写为带编号占位符
- 恢复表仅存本机内存与受控存储域，会话日志与审计事件不含明文
- 本地离线涉敏自检与 OOXML（docx/xlsx/pptx）旁路扫描
- 提供可复现正则基准（108 个合成样本）与零外联离线验证脚本

## 适用场景

- 让对话消息里的手机号、身份证、银行卡等在进入模型前被替换为占位符
- 读取本地日志或数据库查询结果回喂模型前同步脱敏
- 本地自检文本/文件中的涉敏标识并获取处置提示

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L27: `dsh-mask` 是面向 DeepSeek Harness 的纯主机端 PII 遮罩中间件。在用户消息进入模型之前（`agent/pre-step`）以及可选的工具结果回喂之前（`tools/post-execute`），它将
> L112: - **DeepSeek Harness**：`>=0.4.0-alpha.1 <0.5.0-0`。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-mask 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-03", "2026-12-21", "2026-12-28"]
    y-axis "stars" 19 --> 24
    line [20, 21, 22, 23]
```

2026-11-29 20 → 2026-12-28 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `22480bc2685b` · [字段定义](../../DATASET.md)*
