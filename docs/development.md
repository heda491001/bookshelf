# 本地开发环境

状态：设计完成，还没有代码。变量名和命令名是初稿，搭建时验证。

测试怎么写、测试数据怎么组织，见 [testing.md](testing.md)；线上环境见 [architecture.md](architecture.md)。

## 基本原则

- Python、Node.js 和所有依赖都装在容器里，不装到电脑上，避免不同项目互相影响。
- 代码级测试和自动 E2E 测试也都在容器里运行。
- 本地只用虚构数据。

## 容器

| 容器 | 做什么 | 什么时候运行 |
|---|---|---|
| 网站 | FastAPI 同时提供页面和接口，挂载本地代码 | 平时开发 |
| 开发用模拟器 | 平时试用网站时的 Firestore | 平时开发、`prod` |
| 代码级测试 | 与“网站”用同一个镜像，运行 pytest 和 Vitest | `test`、PR |
| 测试用模拟器 | 代码级测试和 E2E 专用的 Firestore | `test`、`e2e`、PR |
| 网站（线上方式） | 按线上方式构建，不挂载代码 | `e2e`、`prod` |
| E2E | Playwright 官方镜像，里面有测试用的浏览器 | `e2e` |

```
开发网络：电脑上的浏览器（手动测试、AI 实际操作）→ 网站 → 开发用模拟器

测试网络：代码级测试 ──────────────→ 测试用模拟器
          E2E → 网站（线上方式）──→ 测试用模拟器
```

- 开发和测试是两个互不相通的 Docker 内部网络。运行 `prod` 时，“网站（线上方式）”另起一个，放在开发网络里。
- 只有网站对电脑开放端口，而且只开放到 `127.0.0.1`，同一网络里的其他设备不能访问。测试网络里的容器都不开放端口。
- 自动 E2E 不直接在电脑上运行：会要求在电脑上安装 Node.js 和浏览器，Windows 10 也不在 Playwright 列出的支持范围内，而且换了系统，截图会有差别。

## 平时开发

- 网站只用一个容器，网址和结构与线上相同。不使用 Vite 开发服务器。
- 本地的代码文件夹直接挂载进容器。改了代码后，容器里自动重新生成页面、重启后端，再手动刷新浏览器，不用重建镜像。
- 第 1 阶段只有本机能打开本地页面，iPhone 不能打开。真机确认在测试环境做。

## 目录结构

```
bookshelf/
├─ backend/        # FastAPI
│  ├─ app/
│  └─ tests/       # 后端代码级测试
├─ frontend/       # Vue
│  └─ src/         # 前端代码级测试放在代码旁边
├─ e2e/            # Playwright 测试
├─ starter-templates/  # 模板文件，由用户导入，程序不带
├─ infra/          # Terraform，分 base 和 app 两层
├─ scripts/        # 命令脚本
├─ docs/
├─ Dockerfile      # 本地和线上共用
├─ compose.yaml    # 本地容器
└─ .env.example
```

## 本地数据

| | 开发用模拟器 | 测试用模拟器 |
|---|---|---|
| 开始时 | 启动时自动写入虚构数据 | 每次运行测试前清空，数据由各个测试自己准备 |
| 结束后 | 停止后清空，不保留 | 测试结束后继续运行并保留数据，方便查失败原因；下次运行前或 `down` 时清空 |
| 手动清空 | `reset` | 不需要 |

两者使用同一套虚构数据，见 [testing.md](testing.md)。清空后都要先写入数据结构的版本号，见 [data-model.md](data-model.md)。写入虚构数据时，先用导入程序读入五个模板文件。`test` 和 `e2e` 共用测试用模拟器，不能同时运行，否则会互相清空数据。

### 防止测试误连、误清开发数据

1. **网络隔开**：测试用的容器只接入测试网络，连不到开发用模拟器。
2. **项目 ID 不同**：两个模拟器使用不同的虚构项目 ID。
3. **清空前检查**：测试的清空程序先核对模拟器地址和项目 ID，必须都是测试专用的，否则报错停止，不清空。这项检查要有代码级测试。
4. **单独启动测试容器**：测试不在正在运行的网站容器里执行，避免沿用它的数据库设置。

## 模拟登录

- 本地有一个选人页面，列出虚构账号，点一下就切换，选择存在 cookie `mock_user` 里。另有“退出登录”，用来试登录失效。
- 自动测试直接在每个请求里用请求头 `X-Mock-User` 写明模拟账号，不经过选人页面。

模拟登录只有同时满足以下三条才启用：

1. 环境明确写着“本地”。
2. 连接的是 Firestore 模拟器。
3. 不在 Cloud Run 上运行。服务会自动设置 `K_SERVICE`，作业会自动设置 `CLOUD_RUN_JOB`，有任何一个就算在 Cloud Run 上。

打开了模拟登录但缺少任何一条，或者没有写明环境，程序都拒绝启动。这些检查必须有代码级测试。

## 版本和依赖管理

| 部分 | 版本 | 依赖管理 |
|---|---|---|
| 后端 | Python 3.14 | uv，版本锁定在 `uv.lock` |
| 前端 | Node.js 26 | npm，版本锁定在 `package-lock.json` |
| E2E | Playwright | npm，版本锁定在 `e2e/` 的 `package-lock.json` |

Playwright 的镜像和 npm 包必须是同一个版本，否则找不到浏览器。两处都写明确的版本号，升级时一起改，并重新确认标准截图。`e2e` 运行前先核对，不一致就报错。

## 命令

用一个 PowerShell 脚本 `scripts/dev.ps1`，里面只调用 `docker compose`。用法是脚本后面加一个词，例如 `.\scripts\dev.ps1 up`。命令的用法也写进 `CLAUDE.md`。

| 命令 | 作用 |
|---|---|
| `up` | 启动网站和开发用模拟器，写入虚构数据 |
| `down` | 全部停止，包括测试用模拟器 |
| `logs` | 查看运行记录 |
| `reset` | 清空开发用模拟器，重新写入虚构数据 |
| `import-template <文件>` | 把模板文件导入本地的网站。只用于本地，线上在页面上导入 |
| `seed-bulk` | 写入大量数据的账号，用来试滚动和搜索，见 [test-data.md](test-data.md#大量数据) |
| `test` | 运行全部代码级测试，显示覆盖率 |
| `test <文件或目录>` | 只运行相关的代码级测试 |
| `e2e` | 按线上方式构建镜像，运行全部自动 E2E，含截图对比 |
| `e2e <feature>` | 同上，只运行一个功能，如 `e2e collection` |
| `e2e-update <feature>` | 更新一个功能的标准截图。什么时候可以更新，见 [testing.md](testing.md) |
| `ac` | 检查有没有漏测的验收条件 |
| `check` | 检查格式、类型、三种语言的翻译是否齐全（包括每个错误代码），前端的接口类型文件是不是最新，以及 Terraform 的格式和写法 |
| `prod` | 按线上方式构建并在本地运行，连接开发用模拟器 |

- 命令名是初稿，搭建时可以调整。对应的 `docker compose` 命令在搭建并实际运行过之后写进来，在 Mac 上可以照着运行；需要时再补 Mac 版脚本。
- 有一项没通过时，命令要如实返回失败。
- E2E 的测试代码、标准截图和失败时的记录放在挂载的文件夹里，容器关闭后仍能查看。

### 创建 PR 前

AI 依次运行 `check`、`test`、`ac`、`e2e`，有一项没通过就不创建 PR。能否构建由 `e2e` 开头的构建步骤确认，不用另外运行。写代码时也可以随时单独运行 `check`。

### PR 上自动运行

- 只运行全部代码级测试，使用同一个 `compose.yaml` 里的“代码级测试”容器，它会带起测试用模拟器，因此 module 级测试也能运行。
- 不需要开发用模拟器、`.env` 或任何密钥。
- `check`、`ac` 和 E2E 不在 PR 上运行。

## 与线上相同的镜像

- `prod` 和 `e2e` 使用与线上相同的 Dockerfile 和构建步骤，不挂载本地代码。与线上的差别只有环境变量：连接模拟器，使用模拟登录。
- 自动 E2E 始终测这个镜像，不测平时开发的那个网站。代价是每次要先等构建。

## 环境变量

本地的设置直接写在 `compose.yaml` 里，下载代码后就能启动，不用先建 `.env`。只有要改自己电脑的设置（如端口），或以后有了密钥时，才用 `.env`。`.env` 不提交，`.env.example` 只写变量名、说明和示例。

变量名是初稿，搭建时可以调整：

| 变量 | 作用 | 本地的值（开发） | 本地的值（自动测试） |
|---|---|---|---|
| `APP_ENV` | 当前环境：`local`、`test`、`production`。没写就拒绝启动 | `local` | `local` |
| `MOCK_LOGIN` | 是否启用模拟登录，默认关闭 | `true` | `true` |
| `GOOGLE_CLOUD_PROJECT` | GCP 项目 ID | 开发用的虚构 ID | 测试用的虚构 ID |
| `FIRESTORE_DATABASE` | 数据库名 | `(default)` | `(default)` |
| `FIRESTORE_EMULATOR_HOST` | 模拟器地址，设置后 Python 客户端自动连接模拟器，不需要密钥 | 开发用模拟器 | 测试用模拟器 |
| `IAP_AUDIENCE` | 验证 IAP 签名时核对的服务标识 | 不设置 | 不设置 |
| `ADMIN_EMAIL` | 管理员的邮箱，见 [data-model.md](data-model.md)。线上的值来自 Secret Manager，不写进仓库 | 虚构的邮箱 | 虚构的邮箱 |
| `PORT` | 网站监听的端口，线上由 Cloud Run 设置 | 搭建时定 | 搭建时定 |

### 启动时的检查

代码里写明下面的对应关系，不符合就拒绝启动：

| `APP_ENV` | 数据库 | 模拟器地址 | 模拟登录 |
|---|---|---|---|
| `local` | 只能是模拟器 | 必须有 | 可以打开 |
| `test` | 只能是测试数据库 | 不能有 | 不能打开 |
| `production` | 只能是默认数据库 | 不能有 | 不能打开 |

`test` 指线上的测试环境。本地运行自动测试时，`APP_ENV` 仍是 `local`。

测试数据库的名字是 `bookshelf-test`。线上没写 `IAP_AUDIENCE` 也拒绝启动。

## Windows 上的注意点

- **文件变化**：代码放在 Windows 磁盘上时，容器收不到文件变化的通知，只能定时检查文件，会多占一些 CPU。
- **依赖的位置**：`node_modules` 和 Python 的 `.venv` 放在 Docker 自己的存储里，不写进挂载的代码文件夹，避免变慢或与电脑上的文件混在一起。
- **磁盘空间**：搭建前，由用户在 Docker Desktop 的设置里把数据位置移到空间充足的磁盘。
- **WSL 版本**：Docker 要求 2.1.5 以上，搭建前确认。
- **换行符**：仓库里的文本文件统一为 LF，搭建时用 `.gitattributes` 设置。容器里的脚本如果变成 Windows 换行符会无法运行。
- **多个工作目录**：同一时间只启动一个，避免端口冲突。

## 搭建时要确认的事

- `.gitignore` 要包含 Terraform 的本地文件和状态文件。
- 使用的镜像：Python、Node.js、uv、Playwright、Google Cloud CLI（含模拟器）、Terraform。使用前列出名称、来源和理由，得到用户同意。
- 模拟器镜像：计划使用 Google Cloud CLI 官方镜像的 `<版本>-emulators` 标签，固定版本。Google 会自动清理一年以上的旧版本，所以要定期更新。
- 模拟器需要的 Java：592.0.0 起要求 Java 25 以上，官方镜像的构建文件安装的正是 Java 25，所以不受影响。模拟器说明页仍写着 Java 21，是旧内容。选定版本后，实际启动一次确认。
- 挂载 Windows 文件夹时，Vite 的自动重新构建和后端的自动重启是否都能正常工作。查到的文档没有写明 `vite build --watch` 如何设置定时检查。
- 只开放给 `127.0.0.1` 的端口，其他设备是否真的访问不到。Docker 说明 28.0.0 之前的版本在这方面有漏洞，版本较旧时先升级。

## 资料来源

2026-12-30 至 2027-01-02 查阅：

- Firestore：[模拟器](https://docs.cloud.google.com/firestore/docs/emulator)、[启动参数](https://docs.cloud.google.com/sdk/gcloud/reference/emulators/firestore/start)、[Google Cloud CLI 镜像](https://github.com/GoogleCloudPlatform/cloud-sdk-docker)、[镜像的构建文件](https://github.com/GoogleCloudPlatform/cloud-sdk-docker/blob/master/emulators/Dockerfile)、[Google Cloud CLI 更新记录](https://docs.cloud.google.com/sdk/docs/release-notes)、[Firebase 的模拟器说明](https://firebase.google.com/docs/emulator-suite/connect_firestore)、[Python 客户端](https://github.com/googleapis/python-firestore)
- Docker：[WSL 2 建议](https://docs.docker.com/desktop/features/wsl/best-practices/)、[端口](https://docs.docker.com/engine/network/port-publishing/)、[profiles](https://docs.docker.com/compose/how-tos/profiles/)、[存储](https://docs.docker.com/engine/storage/volumes/)
- 前端：[Vite 开发服务器选项](https://vite.dev/config/server-options)、[Vite 构建](https://vite.dev/guide/build)、[Node.js 版本计划](https://github.com/nodejs/release)
- 后端：[FastAPI 提供前端页面](https://fastapi.tiangolo.com/tutorial/frontend/)、[Uvicorn 设置](https://uvicorn.dev/settings/)、[watchfiles](https://watchfiles.helpmanual.io/api/watch/)、[Python 版本](https://devguide.python.org/versions/)、[uv 与 Docker](https://docs.astral.sh/uv/guides/integration/docker/)
- 线上：[Cloud Run 容器约定](https://docs.cloud.google.com/run/docs/container-contract)、[IAP 签名](https://docs.cloud.google.com/iap/docs/signed-headers-howto)
- 测试：[Playwright 系统要求](https://playwright.dev/docs/intro)、[Playwright 与 Docker](https://playwright.dev/docs/docker)、[截图对比](https://playwright.dev/docs/test-snapshots)
- Git：[gitattributes](https://git-scm.com/docs/gitattributes)
