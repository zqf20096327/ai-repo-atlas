# neigong-ai/dsh-neigong

⭐ 3 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/neigong-ai/dsh-neigong) · [官网](https://neigong-ai.github.io/dsh-neigong/) · 组织维护 · 中文 README

**企业私有化 AI 智能体平台：零改源码接入存量 ERP/CRM 并生成岗位 AI 工作台**

以单 Go 二进制提供的企业私有化部署系统：服务端将存量系统（ERP、费控、CRM、NocoDB、Gitea 等）的 OpenAPI/样例转译为 MCP 工具，员工端桌面/Web/CLI 以对话形式产出比价、报销稽核、排障、客户简报等岗位工作台内容。安全机制包括服务端密钥托管（国密 SM3）、body_lock 权限隔离、写操作前人工确认、插件 SHA-256 安检与 Token/费用限额。支持物理断网纯离线部署，附带 42 个严选插件市场与 4 套行业装机包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 导入 OpenAPI/样例自动转译为标准 MCP 工具，无需改动老系统源码
- 写操作默认挂起经真人确认才落库；body_lock/ee_jwt 硬锁部门边界
- 单 Go 二进制支持纯离线摆渡（.tar）与 Docker Compose 部署（amd64/arm64）
- 严选市场 42 个 SHA-256 锁定插件与 4 套行业装机包

## 适用场景

- 在不能出内网的环境为老 ERP/CRM 系统加装 AI 工作台
- 为报销、采购、值班排障等岗位快速上线对话式微应用
- 通过管理后台统一管控员工 AI 使用权限、费用与审计

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: *单 Go 二进制内网私有部署：一边零改源码接入现有 ERP、费控、CRM、Gitea、NocoDB 等存量系统，让传统业务原地长出 AI 工作台；一边通过对话与行业严选包，几分钟上线核票、比价、审片、值班排障等岗位新应用。数据不出
> L175: 1. **服务端协议转译（`platform/`）**：导入现成 5 读 1 写 OpenAPI / 样例 → 自动转译为标准 MCP 工具 → `replay` 一键回放验通。
> L177: 3. **创造模式 AI 开发团队（新建与升级零前端代码）**：纯对话意图路由，自动调度看屏勘测、MCP 老系统接口、本机文件规则与 `/v1` 模型网关，新建或升级无凭据 `.ent-app.json` 微应用并在右侧实时画布

## 星数曲线

```mermaid
xychart-beta
    title "neigong-ai/dsh-neigong 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 low · 依据 README sha `9d12c6641349` · [字段定义](../../DATASET.md)*
