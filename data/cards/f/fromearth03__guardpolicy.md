# fromearth03/guardpolicy

⭐ 14 · Python · 推送 2026-12-26 · [GitHub](https://github.com/fromearth03/guardpolicy) · [官网](https://sgra.stellar-trace.tech) · 组织维护

**检测并修复依赖漏洞的安全 agent，含 LLM 补丁与回滚部署**

基于 Java 21 与 Python 的安全 agent：读取锁文件并查询 OSV、EPSS、CISA KEV、Exploit-DB 发现带已知漏洞的依赖包，用自带策略语言（ANTLR 4 实现）的 20 条规则决定动作，构建新版本并运行测试；测试失败时请求 LLM 生成补丁（最多 3 次），补丁需人工审批合并；健康检查通过后切换流量，失败时回滚。提供实时 dashboard。扫描覆盖 8 种语言生态，但在线部署与 LLM 修复仅支持 npm。无需 API key 即可运行扫描。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取锁文件并查询 OSV/EPSS/CISA KEV/Exploit-DB 四个漏洞数据源
- 20 条自研策略语言规则决定更新动作，信息缺失时交人工处理
- LLM 生成修复补丁（最多重试 3 次），需人工审批后才合并
- 蓝绿式双版本部署，健康检查通过才切换流量并支持回滚

## 适用场景

- 自动化扫描并升级项目中的漏洞依赖包
- 依赖升级破坏构建时让 LLM 出补丁再人工审核
- 带健康检查与回滚的蓝绿部署上线安全版本
- 为 C/C++ 代码生成风险提示供人工审查

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: A security agent that finds packages with known security holes, updates them, tests the result
> L32: |Repair|Asks the LLM for a patch if the tests fail, at most 3 times|
> L68: - Scans cover npm, Python, Go, Rust, Java, .NET, PHP and Ruby. Live deployment and LLM repair

## 星数曲线

```mermaid
xychart-beta
    title "fromearth03/guardpolicy 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-27 13 → 2026-12-30 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `64890af87fc2` · [字段定义](../../DATASET.md)*
