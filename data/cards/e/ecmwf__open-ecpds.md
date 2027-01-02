# ecmwf/open-ecpds

⭐ 12 · Java · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/ecmwf/open-ecpds) · [官网](https://ecmwf.github.io/open-ecpds/) · 组织维护

**ECMWF 开源数据管理平台：采集、分发与自助门户**

ECMWF 开发的开源数据管理平台，面向气象等数据运营场景，提供三大服务：数据采集（从远程提供方发现并获取数据）、数据分发（向远程站点分发数据产品）、数据门户（客户端上传/下载）。支持 FTP/FTPS、SFTP、HTTPS、WebDAV、S3、对象存储与 MQTT 协议，通过 Monitor Web 界面操作，附 iPhone 只读应用。内置只读 MCP 服务，AI 客户端（如 Claude Code）可经个人访问令牌以自然语言查询运行状态，所有读取调用被审计；服务自身不修改任何数据且无需模型提供方。提供 Docker standalone 镜像用于评估演示，生产部署另有安装与 Kubernetes 文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 采集/分发/门户三类数据服务，支持 FTP/FTPS、SFTP、HTTPS、WebDAV、S3、MQTT 等协议
- 只读 MCP 服务：AI 客户端经个人令牌查询状态、队列、主机与失败详情，调用被审计
- Monitor Web 界面与 iPhone 只读应用（含地图视图与独立助手）
- 文件检查器可预览 GRIB、BUFR、NetCDF、Parquet、PDF 等格式并展示位置地图

## 适用场景

- 自动化从远程数据提供方采集文件并分发到合作站点
- 通过自然语言向 AI 客户端查询传输失败与目的地延迟原因
- 为数据用户提供自助式上传下载门户与 MQTT 通知
- 本地容器化评估与演示数据平台运行

## 场景标签

 · 领域:数据基础设施/气象数据服务

## 证据(README 行号)

> L6: OpenECPDS is an open-source data management platform developed at
> L22: ask an AI client questions such as *"Which
> L41: Connect an AI command-line client, such as Claude Code, to the read-only
> L51: The service never changes anything and needs no model provider. A personal access

## 星数曲线

```mermaid
xychart-beta
    title "ecmwf/open-ecpds 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2027-01-01 12 → 2027-01-02 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `2b143dadfb8d` · [字段定义](../../DATASET.md)*
