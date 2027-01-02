# 基础设施

状态：设计完成，还没有创建任何云资源，也没有写 Terraform 代码。资源名和文件名是初稿，搭建时验证。

- 本文件写：有哪些云资源、怎样连接、谁有什么权限、Terraform 怎样组织、坏了怎么恢复。
- 怎样发布、退回、备份、第一次上线，以及费用，见 [deployment.md](deployment.md)。
- 关键信息怎么填，见 [填值手册](runbooks/secrets.md)。程序结构见 [architecture.md](architecture.md)，数据见 [data-model.md](data-model.md)。
- **【实测】** 表示官方文档没写清楚，搭建时试了才能确定。

## 已定的内容

### 用户决定（2027-01-02）

| 内容 | 决定 | 代价 |
|---|---|---|
| 改云上的设置 | 先改测试环境，确认后再改正式环境 | 每次多运行一遍命令 |
| 管理账号 | 不加第二个管理员，只加强现有账号：打开两步验证，保存好备用验证码和恢复方式 | Google 停用账号时没有退路 |
| 项目外的留底 | 每月在网站里导出一次 JSON，存到项目以外的地方 | 要自己记得；最多丢一个月；恢复时要另写导入程序 |
| 测试环境谁能登录 | 平时只有管理员。给别人看时用管理员的手机打开；对方想亲手试时临时放行，看完收回 | 临时放行的人看到的是空书架 |

项目、地区、两套环境放在同一个项目、IAP、不做定时备份等，见 [deployment.md](deployment.md#已定的内容)。

### 按常见做法替用户定的

| 内容 | 决定 | 理由 |
|---|---|---|
| GitHub 部署的身份 | 测试、正式各建一个部署用的服务账号，GitHub 临时借用它 | Google 写明 Cloud Run 不支持直接授权。取代部署设计原来的“直接授权” |
| 网络 | 不建 VPC、负载均衡、Cloud Armor、固定 IP | 现在都用不上，见“网络” |
| 区分两套环境 | `app` 层用 Terraform 的 workspace，同一份代码，状态分开 | 不用复制代码，也能先测试后正式 |
| 两层之间传值 | 按统一的命名规则找，不读另一层的状态 | 少一处依赖 |
| Terraform 代码检查 | 在本地的 `check` 里做，不在 PR 上运行 | 与“PR 上只运行代码级测试”的决定一致 |
| 防止误删项目 | 给项目加“禁止删除”的锁（lien） | 没有定时备份，误删项目的损失最大 |
| Secret 的存放地区 | 只放东京 | 与其他数据一致 |

## 整体图

```mermaid
flowchart LR
  phone["手机浏览器"] -->|HTTPS| iap["IAP：检查登录"]

  subgraph gcp["GCP 项目（东京）"]
    iap --> run["Cloud Run 服务<br/>页面 + 接口"]
    run --> db[("Firestore")]
    job["Cloud Run 作业<br/>升级数据结构"] --> db
    secret["Secret Manager<br/>管理员邮箱"] -->|启动时读取| run
    registry["Artifact Registry<br/>镜像"] --> run
    registry --> job
    run --> log["Cloud Logging"]
    job --> log
  end

  log -->|只有正式环境的错误| mail["提醒邮件"]
  github["GitHub Actions"] -->|推送镜像| registry
  github -->|部署| run
  owner["用户<br/>Cloud Shell"] -->|Terraform| gcp
  owner -->|手动运行| job
```

测试和正式各有一套服务、作业、数据库和 Secret，图里只画了一套。镜像仓库两套共用。

### 一次请求经过哪里

1. 手机打开 `run.app` 网址。HTTP 会自动转到 HTTPS，加密由 Google 处理。
2. IAP 检查有没有登录、在不在放行名单里。没通过的请求到不了程序。
3. IAP 附上签名，把请求交给 Cloud Run。没有正在运行的实例时，先启动一个。
4. 程序验证签名，用邮箱找到账号，只在这个账号里读写 Firestore。细节见 API 设计。
5. 返回结果。访问记录和程序日志自动进入 Cloud Logging。

### 一次部署经过哪里

1. 合并到 `main`，GitHub Actions 构建镜像。
2. GitHub 证明“我是这个仓库、`main` 分支、`test` 环境”，换到测试部署账号的短期凭证。
3. 推送镜像，更新测试的服务和作业。
4. 用户在 GitHub 上批准后，才能换到正式部署账号的凭证，把同一个镜像部署到正式环境。

详细步骤见 [deployment.md](deployment.md#github-actions)。

## 资源总表

命名规则：`bookshelf-<test 或 prod>-<用途>`。程序里的环境名仍是 `test` 和 `production`。除特别写明外，都在东京 `asia-northeast1`。

### 每套环境各一份

| 资源 | 测试 | 正式 | 关键设置 | 谁建 |
|---|---|---|---|---|
| Firestore 数据库，标准版 | `bookshelf-test` | `(default)` | 打开删除保护；地区不能改 | `base` |
| 运行用的服务账号 | `bookshelf-test-run` | `bookshelf-prod-run` | 不建密钥 | `base` |
| 部署用的服务账号 | `bookshelf-test-deploy` | `bookshelf-prod-deploy` | 不建密钥 | `base` |
| Secret（管理员邮箱） | `bookshelf-test-admin-email` | `bookshelf-prod-admin-email` | 只放东京；值由用户填 | `base` |
| Cloud Run 服务 | `bookshelf-test` | `bookshelf-prod` | 打开 IAP；规格和实例数见 [deployment.md](deployment.md#按常见做法替用户定的) | `app` |
| Cloud Run 作业 | `bookshelf-test-maint` | `bookshelf-prod-maint` | 用对应的运行账号；不自动运行 | `app` |
| 出错提醒规则 | 无 | `bookshelf-prod-errors` | 每小时最多一封 | `app` |

### 两套共用

| 资源 | 名称 | 关键设置 | 谁建 |
|---|---|---|---|
| 启用的 API | 见下面的清单 | 删掉代码时不自动停用 | `base` |
| 镜像仓库 | `bookshelf` | Docker 格式；自动清理旧镜像 | `base` |
| Workload Identity 池和提供方 | `github`、`bookshelf` | 只认本仓库，条件见“GitHub 怎样登录”；不分地区 | `base` |
| 项目锁 | 由 GCP 生成名称 | 禁止删除项目 | `base` |
| Terraform 状态存储桶 | 不写进仓库 | 不公开；打开版本记录 | 用户，控制台或命令 |
| IAP 的 OAuth 设置 | 不适用 | External；不分地区 | 用户，控制台 |
| IAP 放行名单 | 不适用 | 每个服务一份 | 用户，命令 |
| 收提醒的通知渠道 | 搭建时定 | 一个邮箱 | 用户，控制台 |
| 预算提醒、花费上限 | 不适用 | 金额不公开 | 用户，控制台 |
| GitHub 的两个环境、分支保护 | `test`、`production` | 见 [deployment.md](deployment.md#手动放行) | 用户，GitHub |

### 依赖和误删的后果

| 资源 | 先要有 | 误删会怎样 | 怎样恢复 |
|---|---|---|---|
| 正式数据库 | API | **数据丢失**，没有定时备份 | 1 小时内出错可以克隆；整个删掉后没有找到恢复的办法 |
| 测试数据库 | API | 虚构数据丢失 | 重建后重新初始化 |
| 运行账号 | API | 网站读不到数据 | 运行 `base` 和 `app` |
| 部署账号、身份池 | API | 不能部署，网站不受影响 | 运行 `base`。同名的池 30 天内不能重建，要先恢复被删的那个 |
| Secret | API | 现有实例继续运行，新实例启动失败 | 运行 `base`，重新填值 |
| Cloud Run 服务 | 以上各项和镜像 | 网站打不开，数据还在 | 运行 `app`，重新放行 IAP，再部署 |
| 镜像仓库 | API | 正在运行的版本不受影响，不能退回旧版 | 运行 `base`，重新构建 |
| 状态存储桶 | 无 | 网站不受影响，Terraform 不认得已有资源 | 从版本记录找回，或逐个导入 |
| IAP 放行名单 | Cloud Run 服务 | 被删掉的人登录不了 | 重新放行，名单以网站里的账号为准 |
| 整个项目 | 无 | **全部停止** | 30 天内可以恢复项目，但存储桶、镜像可能更早就删掉了。过期后只剩导出的 JSON |

Terraform 的删除保护只拦 Terraform 自己，拦不住在控制台里手动删除。数据库的删除保护和项目锁则两种都拦。

### 要启用的 API

| API | 用途 |
|---|---|
| `serviceusage.googleapis.com`、`cloudresourcemanager.googleapis.com` | Terraform 启用其他 API、读取项目信息、设置权限 |
| `iam.googleapis.com` | 服务账号、身份池 |
| `sts.googleapis.com`、`iamcredentials.googleapis.com` | GitHub 换取短期凭证 |
| `run.googleapis.com` | 服务和作业 |
| `iap.googleapis.com` | 登录 |
| `firestore.googleapis.com` | 数据库 |
| `secretmanager.googleapis.com` | 关键信息 |
| `artifactregistry.googleapis.com` | 镜像 |
| `logging.googleapis.com`、`monitoring.googleapis.com` | 日志和提醒 |
| `storage.googleapis.com` | Terraform 状态 |

- 前两个由用户在运行 `base` 之前先启用，否则 Terraform 无法开始。
- 不启用 Compute Engine，所以不会出现权限很大的默认服务账号。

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

### 数据库的一次性设置

都写在 `base` 层，对两个数据库各做一次：

- [ ] `items` 的 `purgeAt`：打开到期删除，关闭自动索引
- [ ] `sets` 的 `purgeAt`：打开到期删除，关闭自动索引
- [ ] `items` 的 `values`：关闭自动索引
- [ ] `types` 的 `fields`：关闭自动索引
- [ ] `templates` 的 `fields`：关闭自动索引
- [ ] `catalog` 的全部内容（`*`）：关闭自动索引

`sets` 的 `purgeAt` 在数据设计里只要求打开到期删除；这里顺便关闭索引，因为不会用它查询。到期删除开启后可能要十分钟以上才生效。不需要复合索引。

## 网络

| 部分 | 做法 |
|---|---|
| 入口 | 允许来自互联网的请求（ingress 为 `all`），由 IAP 拦住没放行的人。设成只限内部的话，手机也打不开 `run.app` 网址 |
| 直接调用 | 只有 IAP 能调用 Cloud Run 服务，不对所有人开放 |
| HTTPS | Cloud Run 自带证书，HTTP 自动转到 HTTPS，不用维护 |
| 出口 | 用 Cloud Run 默认的方式，出口 IP 不固定。程序会访问 Firestore 和 Google 公布的 IAP 公钥 |

下面这些都不用：

| 不用的东西 | 它是做什么的 | 为什么不用 | 什么时候再考虑 |
|---|---|---|---|
| VPC | 云上的私有网络 | 没有虚拟机或只能内部访问的数据库，Firestore 本来就通过 Google 的接口访问 | 以后用了只能从内部访问的服务 |
| 负载均衡器 | 接收请求再转给后面的服务 | IAP 可以直接开在 Cloud Run 上；而且每月要约 18 美元 | 想用自己的域名 |
| Cloud Armor | 拦截攻击流量 | 我们的用法要先有负载均衡器；没登录的请求已被 IAP 拦住，另有最大实例数和花费上限 | 真的遇到攻击 |
| 固定出口 IP | 让对方认出请求来自我们 | 没有要求登记 IP 的外部服务；做法是另加 VPC 和 Cloud NAT | 外部数据源要求时 |
| CDN | 在各地缓存文件 | 使用者少，都离东京近 | 不打算用 |

## 身份和权限

### 总表

| 身份 | 角色 | 范围 | 用来做什么 |
|---|---|---|---|
| 用户 | 所有者 | 项目 | 运行 Terraform、填值、放行、手动运行作业 |
| `bookshelf-<环境>-run` | `roles/datastore.user` | 项目，**加条件限定到自己的数据库** | 读写数据 |
| | `roles/secretmanager.secretAccessor` | 自己环境的 Secret | 读管理员邮箱 |
| `bookshelf-test-deploy` | `roles/artifactregistry.writer` | 镜像仓库 | 推送镜像 |
| | `roles/run.developer` | 测试的服务和作业 | 部署 |
| | `roles/iam.serviceAccountUser` | `bookshelf-test-run` | 让程序以这个身份运行 |
| `bookshelf-prod-deploy` | `roles/artifactregistry.reader` | 镜像仓库 | 部署时读取镜像 |
| | `roles/run.viewer` | 测试的服务 | 核对镜像是不是测试过的那个 |
| | `roles/run.developer` | 正式的服务 | 部署 |
| | `roles/iam.serviceAccountUser` | `bookshelf-prod-run` | 同上 |
| GitHub 的 `test`、`production` 环境 | `roles/iam.workloadIdentityUser` | 各自对应的部署账号 | 借用部署账号 |
| IAP 的服务代理（Google 管理） | `roles/run.invoker` | 两个服务 | 把通过检查的请求交给程序 |
| 放行的人 | `roles/iap.httpsResourceAccessor` | 对应的服务 | 打开网站 |
| Cloud Run 的服务代理（Google 管理） | 启用 API 时自动得到 | 项目 | 取镜像、启动实例 |
| PR 测试 | 无 | 无 | 不登录 GCP |

数据库的条件是 `resource.name == "projects/<项目>/databases/<数据库>"`。官方说明它不限制在控制台里查看，但只有用户能进控制台。搭建后要试一次：测试环境的身份读正式数据库，必须被拒绝。**【实测】**

### 按最小权限核对的结果

和部署设计原来的写法对照：

- **改了一处**：GitHub 不再直接拿 Cloud Run 的权限，改为借用部署账号。Google 的[支持列表](https://docs.cloud.google.com/iam/docs/federated-identity-supported-services)写着 Cloud Run 不支持直接授权，要经过服务账号。同一页又写它的管理接口“没有已知限制”，说法不完全一致，所以选两种说法下都能用的做法。仍然不保存长期密钥。
- **补了两处**：IAP 的服务代理要有调用权限（用 Terraform 时不会自动加）；正式部署账号要能读镜像仓库。
- **略多给了一点，接受**：`roles/run.developer` 还能删除服务、运行作业。没有找到“能更新、不能删除”的现成角色，自己定义角色又要长期维护。万一被删，数据不受影响，按上面的表恢复。
- **它不能做的**：不能改服务的权限设置，也就不能把网站对所有人开放；不能改 IAP 名单，不能直接读数据库和 Secret。

能部署程序，就等于能间接以程序的身份读数据，所以上正式必须由人批准。

### GitHub 怎样登录

使用 Workload Identity Federation：GitHub 出示一份说明“我是谁”的短期证明，GCP 核对后发给短期凭证，不保存长期密钥。必须全部符合才能登录：

- 仓库和所有者的**数字编号**都是本项目的。名字可能被别人重新注册，编号不会
- 分支是 `main`
- 由 `push` 触发，即合并之后；PR 触发的一律拒绝

再按 GitHub 的“环境”分开：只有 `test` 环境的任务能借用测试部署账号，只有 `production` 环境的任务能借用正式部署账号。进入 `production` 必须先由用户批准，因此批准之前，GitHub 上没有任何任务能碰到正式环境。

GitHub 的证明约 5 分钟过期，所以先构建镜像，再登录、推送、部署。

### 管理账号的安全

用户的 Google 账号是唯一的管理入口，上线前做好：

- 打开两步验证
- 保存备用验证码，放在手机以外的地方
- 确认恢复用的邮箱和电话是最新的

## Terraform

### 分成两层

Terraform 可以只建 Secret 而不写值。但 Cloud Run 启动时取不到值就起不来，所以中间要留出填值的一步：

```
infra/
├─ base/               # 第一层：很少改，两套环境一次建好
│  ├─ terraform.tf     # Terraform 和插件的版本
│  ├─ backend.tf       # 状态存在哪里，桶名留空
│  ├─ providers.tf
│  ├─ variables.tf
│  ├─ locals.tf        # 命名规则、两套环境的差别
│  ├─ project.tf       # API、项目锁
│  ├─ firestore.tf     # 数据库、到期删除、关闭索引
│  ├─ identities.tf    # 服务账号和它们的权限
│  ├─ secrets.tf       # 空的 Secret
│  ├─ registry.tf      # 镜像仓库、清理规则
│  └─ github.tf        # 身份池、登录条件
└─ app/                # 第二层：测试和正式各运行一次
   ├─ terraform.tf、backend.tf、providers.tf、variables.tf、locals.tf
   ├─ service.tf       # Cloud Run 服务、IAP 开关
   ├─ job.tf           # Cloud Run 作业
   ├─ access.tf        # 服务和作业上的权限
   ├─ alert.tf         # 出错提醒，只在正式环境建
   └─ outputs.tf       # 网址
```

顺序：运行 `base` → 用户按手册填值 → 运行 `app`。怎样运行见 [deployment.md](deployment.md#运行-terraform)。

### 测试和正式怎样复用同一份代码

- **`base`**：把两套环境写成一张表，同样的代码对每套各建一份。两套一起改，所以改之前要仔细看差异。
- **`app`**：用 workspace，即同一份代码配几份互相独立的状态。先切换到 `test` 运行，用 iPhone 确认后，再切换到 `prod` 运行。
- 资源名由当前的 workspace 得出，所以选错时也不会用测试的设置盖掉正式的，只会改到选中的那一套。运行前仍要确认选的是哪一套。
- 没有选 `test` 或 `prod` 时，直接报错停止。
- 两套的差别只有：数据库名、环境名、最大和最小实例数、是否建提醒。全部写在 `app/locals.tf` 的一张表里。

Terraform 的文档说 workspace 不适合两套环境用不同登录身份的情况。这里两套都由同一个用户在同一个项目里管理，不属于这种情况。

没有选的做法：给两套环境各写一个目录。那样重复的内容多，容易改了一边忘了另一边。

### 两层之间怎样传值

`app` 按命名规则找到 `base` 建好的服务账号和 Secret，找不到就报错。不读取 `base` 的状态：Terraform 官方也建议优先用其他方式，因为能读到输出的人就能读到整个状态。

项目 ID 和编号在运行时从 GCP 取得。`base` 没有需要交给别人的输出；`app` 只输出网址。

需要用户输入的变量只有通知渠道的名称。GitHub 的仓库编号和所有者编号本来就是公开的，可以写在代码里。

### 状态存放

- 存在一个不公开的存储桶里，打开版本记录，误删误改时能找回。运行时自动加锁，不会两边同时改。
- `base` 一份，`app` 的 `test`、`prod` 各一份，共三份，用路径分开。
- 存储桶由用户手动建，因为 Terraform 运行之前就要有它。要设成统一权限、禁止公开访问。
- 状态里有项目 ID 等信息，但没有管理员邮箱和密钥。

### 仓库里不出现关键信息

| 信息 | 放在哪里 |
|---|---|
| 项目 ID | 不写进代码。Terraform 从 Cloud Shell 的 `GOOGLE_CLOUD_PROJECT` 取得 |
| 状态存储桶的名字 | 代码里留空，初始化时用 `-backend-config` 传入 |
| 管理员邮箱 | Secret Manager。代码里只有 Secret 的名字 |
| 有权登录的邮箱名单 | 只在 IAP 里，不由 Terraform 管理，也就不会被它改掉 |
| OAuth 客户端密钥 | 只在 IAP 里，不进代码和状态 |
| 收提醒的邮箱 | 在控制台建好通知渠道，Terraform 按名称引用。状态里会不会留下邮箱：**【实测】**，会的话改为只传渠道编号 |
| 预算、付款账号 | 只在控制台设置 |

- Terraform **不读取** Secret 的值，所以值不会进入状态文件。
- `.gitignore` 加上 `.terraform/`、`*.tfstate*`、`*.tfvars`、`*.tfplan`。
- `plan` 的输出含项目 ID，不贴进 PR。

### 版本固定

- Terraform 和 Google 插件的版本范围写在 `terraform.tf`。2027-01-02 查阅时，最新版是 Terraform 1.17.3、Google 插件 8.12.0，搭建时再定。
- `.terraform.lock.hcl` 提交到仓库，它固定插件的确切版本。
- Dependabot 每月提更新，先看更新说明，再在测试环境运行。

### 代码检查

AI 在创建 PR 前运行本地的 `check`，对两层各做：

1. 格式：`terraform fmt -check`
2. 校验：`terraform init -backend=false`，再 `terraform validate`。不连接状态存储桶

- 在 HashiCorp 官方的 Terraform 镜像里运行，不装到电脑上。使用镜像前先列给用户确认。
- 校验只能发现写法错误，不能发现权限不足、名字已被占用等问题，这些要看用户运行的 `plan`。
- PR 上不运行：用户已决定 PR 上只运行代码级测试。也不在 GitHub 上运行 `plan`，那需要给 GitHub 很大的权限。
- 暂不使用 tflint 等其他检查工具，资源少，用处不大。

### 防止误删和覆盖

- 两个数据库：打开删除保护，并设 `deletion_policy = "PREVENT"`。Terraform 一旦要删除数据库，就直接报错停止。
- Cloud Run 服务和作业：保留 Terraform 默认的删除保护。
- 停止管理某个 API 时，不自动停用它，避免连带影响。
- 忽略镜像、流量和“最后由哪个工具修改”这几项。它们由部署流程管理，Terraform 不会把网站改回旧版。

### 有人手动改了怎么办

正常情况下，Terraform 管的资源只用 Terraform 改。紧急时可以先在控制台改，然后：

1. 当天告诉 AI 改了什么。
2. AI 判断要不要保留：要保留就写进代码，不保留就由下一次运行改回去。
3. 用户运行 `plan`，显示“没有变化”才算处理完。

每次改云上设置之前都会先看 `plan`，平时漏掉的手动改动这时也会显示出来。不另设定时检查：只有一个管理员，用处不大。

在控制台切换流量退回旧版、运行作业、放行 IAP，都不归 Terraform 管，不算手动改动。

**退回旧版后要注意**：这时流量固定在旧版。用 Terraform 改了设置，新设置不会生效，要等下一次部署切到新版。

## 两套环境在同一个项目里

这是用户已定的做法，好处是只需要设置一次。

| 已经隔开的 | 靠什么 |
|---|---|
| 数据 | 两个数据库，运行账号各自只能读写自己的；程序启动时再核对一次 |
| 管理员邮箱等 Secret | 各自的运行账号只能读自己的 |
| 部署 | 两个部署账号，正式的要先批准 |
| 谁能登录 | 两个服务各有一份放行名单 |
| 改云上设置 | `app` 层分两次运行 |

| 没有隔开、要接受的 | 可能发生什么 | 怎样减轻 |
|---|---|---|
| 花费上限和预算 | 测试环境用超了，正式网站也会暂停 | 测试最多 1 个实例，平时只有管理员能登录 |
| 项目的各种用量上限 | 测试程序失控时，可能影响正式 | 同上 |
| `base` 层 | 改错了会同时影响两套 | 很少改；先看差异；数据库有删除保护 |
| 用户自己的操作 | 在控制台里选错环境 | 名字里都有 `test` 或 `prod`；**注意正式数据库叫 `(default)`** |
| 镜像仓库 | 测试部署账号能推送任何镜像 | 正式环境按内容摘要部署，并核对是测试环境正在运行的那个 |
| 整个项目被删或付款停掉 | 两套一起没有 | 项目锁；每月导出 |

要更彻底地隔开，就得分成两个项目，同样的设置做两遍。以后想分开时，测试环境没有真实数据，可以在新项目里重建，正式环境不用动。

## 坏了会怎样

| 坏的部分 | 看到什么 | 数据 | 怎么办 |
|---|---|---|---|
| 新版程序启动失败 | 没有影响，旧版继续运行 | 不受影响 | 看 GitHub 的失败邮件，修好再发 |
| 新版程序有错 | 部分功能出错，收到提醒邮件 | 看情况 | [退回上一版](deployment.md#退回上一版) |
| Cloud Run 或 IAP 故障 | 网站打不开 | 不受影响 | 等 Google 恢复，没有备用的地区 |
| Firestore 故障 | 能打开页面，读写出错 | 不受影响 | 同上。数据在东京的多个机房各有一份，官方承诺 99.99% 可用 |
| Secret 被停用或删除 | 新实例启动不了 | 不受影响 | [重新填值](runbooks/secrets.md) |
| GitHub 或 Actions 故障 | 不能部署，网站照常 | 不受影响 | 等恢复 |
| 提醒没发出来 | 出错了不知道 | 不受影响 | 使用时发现。正式网站打不开也没有自动检查 |
| 到达花费上限 | 两套网站都暂停 | 不受影响 | 查原因，再到控制台解除 |
| 付款失败，项目停用 | 全部停止 | **可能被删除**，官方没有写多久 | 尽快补上付款；恢复后最多可能要 24 小时 |
| 程序弄坏了数据 | 内容不对 | 1 小时内能找回 | 见 [deployment.md](deployment.md#数据保护和恢复) |
| 管理员的 Google 账号登录不了 | 网站照常，但不能管理 | 不受影响 | 用备用验证码或 Google 的账号恢复 |
| 误删项目 | 全部停止 | 30 天内可能找回 | 马上恢复项目，重新绑定付款账号，再逐项检查 |

不做多地区备用：费用和复杂度都会增加，而这个网站停几个小时可以接受。

## 从零重建

### 项目还在，只是资源坏了

1. 先停下，确认正式数据库还在，不做任何删除。
2. 运行 `base` 的 `plan`。出现删除或替换数据库就停下。
3. 依次运行 `base`、`app` 的 `test`、`app` 的 `prod`。
4. Secret 是新建的，就按[填值手册](runbooks/secrets.md)填值，要在运行 `app` 之前。
5. 服务是新建的，就重新放行 IAP，再重新运行 GitHub 上的部署流程。

### 项目没了，要新建一个

做法与[首次上线步骤](deployment.md#首次上线步骤)相同，另外注意：

| 会变的 | 要做什么 |
|---|---|
| 项目 ID | 原来的 ID 不能再用，要取新的；更新 GitHub 环境密钥 |
| 项目编号 | 更新 GitHub 环境密钥。`IAP_AUDIENCE` 由 Terraform 自动算出 |
| 网址 | 里面有项目编号，会变。通知使用者，重新加书签 |
| OAuth 设置、放行名单 | 重新设置，按账号逐个放行 |
| 账号 | 管理员在网站里重新添加 |
| 书架数据 | **只能来自各人导出的 JSON**。第 1 阶段没有导入功能，要另写导入程序。没导出过的就没有了 |

代码、Terraform 和文档都在 GitHub 上，不受影响。

## 费用

主要费用、预算提醒和花费上限见 [deployment.md](deployment.md#费用)。这里只补那里没有的：

| 项目 | 说明 |
|---|---|
| Terraform 状态存储桶 | 只有很小的几个文件，费用可以忽略。东京的单价没有核对 |
| 部署账号、身份池、项目锁 | 查阅的页面没有提到收费 |
| VPC、负载均衡、固定 IP | 不使用，没有费用 |

两个新的部署账号不增加费用，预算和上限不用改。

## 以后的阶段加得进去吗

现在都不做，只确认结构放得下：

| 以后的功能 | 加什么 | 现在的结构要不要改 |
|---|---|---|
| 封面图片 | `base` 加每套环境一个不公开的存储桶，只让对应的运行账号读写；图片经过程序给出，按账号隔离 | 不用 |
| 条形码查询外部数据 | 默认就能访问互联网。需要密钥时，加一个 Secret | 不用 |
| 图像识别 | `base` 启用对应的 API，给运行账号加一个调用权限；用外部服务时同上 | 不用。东京能不能用、怎么收费，到时再查 |
| 导入数据、批量处理 | 程序功能，或再加一个 Cloud Run 作业 | 不用 |
| 定时备份 | `base` 加几行 | 不用 |
| 自己的域名 | 负载均衡器，IAP 也要重新设置 | 要改 `app` 层 |

图片和识别都会产生新的费用，到时重新估算预算和花费上限。备份也要重新考虑：Firestore 的克隆不包含存储桶里的图片。

## 搭建时实测的清单

部署相关的在 [deployment.md](deployment.md#搭建时实测的清单)。

- GitHub 借用部署账号，能否完成推送镜像、部署、更新作业
- 测试部署账号不能更新正式的服务；测试运行账号读不到正式数据库
- IAP 的服务代理要不要先用 Terraform 建出来，才能给它权限
- 不属于组织的项目能不能加项目锁。这个功能还是预览版；不行就不加
- 通知渠道按名称引用后，状态里有没有邮箱
- 部署和退回之后，运行 `plan` 是否显示“没有变化”

## 资料来源

2027-01-02 查阅。部署设计已列出的不重复：

- 权限：[各服务对联合身份的支持](https://docs.cloud.google.com/iam/docs/federated-identity-supported-services)、[从部署流程登录](https://docs.cloud.google.com/iam/docs/workload-identity-federation-with-deployment-pipelines)、[Cloud Run 的角色](https://docs.cloud.google.com/run/docs/reference/iam/roles)、[部署需要的角色](https://docs.cloud.google.com/run/docs/deploying)、[镜像仓库的角色](https://docs.cloud.google.com/artifact-registry/docs/access-control)、[身份池的删除和恢复](https://docs.cloud.google.com/iam/docs/manage-workload-identity-pools-providers)
- 网络：[入口设置](https://docs.cloud.google.com/run/docs/securing/ingress)、[HTTPS](https://docs.cloud.google.com/run/docs/triggering/https-request)、[出口和固定 IP](https://docs.cloud.google.com/run/docs/configuring/networking-best-practices)、[Cloud Armor](https://docs.cloud.google.com/armor/docs/cloud-armor-overview)
- 项目：[删除和恢复](https://docs.cloud.google.com/resource-manager/docs/delete-restore-projects)、[项目锁](https://docs.cloud.google.com/resource-manager/docs/project-liens)、[停用付款的影响](https://docs.cloud.google.com/billing/docs/how-to/modify-project)、[镜像仓库的删除](https://docs.cloud.google.com/artifact-registry/docs/repositories/delete-repos)、[默认启用的 API](https://docs.cloud.google.com/service-usage/docs/enabled-service)
- 其他：[Firestore 的地区和可用性](https://docs.cloud.google.com/firestore/native/docs/locations)、[Secret 的存放地区](https://docs.cloud.google.com/secret-manager/docs/choosing-replication)、[Cloud Run 的日志](https://docs.cloud.google.com/run/docs/logging)
- Terraform：[状态存储桶](https://developer.hashicorp.com/terraform/language/backend/gcs)、[workspace](https://developer.hashicorp.com/terraform/cli/workspaces)、[校验](https://developer.hashicorp.com/terraform/cli/commands/validate)、[跨配置读取状态](https://developer.hashicorp.com/terraform/language/state/remote-state-data)、[文件划分和版本固定](https://developer.hashicorp.com/terraform/language/style)、[版本](https://github.com/hashicorp/terraform/releases)、[Google 插件版本](https://github.com/hashicorp/terraform-provider-google/releases)、[Cloud Run 服务](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/cloud_run_v2_service)、[项目锁](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/resource_manager_lien)
