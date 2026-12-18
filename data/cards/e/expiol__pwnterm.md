# expiol/pwnterm

⭐ 70 · Go · MIT · 推送 2026-12-18 · [GitHub](https://github.com/expiol/pwnterm) · [官网](https://pwnterm.sh) · 个人维护

**面向红队的终端 CLI agent：攻击图持久化与授权测试回放**

以单一静态 Go 二进制分发的终端安全测试 agent：本地 SQLite 持久化资产、凭据、假设与发现（攻击图记忆），提供跨 admin/user_b/unauth 多角色请求回放以核验 BOLA/IDOR，将 subfinder/httpx/naabu/nuclei 扫描输出蒸馏为结构化图资产，并将全部出口流量锁定到 fail-closed 代理隧道（隧道断开即切断连接、终止子进程并清除临时文件）。面向授权渗透测试与漏洞赏金场景的用户，可通过自然语言操作，可选启用 /remote 看板与自托管云控制面。README 声明仅限授权安全测试使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 SQLite 攻击图记忆，跨上下文压缩持久保存资产与发现
- 多角色认证回放矩阵，经状态码/字节/JSON 差异核验 BOLA/IDOR
- subfinder/httpx/naabu/nuclei 输出蒸馏为结构化图资产
- fail-closed 代理钉扎：隧道断开时切断套接字、子进程并擦除临时文件

## 适用场景

- 在授权渗透测试中记录资产、凭据与发现并形成证据链
- 批量验证 Web 应用的 BOLA/IDOR 越权问题
- 将扫描器原始输出整理为结构化攻击面视图
- 红队作业中强制所有流量经 SOCKS5/HTTP 隧道出口

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: **The red-team agent for your terminal. Local SQLite attack graph, multi-role auth replay, fail-closed proxy pinning
> L26: On first launch, PwnTerm opens the model picker — connect DeepSeek, Claude, OpenAI, Gemini, local Ollama/vLLM, or a


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a23b1c18486b` · [字段定义](../../DATASET.md)*
