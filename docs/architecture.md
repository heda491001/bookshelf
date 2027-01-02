# 系统架构

本文件写系统由哪些部分组成、为什么这样选。云资源和权限见 [infrastructure.md](infrastructure.md)，发布、备份和费用见 [deployment.md](deployment.md)，接口和后端模块见 [api.md](api.md)。

## 整体结构

```
手机浏览器 → IAP（登录）→ Cloud Run（一个容器：Vue 页面 + FastAPI）→ Firestore
```

- IAP 直接开在 Cloud Run 上，不需要负载均衡器。
- 后端验证 IAP 的签名，取得登录者的邮箱，再对应到账号。读写数据时始终限定在该账号内。
- 前端和后端放在同一个容器里，只部署一个服务。构建镜像时先用 Vite 生成前端的静态文件，再由 FastAPI 提供页面和接口。

## 技术选型

| 部分 | 使用 |
|---|---|
| 前端 | Vue、TypeScript、Vite，构建时用 Node.js 26 和 npm |
| 后端 | Python 3.14、FastAPI，依赖用 uv 管理 |
| 数据库 | Firestore 标准版 |
| 代码级测试 | 后端用 pytest，前端用 Vitest 和 Vue Test Utils |
| E2E 测试 | Playwright |
| 界面组件 | Reka UI，外观自己写。安装前再确认版本 |
| 云资源 | Terraform，由用户在 Cloud Shell 运行 |

其他版本在搭建时确定。所有依赖在安装前先列给用户确认。Node.js 和 Python 都在 Docker 里运行，不依赖电脑上安装的版本。

## 环境

| | 本地 | 测试 | 正式 |
|---|---|---|---|
| 运行方式 | Docker | Cloud Run | Cloud Run |
| 数据 | 虚构数据 | 虚构数据 | 真实数据 |
| 谁能访问 | 本机 | 平时只有管理员；对方要亲手试用时临时放行，看完收回 | 开了账号的人 |

测试和正式放在同一个 GCP 项目里，用以下方式隔开：

- 各有一个 Cloud Run 服务和一个 Firestore 数据库。
- 各用一个服务账号，只能访问自己环境的数据库和密钥。官方支持按数据库限制权限，做法见 [infrastructure.md](infrastructure.md)。
- 正式环境使用默认数据库，享受免费额度；测试环境使用另建的命名数据库，没有免费额度，按量付费。
- 程序启动时检查环境和数据库是否对应，不对应就拒绝启动。

本地环境的容器、命令和设置见 [development.md](development.md)。

## 本地与线上对照

| 项目 | 本地 | 线上 | 差别 | 在哪里验证 |
|---|---|---|---|---|
| 应用 | 平时开发时挂载代码；E2E 测试使用与线上相同方式构建的镜像 | 同一个 Dockerfile 构建的镜像 | 环境变量不同 | 本地，用 E2E 测试 |
| 登录 | 没有 IAP，使用模拟的登录者 | IAP | 真实登录和签名来源不同 | 签名验证的逻辑在本地测，真实登录在测试环境测 |
| 数据库 | Docker 里的 Firestore 模拟器 | Firestore | 模拟器不检查复合索引，事务行为和部分限制也不同，重启后数据清空 | 功能在本地测；索引和事务在测试环境测 |
| 关键信息 | 第 1 阶段本地不需要；以后有了放 `.env` | Secret Manager，第 1 阶段只有管理员邮箱 | 读取方式不同 | 测试环境 |

模拟登录只能在本地启用。线上如果检测到它被打开，程序必须拒绝启动。

## 数据库：Firestore

使用 Firestore 标准版。

- **自定义字段**：文档没有固定字段，适合保存用户自定义的内容。
- **搜索**：标准版的查询运算符里没有部分匹配。后端另存一份精简目录，搜索时读目录，在程序里统一写法并筛选，只把当前一页交给手机。手机上不保存书架。详见 [data-model.md](data-model.md)。
- **控制读取次数**：每读一份文档算一次，1000 条全部读一遍就是 1000 次。精简目录把它们放在一份文档里，读一次只算 1 次。估算一个人用得较多的一天约 740 次读，每天的免费额度是 5 万次。
- **索引**：模拟器不检查复合索引，本地通过不代表线上能用，新增或修改的查询必须在测试环境确认。
- **备份**：不做定时备份，数据结构升级前克隆一份；每月由用户导出一次 JSON 存到项目以外。见 [deployment.md](deployment.md#数据保护和恢复)。

费用（定价页默认地区的价格，东京的价格和每月估算见 [deployment.md](deployment.md#费用)）：

| | 免费额度（只给项目里的一个数据库） | 超出后 |
|---|---|---|
| 存储 | 1 GiB | 约 0.15 美元/GiB/月 |
| 读 | 每天 5 万次 | 0.03 美元/10 万次 |
| 写 | 每天 2 万次 | 0.09 美元/10 万次 |
| 删 | 每天 2 万次 | 0.01 美元/10 万次 |

测试数据库没有免费额度，但按虚构数据的用量，预计每月不到 1 美元。

### 考虑过的其他方案

| 方案 | 优点 | 缺点 |
|---|---|---|
| Neon 免费版 PostgreSQL | 搜索好实现，本地与线上一致，免费 | 在 GCP 之外，没有东京机房，免费版只能恢复到 6 小时内 |
| Cloud SQL PostgreSQL | 搜索好实现，在 GCP 内 | 不用时也收费，两套环境每月约 15 美元，存储另算 |

## 其他服务的费用

按几个人使用的规模，预计都在免费额度内；额度多数按结算账号合计，两套环境共用。

| 服务 | 每月免费额度 |
|---|---|
| Cloud Run（按请求计费） | 18 万 vCPU 秒、36 万 GiB 秒、200 万次请求；没有请求且最小实例为 0 时不收费 |
| Artifact Registry | 0.5 GiB 存储，超出约 0.10 美元/GiB。旧镜像要自动清理 |
| Secret Manager | 6 个有效密钥版本、1 万次读取 |
| GitHub Actions | 公开仓库使用标准运行器免费 |
| IAP | 保护 Google Cloud 上的应用免费 |

从东京流向互联网的流量不在 Cloud Run 的免费范围内，预计用量很小。

## 部署流程

1. 在本地 Docker 里跑完代码级测试和 E2E 测试，再创建 PR；PR 上自动运行代码级测试。详见 [testing.md](testing.md)。
2. 合并到 `main` 后，GitHub Actions 构建一次镜像，部署到测试环境。
3. 用户用 iPhone 在测试环境确认，不自动运行测试。
4. 用户在 GitHub 上手动放行，把**同一个镜像**部署到正式环境，不重新构建。

细节、退回和第一次上线的步骤见 [deployment.md](deployment.md)。GitHub Actions 通过 Workload Identity Federation 登录 GCP，不保存长期有效的服务账号密钥，并限制只有本仓库能使用。

## 上线前要做的数据库设置

打开到期自动删除（TTL），关闭精简目录等内容的自动索引。写在 Terraform 里，用户运行时对两个数据库一起设置，项目见 [infrastructure.md](infrastructure.md#数据库的一次性设置)。全新的数据库由管理员第一次登录时在网页上确认后写入版本号，见 [api.md](api.md)。

## 资料来源

2026-12-30 查阅：

- [Cloud Run 定价](https://cloud.google.com/run/pricing)、[Cloud SQL 定价](https://cloud.google.com/sql/pricing)、[Artifact Registry 定价](https://cloud.google.com/artifact-registry/pricing)、[Secret Manager 定价](https://cloud.google.com/secret-manager/pricing)、[IAP 定价](https://cloud.google.com/iap/pricing)
- [Firestore 定价](https://cloud.google.com/firestore/pricing)、[额度](https://docs.cloud.google.com/firestore/quotas)、[查询](https://docs.cloud.google.com/firestore/docs/query-data/queries)、[模拟器](https://docs.cloud.google.com/firestore/docs/emulator)、[备份](https://docs.cloud.google.com/firestore/docs/backups)
- 比较时参考：[Neon 方案](https://neon.com/docs/introduction/plans)、[Neon 地区](https://neon.com/docs/introduction/regions)
- [FastAPI 提供前端页面](https://fastapi.tiangolo.com/tutorial/frontend/)、[Vue 测试](https://vuejs.org/guide/scaling-up/testing.html)
- [GitHub Actions 费用](https://docs.github.com/en/billing/concepts/product-billing/github-actions)、[google-github-actions/auth](https://github.com/google-github-actions/auth)
