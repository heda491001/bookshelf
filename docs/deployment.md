# 上线部署

状态：设计完成，还没有创建任何云资源。资源名、命令和变量名是初稿，搭建时验证。

- 系统结构见 [architecture.md](architecture.md)，数据怎么存见 [data-model.md](data-model.md)，测试见 [testing.md](testing.md)。
- 邮箱等关键信息怎么填，见 [填值手册](runbooks/secrets.md)。
- 标记：**【实测】** 表示官方文档没写清楚，搭建时试了才能确定。

## 一眼看懂

```
PR ──→ 自动跑代码级测试（没有任何 GCP 权限）
 │ 用户合并
 ▼
main ──→ 构建一次镜像 ──→ 自动部署到测试环境
                              │ 用户用 iPhone 确认，在 GitHub 上点“批准”
                              ▼
                         同一个镜像部署到正式环境
```

| 谁 | 做什么 |
|---|---|
| 用户 | 建 GCP 项目、运行 Terraform、填关键信息、合并 PR、批准上正式、升级数据结构 |
| GitHub Actions | 测试、构建、部署 |
| AI | 写代码、脚本和步骤，不操作云端 |

## 已定的内容

### 用户决定

| 内容 | 决定 |
|---|---|
| GCP 项目 | 用个人 Google 账号新建一个专用项目，不属于任何组织 |
| 建云资源 | 用 Terraform，代码放在本仓库，在浏览器的 Cloud Shell 里运行 |
| 关键信息 | 放 Secret Manager。Terraform 只建空的 Secret，值由用户按手册另外填 |
| 实例数 | 最小实例数为 0（缩容到零）。上线后用 iPhone 实测，觉得慢再把正式环境改为 1 |
| 网址 | 用 Cloud Run 自带的 `run.app` 网址 |
| 开账号 | IAP 和网站各加一次 |
| 备份 | 现在不做定时备份。只在升级数据结构前克隆一份，确认没问题后删除 |
| 费用 | 设每月预算提醒，另给 Cloud Run 设花费上限。金额不写在这里 |
| 依赖更新 | Dependabot 每月提一次，安全漏洞随时提 |

### 按常见做法替用户定的

| 内容 | 决定 | 理由 |
|---|---|---|
| 地区 | 全部用东京 `asia-northeast1` | 离使用者近。Firestore 的地区建好后不能改 |
| Cloud Run 规格 | 1 vCPU、512 MiB，并发数用默认的 80，按请求计费 | 几个人用足够，不够时改一个数字 |
| 最大实例数 | 正式 2，测试 1 | 限制程序失控时的费用 |
| GitHub 登录 GCP | 直接授权给 GitHub 的身份，不另建部署用的服务账号 | google-github-actions 的推荐做法，少一层权限 |
| 现成的 Action | 只用两个，固定到提交编号 | 别人的代码越少越安全 |
| 只改文档的合并 | 不构建、不部署 | 不用为改文档去批准上线 |
| 出错提醒 | 只对正式环境的错误日志发邮件，最多每小时一封 | 免费，不会刷屏 |
| 日志保留 | 默认的 30 天 | 不另收费 |
| 旧镜像 | 保留最近 10 个，其余满 30 天删除 | 够退回用，存储费很少 |

## 云资源

| 资源 | 测试 | 正式 |
|---|---|---|
| Cloud Run 服务 | `bookshelf-test` | `bookshelf-prod` |
| Cloud Run 作业（运行升级脚本） | `bookshelf-test-maint` | `bookshelf-prod-maint` |
| Firestore 数据库，标准版 | `bookshelf-test` | `(default)`，有免费额度 |
| 运行用的服务账号 | `bookshelf-test-run` | `bookshelf-prod-run` |
| Secret（管理员邮箱） | `bookshelf-test-admin-email` | `bookshelf-prod-admin-email` |

两套环境共用：

- 镜像仓库 `bookshelf`（Artifact Registry，Docker 格式）
- Workload Identity 池 `github` 和提供方 `bookshelf`
- 存放 Terraform 状态的私有存储桶
- IAP 的 OAuth 设置

命名规则：`bookshelf-<test 或 prod>-<用途>`。程序里的环境名仍是 `test` 和 `production`。两个数据库都打开删除保护。

### 程序需要的设置

| 变量 | 测试 | 正式 | 从哪里来 |
|---|---|---|---|
| `APP_ENV` | `test` | `production` | Terraform |
| `GOOGLE_CLOUD_PROJECT` | 项目 ID | 项目 ID | Terraform 运行时自动取得 |
| `FIRESTORE_DATABASE` | `bookshelf-test` | `(default)` | Terraform |
| `IAP_AUDIENCE` | 见下 | 见下 | Terraform 用项目编号拼出 |
| `ADMIN_EMAIL` | 管理员邮箱 | 管理员邮箱 | Secret Manager |

- `IAP_AUDIENCE` 的格式是 `/projects/<项目编号>/locations/asia-northeast1/services/<服务名>`。
- `MOCK_LOGIN` 和 `FIRESTORE_EMULATOR_HOST` 在线上不设置。
- 新版程序需要新设置时，先运行 Terraform，再合并代码。

## Terraform

### 为什么分成两层

Terraform 可以只建 Secret 而不写值。但 Cloud Run 启动时取不到值就起不来，所以中间要留出填值的一步：

```
infra/
├─ base/   # 第一层：启用 API、数据库、服务账号、空的 Secret、镜像仓库、GitHub 登录
└─ app/    # 第二层：Cloud Run 服务和作业、IAP 开关、出错提醒
```

顺序：运行 `base` → 用户按手册填值 → 运行 `app`。两层的状态分开存放。

### 仓库里不出现关键信息

| 信息 | 放在哪里 |
|---|---|
| 项目 ID | 不写进代码。Terraform 从 Cloud Shell 的 `GOOGLE_CLOUD_PROJECT` 取得 |
| 状态存储桶的名字 | 代码里留空，初始化时用 `-backend-config` 传入 |
| 管理员邮箱 | Secret Manager。代码里只有 Secret 的名字 |
| 有权登录的邮箱名单 | 只在 IAP 里，不由 Terraform 管理，也就不会被它改掉 |
| OAuth 客户端密钥 | 只在 IAP 里，不进代码和状态 |
| 收提醒的邮箱 | 在控制台建好通知渠道，Terraform 按名称引用 |
| 预算、付款账号 | 只在控制台设置 |

- Terraform **不读取** Secret 的值，所以值不会进入状态文件。
- 状态文件里仍有项目 ID 等信息，所以存储桶不公开，打开版本记录，只有用户能访问。
- `.gitignore` 加上 `.terraform/`、`*.tfstate*`、`*.tfvars`、`*.tfplan`。`.terraform.lock.hcl` 要提交，它用来固定插件版本。
- `plan` 的输出含项目 ID，不贴进 PR。

### 怎样运行

- 按官方步骤在 Cloud Shell 里安装 Terraform，版本在代码里写明。装在个人目录里，下次还在；个人目录 120 天不用会被清空，重装即可，没有需要另存的文件。
- 每次先 `plan` 看差异，再 `apply`。出现“删除”或“替换”数据库时必须停下。
- 镜像和流量由部署流程管理，Terraform 忽略这两项，不会把网站改回旧版。
- 数据库另设 `deletion_policy = "PREVENT"`：Terraform 一旦要删除数据库，就直接报错停止。

没有选 `gcloud` 脚本和手动操作：脚本不能先看差异，手动操作难以保证两套环境一致，也难重建。

## 权限

### 能不能限制到某个数据库

**能。** Firestore 支持用 IAM 条件把权限限定在一个数据库。程序通过客户端库访问，条件会生效；官方说明它不限制在控制台里查看，但只有用户能进控制台。

| 身份 | 能做什么 |
|---|---|
| `bookshelf-test-run` | 只读写数据库 `bookshelf-test`；只读测试的 Secret |
| `bookshelf-prod-run` | 只读写数据库 `(default)`；只读正式的 Secret |
| GitHub，测试环境的任务 | 推送镜像；更新测试的服务和作业 |
| GitHub，正式环境的任务 | 读镜像；查看测试服务；更新正式的服务 |
| 用户 | 项目所有者 |

- 数据库权限是 `roles/datastore.user` 加条件 `resource.name == "projects/<项目>/databases/<数据库>"`，不能删除数据库。
- GitHub 部署时用 `roles/run.developer`，只授予对应的服务，另需在对应的运行服务账号上有 `roles/iam.serviceAccountUser`。它不能直接读数据库，也不能改 IAP 名单。
- 能部署程序，就等于能间接以程序的身份读数据，所以上正式必须由人批准。
- 不使用权限很大的默认服务账号。
- 搭建后要试一次：测试环境的身份读正式数据库，必须被拒绝。**【实测】**

### GitHub 怎样登录 GCP

使用 Workload Identity Federation，不保存长期密钥。必须全部符合才能登录：

- 仓库和所有者的**数字编号**都是本项目的。名字可能被别人重新注册，编号不会
- 分支是 `main`
- 由 `push` 触发，即合并之后；PR 触发的一律拒绝

再按 GitHub 的“环境”分权限：只有进入 `production` 环境的任务才有正式环境的权限，而进入这个环境必须先由用户批准。因此批准之前，GitHub 上没有任何任务能碰到正式环境。

直接授权得到的登录凭证最长 10 分钟有效，所以先构建、再登录、再推送部署。如果某一步不支持直接授权，改为通过一个部署用的服务账号。**【实测】**

## GitHub Actions

### 两个流程

**PR 测试**：打开或更新 PR 时，用 `compose.yaml` 的测试容器跑全部代码级测试。只有读代码的权限，没有密钥，也不能登录 GCP。

**部署**：合并到 `main` 时运行。

1. 构建镜像，用提交编号做标签，推送，记下镜像的摘要（`sha256:…`）。
2. 用这个摘要部署到测试环境，并更新测试作业的镜像。
3. 在 `production` 环境等待批准，最长 30 天，过期就要重新运行。
4. 批准后，先核对要上线的镜像**正是测试环境现在运行的那个**。不是就报错停止，防止误批准旧版本。
5. 用同一个摘要部署到正式环境，并把流量切到它。

新版启动失败时，Cloud Run 继续用旧版，流程显示失败，GitHub 会发邮件。

### 手动放行

用 GitHub 环境的 Required reviewers。公开仓库在免费方案里可以使用。

| 设置 | `test` | `production` |
|---|---|---|
| 允许的分支 | 只有 `main` | 只有 `main` |
| 审批人 | 无 | 用户 |
| 禁止自己批准自己 | 不适用 | **不打开**，否则只有一个人时无法批准 |
| 管理员可以跳过 | 不适用 | 关闭 |

### 防止外部人员接触部署权限

- 别人的 PR 从自己的副本提交，拿不到密钥，也不符合上面的登录条件。
- 不使用 `pull_request_target`，它会让外来代码以本仓库的权限运行。
- 所有外部人员的 PR 都要用户点同意才会运行测试。
- `main` 只能通过 PR 修改，代码级测试必须通过，禁止强制推送和删除。不要求他人审核，因为只有一个人。

### 使用的 Action

| 名称 | 来源 | 用途 | 查阅时的大版本 |
|---|---|---|---|
| `actions/checkout` | GitHub 官方 | 取得代码 | v7 |
| `google-github-actions/auth` | Google 官方 | 登录 GCP | v3 |

- 构建、推送、部署直接用运行器自带的 Docker 和 Google Cloud CLI，不用 `deploy-cloudrun` 等其他 Action。
- 固定到完整的提交编号，旁边用注释写版本，Dependabot 会更新。仓库设置里只允许这两个，并要求固定提交编号。
- GitHub 现在更推荐用锁定文件。它能锁定 Action 间接使用的其他 Action，但要多装一个工具；只用两个 Action 时没有必要，以后增多再换。

### 日志是公开的

公开仓库的运行日志任何人都能看。项目 ID 和项目编号存为 GitHub 的环境密钥，日志里会自动遮住。程序和脚本不输出邮箱或书架内容。

## 登录（IAP）

### 开启

1. Terraform 在两个服务上打开 IAP，并允许 IAP 调用服务。
2. 个人项目第一次要由用户在控制台设置：同意画面的用户类型选 **External**，再让 IAP 自动生成 OAuth 客户端。不要选 Personal，它只允许创建者自己登录，而且选了不能改。
3. 把应用发布为“正式”（In production）。IAP 只取得邮箱等基本信息，按文档不需要审核，也不显示警告。**【实测】**

- Terraform 第一次打开 IAP 可能提示要先去控制台设置；如果失败，先在控制台打开，再运行一次 Terraform。**【实测】**
- 两个服务能否共用一个 OAuth 客户端：文档写了可以在项目一级设置。不行就各生成一个。**【实测】**

### 给新账号放行

1. 管理员在网站里加邮箱。
2. 网站显示写好的命令，管理员复制到 Cloud Shell 运行：

```bash
gcloud iap web add-iam-policy-binding \
  --member=user:<对方的邮箱> \
  --role=roles/iap.httpsResourceAccessor \
  --region=asia-northeast1 \
  --resource-type=cloud-run \
  --service=bookshelf-prod
```

几分钟内生效。收回时把 `add` 换成 `remove`。网站里停用或到期后立刻不能用，IAP 里可以以后再清理。

- 测试环境的 IAP 只放行管理员。
- 考虑过让所有 Google 账号都通过 IAP，只由网站判断：能省一步，但少一层保护，没有采用。
- 也没有让网站自动改 IAP 名单：那样网站要有修改登录权限的权力，出漏洞时危险更大。

### 登录多久过期

IAP 的登录跟着浏览器里的 Google 登录走：没有退出 Google 就一直有效，文档没有给出固定天数。不另设重新登录的时间。iPhone 上的 Chrome 实际多久要重新登录：**【实测】**。

登录失效时，页面里的后台请求会得到 401。前端的请求要带 `X-Requested-With: XMLHttpRequest`，收到 401 后刷新页面重新登录，并尽量不丢正在填写的内容。

## 网址

格式是 `https://<服务名>-<项目编号>.asia-northeast1.run.app`。加书签或放到 iPhone 主屏幕后不用再输入。

| 方案 | 费用 | 麻烦程度 |
|---|---|---|
| 自带网址（采用） | 免费 | 不用维护 |
| 自己的域名，用 Cloud Run 域名映射 | 域名费 | 仍是预览版，官方说明有延迟问题，不建议正式使用 |
| 自己的域名，用负载均衡器 | 域名费，加每月约 18 美元起 | 设置多，IAP 也要重新设置 |

以后可以换域名，数据不受影响。

## 第一次打开要等多久

缩容到零后，第一次打开要等新实例启动。估计 2～6 秒，没有实测。Cloud Run 可能在空闲后保留实例最多 15 分钟，这段时间里再打开不用等。

| 正式环境的最小实例数 | 每月费用 | 第一次打开 |
|---|---|---|
| 0（采用） | 通常为 0 | 要等启动 |
| 1 | 最多约 10 美元 | 一般不用等 |

费用按空闲时 1 vCPU、512 MiB 计算：CPU 约 6.5 美元，内存约 3.2 美元，没有扣除免费额度。

- 打开启动加速（startup CPU boost）；程序启动时不做多余的事，不读书架。
- 上线后连续几天在店里实测。改为 1 时，改 Terraform 里的一个数字，同时调高预算和花费上限。

## 数据保护和恢复

### 现在有什么、没有什么

| 情况 | 能否找回 |
|---|---|
| 用户误删条目或整套 | 能，30 天内从回收站恢复 |
| 程序出错弄坏数据，**1 小时内**发现 | 能，克隆出之前某一分钟的样子 |
| 同上，**超过 1 小时**才发现 | **不能** |
| 误删整个数据库 | 有删除保护，要先手动关闭才删得掉 |
| 升级数据结构失败 | 能，用升级前克隆的那份 |

用户可以随时在网站里导出 JSON 自己保存。第 1 阶段没有导入功能，它只能保住内容，不能一键恢复。

以后想要更多保护时，改几行 Terraform 就能打开，不影响已有数据。按 50 MB 数据估算，三项全开每月约 0.05 美元：7 天内恢复到任意一分钟、每天备份、每周备份（最多保留 14 周）。

### 克隆一份

Firestore 的定时备份只能每天或每周运行，不能随时手动备份，所以升级前用克隆。时间必须是整分钟，并且在过去 1 小时内：

```bash
gcloud firestore databases clone \
  --source-database="projects/${GOOGLE_CLOUD_PROJECT}/databases/(default)" \
  --snapshot-time="$(date -u +%Y-%m-%dT%H:%M:00.00Z)" \
  --destination-database="backup-$(date -u +%Y%m%d)"
```

- 50 MB 克隆一次约 0.013 美元，保存一个月约 0.006 美元。
- 两套环境的程序都没有权限访问克隆出来的数据库。
- 新版正常使用一周后，由用户删除。

### 恢复

程序规定正式环境只能连默认数据库，所以要把数据放回 `(default)`。由用户在 Cloud Shell 执行，AI 到时按实际情况给出完整命令：

1. 先查看克隆的那份，确认内容正确。没有确认就不做下一步。
2. 关闭默认数据库的删除保护，删除默认数据库。**删除不能撤销。**
3. 等 5 分钟以上，同一个名字才能再用。
4. 把克隆的那份再克隆到 `(default)`。
5. 运行 Terraform，重新打开删除保护，并确认到期删除和索引设置都在。
6. 退回对应的旧版程序，解除“正在升级”，登录检查。

期间网站不能用。重建的默认数据库是否仍有免费额度、到期删除设置是否会保留，文档没有写。**【实测】**

**演练**：没有定时备份，所以不定期演练。第一次升级正式数据之前，先在测试数据库上把“克隆、删除、恢复”完整做一遍。

## 退回上一版

### 数据结构没变

在 Cloud Run 控制台的“修订版本”里，把流量切回上一个版本，几秒到几分钟生效，不用重新构建。也可以用命令：

```bash
gcloud run services update-traffic bookshelf-prod \
  --region=asia-northeast1 --to-revisions=<上一个版本的名字>=100
```

退回后流量会固定在旧版。下次部署时，流程会自动切到新版。

### 数据结构已经升级

旧程序不认识新数据，不能只退程序。它会发现版本号不一致，只显示“正在升级”，不会写坏数据。选一种：

- **修好再发新版**：问题不大时优先用这种，数据不丢。
- **连数据一起退回**：按“恢复”操作。升级之后新记的内容会丢失，先导出 JSON 留底。

## 升级数据结构的上线顺序

只增加新字段、旧数据不用动时，不需要这些步骤，照常部署。

**测试环境**

1. 合并后，新版自动部署到测试环境，显示“正在升级”。
2. 用户运行测试作业，升级测试数据，然后用 iPhone 确认。

**正式环境**，期间网站暂停使用：

3. 用户把正式作业换成同一个镜像。
4. 运行作业的“开始升级”，网站只显示“正在升级”，不再读写。
5. 等 1 分钟以上，再克隆正式数据库，等它完成。克隆的时间是整分钟，不等的话会取到标记之前的样子，漏掉最后几十秒的记录。
6. 运行作业的“执行升级”。中断了就再运行一次。
7. 在 GitHub 上批准，部署新版。版本号一致后自动恢复使用。
8. 用 iPhone 检查。出问题就按上一节处理。
9. 正常使用一周后，删除克隆的那份。

与 [data-model.md](data-model.md) 的差别：那里是先备份再标记“正在升级”。这里改为**先标记、再备份**，否则备份之后、标记之前记下的内容，退回时会丢失。因此脚本要分成“开始”“执行”“取消”三个动作；克隆的那份里带着“正在升级”的标记，恢复后用“取消”解除。

升级脚本放在同一个镜像里，由 Cloud Run 作业运行，使用对应环境的身份。这样用户的电脑不用连接正式数据库。

## 数据库的一次性设置

都写在 Terraform 的 `base` 层，对两个数据库各做一次：

- [ ] `items` 的 `purgeAt`：打开到期删除，关闭自动索引
- [ ] `sets` 的 `purgeAt`：打开到期删除，关闭自动索引
- [ ] `items` 的 `values`：关闭自动索引
- [ ] `items` 的 `aliases`：关闭自动索引
- [ ] `catalog` 的全部内容（`*`）：关闭自动索引

`sets` 的 `purgeAt` 在数据设计里只要求打开到期删除；这里顺便关闭索引，因为不会用它查询。到期删除开启后可能要十分钟以上才生效。不需要复合索引。

全新数据库的版本号和管理员账号，由后端设计负责：管理员第一次登录时在网页上确认一次。部署方面只提供 `ADMIN_EMAIL`，不另外运行脚本。

## 旧镜像清理

在 Artifact Registry 设清理规则：满 30 天的删除，但最近 10 个始终保留。由 Google 在后台执行，约一天内生效。第一次先用试运行模式，确认不会误删再打开。

正在运行的版本不受影响，Cloud Run 自己留有一份镜像。

## 费用

按几个人使用估算，东京价格，2027-01-02 查阅：

| 项目 | 每月估算 |
|---|---|
| Cloud Run | 0，在免费额度内 |
| Firestore 正式 | 0，在免费额度内 |
| Firestore 测试 | 不到 0.05 美元 |
| 镜像存储，按 1～2 GiB | 约 0.05～0.15 美元 |
| Secret Manager，2 个有效版本 | 0，6 个以内免费 |
| 日志、出错提醒 | 0 |
| 流向互联网的流量 | 很少，单价没有核对 |
| **合计** | **不到 1 美元** |

Firestore 的东京价格与 [architecture.md](architecture.md) 里写的默认地区略有不同：读 0.038、写 0.115、删 0.013 美元/10 万次，存储 0.115 美元/GiB/月。

### 预算提醒和花费上限

两个都由用户在控制台设置，金额不公开。

| | 预算提醒 | 花费上限 |
|---|---|---|
| 范围 | 整个项目 | 只有 Cloud Run，Firestore 不支持 |
| 到了以后 | **只发邮件，不会停止扣费** | 自动暂停 Cloud Run，网站打不开 |
| 恢复 | 不适用 | 下月自动恢复，或手动解除，最多约 1 小时 |

- 账单数据有延迟，收到邮件时可能已经超了。预算提醒设在 50%、80%、100%。
- 花费上限按没有扣除免费额度的原价计算，会比账单先到。测试和正式在同一个项目，会一起暂停。
- 已经存着的数据、镜像仍然收费。
- 没有使用“超预算自动解除付款账号”的做法：官方警告它会停掉全部资源，并可能造成无法恢复的删除。

## 监控和日志

| 情况 | 怎样知道 |
|---|---|
| 部署失败 | GitHub 发邮件；旧版继续运行 |
| 网站返回 500 类错误，或程序记下错误 | Cloud Logging 发邮件，只针对正式环境，最多每小时一封 |
| 费用异常 | 预算提醒邮件 |
| 整个网站打不开 | 没有自动检查，使用时发现 |

- 没有用 Google 的定时访问检查：不登录就只能看到 IAP 的登录页，网站坏了也会显示正常，而且会不断唤醒实例。
- 官方预告最早 2027 年 9 月起对提醒规则收费，按指标数量计算。这里用的是按日志内容触发的规则，按现在的说明不含指标；收费前再查一次。
- 日志里不写邮箱、书名、搜索词。Cloud Run 会自动记录网址，所以搜索词不能放在网址里。

## 依赖和基础镜像更新

- **Dependabot**，免费：每月检查一次 Python（uv）、npm、Docker 镜像、`compose.yaml`、GitHub Actions、Terraform，同类合成一个 PR。安全漏洞随时单独提。
- 基础镜像写明版本和摘要，这样系统补丁也会变成一个 PR。
- Python、Node.js 的大版本不自动提，另外讨论。
- Playwright 的镜像和 npm 包必须同版本，由 AI 合在一个 PR 里更新。
- 每个更新 PR：AI 说明改了什么，在本地跑完全部检查和 E2E，用户合并，在测试环境确认后再放行。
- Dependabot 对固定了提交编号的 Action 不发漏洞警告，所以靠每月的更新。

## 首次上线步骤

前提：第 1 阶段的代码、Dockerfile 和 `infra/` 已写好并通过测试。命令由 AI 到时按实际代码给出。

### 一、准备 GCP（用户，约做一次）

1. 用个人 Google 账号新建项目，绑定付款方式。项目 ID 不要含姓名。
2. 设置预算提醒和 Cloud Run 花费上限。启用 Cloud Run 之前如果选不到它，放到第 6 步之后做。
3. 在 Cloud Shell 安装 Terraform，取得仓库代码，建状态存储桶。
4. 运行 `infra/base`。
5. 按[填值手册](runbooks/secrets.md)填管理员邮箱；在控制台建收提醒的通知渠道。
6. 运行 `infra/app`。这时网站还是一个占位页面。
7. 设置 IAP 的同意画面和 OAuth 客户端，给自己放行两个服务。
8. 确认：自己能看到占位页面，没放行的账号看不到。

### 二、准备 GitHub（用户）

9. 建 `test` 和 `production` 两个环境，按上面的表设置，并按手册填入项目 ID 和项目编号。
10. 设置 `main` 的保护、允许的 Action、外部 PR 需要同意；打开 Dependabot。

### 三、第一次部署

11. 用户合并部署流程的 PR。
12. 自动：构建镜像，部署到测试环境。
13. 用户登录测试环境，在网页上确认初始化，然后做第一次的检查：
    - 没放行的账号进不去
    - 数据库的一次性设置都已生效
    - 测试环境的身份读不到正式数据库
    - 各功能在 iPhone 上正常；第一次打开要等几秒
14. 用户在 GitHub 上批准。
15. 自动：同一个镜像部署到正式环境。
16. 用户登录正式环境，确认初始化，开始录入。

### 以后每次上线

合并 PR（用户）→ 构建并部署到测试环境（自动）→ iPhone 确认（用户）→ 批准（用户）→ 部署到正式环境（自动）。

## 搭建时实测的清单

- 第一次打开的等待时间；iPhone 上的 Chrome 多久要重新登录
- GitHub 直接授权能否完成推送镜像、部署、更新作业
- 部署新镜像后，IAP 开关和 Secret 设置是否保持不变
- Terraform 首次打开 IAP 是否需要先去控制台；两个服务能否共用 OAuth 客户端
- OAuth 应用发布后，其他账号登录是否显示警告
- 占位镜像能否通过启动检查
- 测试身份访问正式数据库会被拒绝
- 花费上限是否把免费额度内的用量也算进去，平时会不会误触发
- 恢复后的默认数据库是否仍有免费额度、到期删除设置是否保留

## 资料来源

2027-01-02 查阅：

- IAP：[在 Cloud Run 上启用](https://docs.cloud.google.com/run/docs/securing/identity-aware-proxy-cloud-run)、[OAuth 客户端](https://docs.cloud.google.com/iap/docs/custom-oauth-configuration)、[会话](https://docs.cloud.google.com/iap/docs/sessions-howto)、[签名](https://docs.cloud.google.com/iap/docs/signed-headers-howto)、[访问管理](https://docs.cloud.google.com/iap/docs/managing-access)、[应用的用户类型和发布状态](https://support.google.com/cloud/answer/15549945)
- Firestore：[按数据库限制权限、克隆、删除](https://docs.cloud.google.com/firestore/native/docs/manage-databases)、[备份](https://docs.cloud.google.com/firestore/native/docs/backups)、[恢复到某一时刻](https://docs.cloud.google.com/firestore/native/docs/pitr)、[克隆命令](https://docs.cloud.google.com/sdk/gcloud/reference/firestore/databases/clone)、[到期删除](https://docs.cloud.google.com/firestore/native/docs/ttl)、[地区](https://docs.cloud.google.com/firestore/native/docs/locations)、[定价](https://cloud.google.com/firestore/pricing)
- Cloud Run：[定价](https://cloud.google.com/run/pricing)、[地区](https://docs.cloud.google.com/run/docs/locations)、[自动伸缩](https://docs.cloud.google.com/run/docs/about-instance-autoscaling)、[最小实例](https://docs.cloud.google.com/run/docs/configuring/min-instances)、[并发](https://docs.cloud.google.com/run/docs/about-concurrency)、[启动加速](https://docs.cloud.google.com/run/docs/configuring/services/cpu)、[退回和流量](https://docs.cloud.google.com/run/docs/rollouts-rollbacks-traffic-migration)、[部署](https://docs.cloud.google.com/run/docs/deploying)、[作业](https://docs.cloud.google.com/run/docs/create-jobs)、[使用 Secret](https://docs.cloud.google.com/run/docs/configuring/services/secrets)、[自定义域名](https://docs.cloud.google.com/run/docs/mapping-custom-domains)
- 其他 GCP：[Workload Identity Federation](https://docs.cloud.google.com/iam/docs/workload-identity-federation-with-deployment-pipelines)、[镜像清理](https://docs.cloud.google.com/artifact-registry/docs/repositories/cleanup-policy)、[镜像仓库定价](https://cloud.google.com/artifact-registry/pricing)、[Secret Manager 定价](https://cloud.google.com/secret-manager/pricing)、[负载均衡定价](https://cloud.google.com/load-balancing/pricing)、[预算](https://docs.cloud.google.com/billing/docs/how-to/budgets)、[花费上限](https://docs.cloud.google.com/billing/docs/how-to/budgets-spend-caps)、[解除付款账号的警告](https://docs.cloud.google.com/billing/docs/how-to/disable-billing-with-notifications)、[日志和监控定价](https://cloud.google.com/stackdriver/pricing)、[日志提醒](https://docs.cloud.google.com/logging/docs/alerting/log-based-alerts)、[Cloud Shell](https://docs.cloud.google.com/shell/docs/how-cloud-shell-works)
- Terraform：[在 Google Cloud 上安装](https://docs.cloud.google.com/docs/terraform/install-configure-terraform)、[后端设置](https://developer.hashicorp.com/terraform/language/backend)、[敏感信息](https://developer.hashicorp.com/terraform/language/manage-sensitive-data)、[插件设置](https://registry.terraform.io/providers/hashicorp/google/latest/docs/guides/provider_reference)、[Secret](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/secret_manager_secret)、[Firestore 字段](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/firestore_field)、[Firestore 数据库](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/firestore_database)
- GitHub：[环境和审批](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments)、[审批操作](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/review-deployments)、[时间限制](https://docs.github.com/en/actions/reference/limits)、[OIDC](https://docs.github.com/en/actions/reference/security/oidc)、[安全使用](https://docs.github.com/en/actions/reference/security/secure-use)、[锁定文件](https://docs.github.com/en/actions/concepts/security/workflow-dependency-lockfiles)、[外部 PR 的设置](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository)、[Dependabot 支持范围](https://docs.github.com/en/code-security/dependabot/ecosystems-supported-by-dependabot/supported-ecosystems-and-repositories)、[运行器自带的工具](https://github.com/actions/runner-images/blob/main/images/ubuntu/Ubuntu2404-Readme.md)、[google-github-actions/auth](https://github.com/google-github-actions/auth)
