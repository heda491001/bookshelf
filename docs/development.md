# 本地开发环境

状态：设计完成，还没有代码。标有 **【待确认】** 的内容还没决定，不能当作结论实现。

测试怎么写、测试数据怎么组织，见 [testing.md](testing.md)；线上环境见 [architecture.md](architecture.md)。

## 基本原则

- Python、Node.js 和所有依赖都装在容器里，不装到电脑上，避免不同项目互相影响。
- 代码级测试和自动 E2E 测试也都在容器里运行。
- 本地只用虚构数据。

## 容器

| 容器 | 做什么 | 什么时候运行 |
|---|---|---|
| 网站 | FastAPI 同时提供页面和接口；代码级测试也在这里运行 | 平时开发、代码级测试 |
| 网站（线上方式） | 同一个 Dockerfile 构建，不挂载代码 | 运行 `e2e` 或 `prod` 时 |
| Firestore 模拟器 | 本地数据库，开发和测试共用一个 | 平时开发、测试 |
| E2E | Playwright 官方镜像，里面有测试用的浏览器 | 只在运行自动 E2E 时 |

```
平时：电脑上的浏览器（手动测试、AI 实际操作）→ 网站 → Firestore 模拟器
自动测试：E2E 容器 → 网站（线上方式）→ Firestore 模拟器
```

- 容器之间用 Docker 内部网络连接。对电脑只开放到 `127.0.0.1`，同一网络里的其他设备不能访问。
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
├─ scripts/        # 命令脚本
├─ docs/
├─ Dockerfile      # 本地和线上共用
├─ compose.yaml    # 本地容器
└─ .env.example
```

## 本地数据

- Firestore 模拟器关闭后数据清空，不保留。每次启动时自动写入同一套虚构数据。
- 平时开发和测试共用一个模拟器。测试开始前会清空它，所以平时手动录入的内容也会被清掉；测试命令结束后重新写入虚构数据。

## 模拟登录

- 本地有一个选人页面，列出虚构账号，点一下就切换。
- 自动测试直接在每个请求里写明模拟账号，不经过选人页面。

模拟登录只有同时满足以下三条才启用：

1. 环境明确写着“本地”。
2. 连接的是 Firestore 模拟器。
3. 不在 Cloud Run 上运行（Cloud Run 会自动设置 `K_SERVICE`，用它判断）。

打开了模拟登录但缺少任何一条，或者没有写明环境，程序都拒绝启动。这些检查必须有代码级测试。

## 版本和依赖管理

| 部分 | 版本 | 依赖管理 |
|---|---|---|
| 后端 | Python 3.14 | uv，版本锁定在 `uv.lock` |
| 前端 | Node.js 26 | npm，版本锁定在 `package-lock.json` |

## 命令

用一个 PowerShell 脚本 `scripts/dev.ps1`，里面只调用 `docker compose`。用法是脚本后面加一个词，例如 `.\scripts\dev.ps1 up`。命令的用法也写进 `CLAUDE.md`。

| 命令 | 作用 | 对应的 `docker compose` 命令 |
|---|---|---|
| `up` | 启动网站和模拟器，写入虚构数据 | `docker compose up -d`，再运行写入数据的程序 |
| `down` | 全部停止 | `docker compose --profile "*" down` |
| `logs` | 查看运行记录 | `docker compose logs -f` |
| `reset` | 清空数据，重新写入虚构数据 | 搭建时补 |
| `test` | 运行代码级测试，结束后重新写入虚构数据 | 搭建时补 |
| `e2e` | 按线上方式构建镜像，运行自动 E2E，结束后重新写入虚构数据 | 搭建时补 |
| `check` | 格式和类型检查 | 搭建时补 |
| `prod` | 按线上方式构建并在本地运行 | 搭建时补 |

- 表中的 `docker compose` 命令是设计稿，还没有实际运行过。搭建后换成确认过的完整命令，在 Mac 上可以照着运行；需要时再补 Mac 版脚本。
- 测试失败时，`test` 和 `e2e` 也要重新写入虚构数据，并如实返回失败。

## 与线上相同的镜像

- `prod` 和 `e2e` 使用与线上相同的 Dockerfile 和构建步骤，不挂载本地代码。与线上的差别只有环境变量：连接模拟器，使用模拟登录。
- 自动 E2E 始终测这个镜像，不测平时开发的那个网站。代价是每次要先等构建。

## 环境变量

本地的设置直接写在 `compose.yaml` 里，下载代码后就能启动，不用先建 `.env`。只有要改自己电脑的设置（如端口），或以后有了密钥时，才用 `.env`。`.env` 不提交，`.env.example` 只写变量名、说明和示例。

变量名是初稿，搭建时可以调整：

| 变量 | 作用 | 本地的值 |
|---|---|---|
| `APP_ENV` | 当前环境：`local`、`test`、`production`。没写就拒绝启动 | `local` |
| `MOCK_LOGIN` | 是否启用模拟登录，默认关闭 | `true` |
| `GOOGLE_CLOUD_PROJECT` | GCP 项目 ID | 虚构的 ID |
| `FIRESTORE_DATABASE` | 数据库名 | `(default)` |
| `FIRESTORE_EMULATOR_HOST` | 模拟器地址，设置后 Python 客户端自动连接模拟器，不需要密钥 | 模拟器容器的地址 |
| `IAP_AUDIENCE` | 验证 IAP 签名时核对的服务标识 | 不设置 |
| `PORT` | 网站监听的端口，线上由 Cloud Run 设置 | 搭建时定 |

### 启动时的检查

代码里写明下面的对应关系，不符合就拒绝启动：

| `APP_ENV` | 数据库 | 模拟器地址 | 模拟登录 |
|---|---|---|---|
| `local` | 只能是模拟器 | 必须有 | 可以打开 |
| `test` | 只能是测试数据库 | 不能有 | 不能打开 |
| `production` | 只能是默认数据库 | 不能有 | 不能打开 |

测试数据库的名字在创建时确定。

## Windows 上的注意点

- **文件变化**：代码放在 Windows 磁盘上时，容器收不到文件变化的通知，只能定时检查文件，会多占一些 CPU。
- **依赖的位置**：`node_modules` 和 Python 的 `.venv` 放在 Docker 自己的存储里，不写进挂载的代码文件夹，避免变慢或与电脑上的文件混在一起。
- **磁盘空间**：搭建前，由用户在 Docker Desktop 的设置里把数据位置移到空间充足的磁盘。
- **WSL 版本**：Docker 要求 2.1.5 以上，搭建前确认。
- **换行符**：容器里的脚本如果变成 Windows 换行符会无法运行。推荐用 `.gitattributes` 统一为 LF。**【待确认】**
- **多个工作目录**：同一时间只启动一个，避免端口冲突。

## 搭建时要确认的事

- 使用的镜像：Python、Node.js、uv、Playwright、Google Cloud CLI（含模拟器）。使用前列出名称、来源和理由，得到用户同意。
- 模拟器镜像的固定版本标签。Google 会自动清理一年以上的旧版本，所以要定期更新。
- Playwright 镜像的版本必须与测试代码使用的 Playwright 版本一致。
- 挂载 Windows 文件夹时，Vite 的自动重新构建和后端的自动重启是否都能正常工作。查到的文档没有写明 `vite build --watch` 如何设置定时检查。
- 只开放给 `127.0.0.1` 的端口，其他设备是否真的访问不到。Docker 说明 28.0.0 之前的版本在这方面有漏洞，版本较旧时先升级。

## 待确认

- 换行符是否统一为 LF

## 资料来源

2026-12-30 至 2027-01-02 查阅：

- Firestore：[模拟器](https://docs.cloud.google.com/firestore/docs/emulator)、[启动参数](https://docs.cloud.google.com/sdk/gcloud/reference/emulators/firestore/start)、[Google Cloud CLI 镜像](https://github.com/GoogleCloudPlatform/cloud-sdk-docker)、[Python 客户端](https://github.com/googleapis/python-firestore)
- Docker：[WSL 2 建议](https://docs.docker.com/desktop/features/wsl/best-practices/)、[端口](https://docs.docker.com/engine/network/port-publishing/)、[profiles](https://docs.docker.com/compose/how-tos/profiles/)、[存储](https://docs.docker.com/engine/storage/volumes/)
- 前端：[Vite 开发服务器选项](https://vite.dev/config/server-options)、[Vite 构建](https://vite.dev/guide/build)、[Node.js 版本计划](https://github.com/nodejs/release)
- 后端：[FastAPI 提供前端页面](https://fastapi.tiangolo.com/tutorial/frontend/)、[Uvicorn 设置](https://uvicorn.dev/settings/)、[watchfiles](https://watchfiles.helpmanual.io/api/watch/)、[Python 版本](https://devguide.python.org/versions/)、[uv 与 Docker](https://docs.astral.sh/uv/guides/integration/docker/)
- 线上：[Cloud Run 容器约定](https://docs.cloud.google.com/run/docs/container-contract)、[IAP 签名](https://docs.cloud.google.com/iap/docs/signed-headers-howto)
- 测试：[Playwright 系统要求](https://playwright.dev/docs/intro)、[Playwright 与 Docker](https://playwright.dev/docs/docker)、[截图对比](https://playwright.dev/docs/test-snapshots)
- Git：[gitattributes](https://git-scm.com/docs/gitattributes)
