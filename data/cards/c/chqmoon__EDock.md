# chqmoon/EDock

⭐ 30 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/chqmoon/EDock) · [官网](https://hub.docker.com/r/stark324/edock) · 个人维护 · 中文 README

**自托管 Docker 应用商店：AI 检索验证后一键安装容器应用**

面向 NAS / Linux / Docker Desktop 主机的自托管 Docker 应用商店。内置 100 款模板覆盖 AI、影音、下载、数据库等分类，支持一键安装与容器管理；AI 路径下输入项目名或需求，服务端检索 Docker Hub / GitHub 元数据生成部署方案，经静态校验、AI 复核与目标主机隔离真实试跑后才允许入库。提供密码登录、目录白名单、cap_drop 等安全边界，安装前可编辑端口与路径，卸载区分保留数据与彻底清除两种模式。AI 为可选配置，未配置时仍可用手动模式但同样必须走真实验证。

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

- AI 检索 Docker Hub / GitHub 生成部署方案并经隔离真实试跑验证后入库
- 100 款内置模板，多容器项目自动处理网络、启动顺序与密钥互通
- 粘贴 Compose / 手动 JSON 均可由 AI 修语法或补全，显式字段原样锁定
- 隔离试跑使用随机临时 ID、独立网络与临时目录，结束后自动回收

## 适用场景

- 在 NAS 上像装手机 App 一样一键安装和管理 Docker 应用
- 用一句话描述需求，让 AI 检索镜像并生成可验证的部署方案
- 把现成 Compose YAML 转成模板入库并统一管理多容器项目
- 换 NAS 时导出/导入配置迁移自定义应用

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L10: 一个**通用**的自托管 Docker 应用商店：内置 **AI 助手**，输入项目名或一句需求，自动检索 Docker Hub / GitHub 的官方镜像与 Compose，生成可部署方案并经真实隔离试跑验证；也支持粘贴 Co
> L114: 1. 设置 → AI 自定义添加 → 填写兼容 OpenAI 的接口地址、模型名和 API Key。
> L131: **AI 的判断不替代真实运行**。AI 不可用时报告会明确显示 `unavailable`，不会伪装成审核通过；若公开 Compose 证据充分，可使用确定性转换结果，否则返回失败。真实试跑失败或临时资源清理失败都不会签发令牌

## 星数曲线

```mermaid
xychart-beta
    title "chqmoon/EDock 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 17 --> 31
    line [18, 30]
```

2026-12-26 18 → 2026-12-27 30（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `065699f618f2` · [字段定义](../../DATASET.md)*
