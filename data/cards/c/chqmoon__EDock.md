# chqmoon/EDock

⭐ 45 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/chqmoon/EDock) · [官网](https://hub.docker.com/r/stark324/edock) · 个人维护 · 中文 README

**自托管 NAS/Docker 应用商店：AI 找应用并试跑验证后一键安装**

面向自托管场景的 Docker 应用商店：内置 100 款模板覆盖 AI、影音、下载、数据库等分类，支持输入项目名或需求由 AI 检索 Docker Hub / GitHub 元数据生成部署方案，并经静态校验、AI 复核与目标主机隔离真实试跑后才允许入库。也可粘贴 Compose 或手动 JSON 添加。自身通过 Docker Compose 部署，运行在 NAS、Linux 服务器或 Windows Docker Desktop。未配置 AI 时仍可手动添加，但需走同一真实验证流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 检索 Docker Hub/Github 生成部署方案，经隔离真实试跑与一次性令牌验证后才入库
- 100 款内置模板，多容器项目自动处理内部网络、启动顺序与密钥互通
- 粘贴 Compose 由 AI 仅修语法并安全转换为受限模板，不信任的原始 YAML 不直接执行
- 不修改 daemon.json、系统文件与防火墙，容器以只读、cap_drop ALL 运行

## 适用场景

- 在 NAS/家庭服务器上像装手机 App 一样安装和管理 Docker 应用
- 用一句话描述需求让 AI 找应用并验证后再安装
- 把现成 Compose YAML 转成模板入库统一管理
- 换设备时导出/导入配置迁移自定义应用

## 场景标签

 · 领域:运维/自托管工具

## 证据(README 行号)

> L10: 一个**通用**的自托管 Docker 应用商店：内置 **AI 助手**，输入项目名或一句需求，自动检索 Docker Hub / GitHub 的官方镜像与 Compose，生成可部署方案并经真实隔离试跑验证；也支持粘贴 Co
> L131: **AI 的判断不替代真实运行**。AI 不可用时报告会明确显示 `unavailable`，不会伪装成审核通过；若公开 Compose 证据充分，可使用确定性转换结果，否则返回失败。真实试跑失败或临时资源清理失败都不会签发令牌

## 星数曲线

```mermaid
xychart-beta
    title "chqmoon/EDock 星数(近 7 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 16 --> 47
    line [18, 30, 33, 41, 42, 45, 45]
```

2026-12-26 18 → 2027-01-02 45（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `d391f0e75a79` · [字段定义](../../DATASET.md)*
