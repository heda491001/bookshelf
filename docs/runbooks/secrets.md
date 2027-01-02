# 填值手册：关键信息

状态：初稿，命令还没有实际运行过，首次搭建时验证并更正。

Terraform 只建空的 Secret，不写也不读里面的值。值由用户按本手册填写和更新，**不写进仓库、PR、聊天或截图**。整体设计见 [infrastructure.md](../infrastructure.md) 和 [deployment.md](../deployment.md)。

## 一共有哪些

| 信息 | 存在哪里 | 谁填 | 什么时候 |
|---|---|---|---|
| 管理员邮箱，测试 | Secret Manager 的 `bookshelf-test-admin-email` | 用户 | 运行 `infra/base` 之后、`infra/app` 之前 |
| 管理员邮箱，正式 | Secret Manager 的 `bookshelf-prod-admin-email` | 用户 | 同上 |
| 项目 ID、项目编号 | GitHub 环境密钥 `GCP_PROJECT_ID`、`GCP_PROJECT_NUMBER` | 用户 | 第一次部署之前 |
| OAuth 客户端密钥 | 只在 IAP 里 | IAP 自动生成 | 设置 IAP 时 |

项目 ID 和编号不能放在 Secret Manager：GitHub 要先知道是哪个项目，才能登录进去读。它们不是密码，但仓库的运行日志是公开的，所以存成 GitHub 密钥，让日志自动遮住。

## 准备

打开 [Cloud Shell](https://shell.cloud.google.com/)，确认当前项目是 bookshelf 的项目：

```bash
gcloud config get-value project
```

不对就先切换：

```bash
gcloud config set project <项目 ID>
```

## 第一次填管理员邮箱

输入时屏幕上不显示，也不会留在命令历史里。邮箱要和登录用的 Google 账号完全一致，用小写。

1. 输入邮箱，按回车：

```bash
read -rsp "管理员邮箱: " VALUE; echo
```

2. 填入测试环境：

```bash
printf '%s' "$VALUE" | gcloud secrets versions add bookshelf-test-admin-email --data-file=-
```

3. 填入正式环境：

```bash
printf '%s' "$VALUE" | gcloud secrets versions add bookshelf-prod-admin-email --data-file=-
```

4. 清掉刚才输入的内容：

```bash
unset VALUE
```

5. 确认两个都有一个状态为 `enabled` 的版本：

```bash
gcloud secrets versions list bookshelf-test-admin-email
```

```bash
gcloud secrets versions list bookshelf-prod-admin-email
```

想核对内容时运行下面的命令。它会把邮箱显示在屏幕上，不要截图：

```bash
gcloud secrets versions access latest --secret=bookshelf-prod-admin-email; echo
```

完成后，再运行 `infra/app`。

## 更新

以换正式环境的管理员邮箱为例：

1. 先在 IAP 里放行新邮箱，命令见 [deployment.md](../deployment.md) 的“给新账号放行”。
2. 按上面第 1、3、4 步填入新值。它会成为新版本，旧版本还在。
3. 让网站读到新值。值只在实例启动时读取，任选一种：
   - 在 Cloud Run 控制台打开服务，点“修改和部署新修订版本”，不改内容直接部署。
   - 停止使用 15 分钟以上，等实例自动关闭。只在最小实例数为 0 时有效。
4. 用新邮箱登录，确认是管理员。
5. 停用旧版本。`<旧版本号>` 从 `versions list` 里看：

```bash
gcloud secrets versions disable <旧版本号> --secret=bookshelf-prod-admin-email
```

6. 正常使用几天后销毁旧版本。**销毁后不能恢复：**

```bash
gcloud secrets versions destroy <旧版本号> --secret=bookshelf-prod-admin-email
```

停用的版本也算在 6 个免费版本里，销毁的不算。

这里只改“谁是管理员”。原来书架里的数据仍属于旧邮箱的账号，不会自动转移。

## 填错了

重新填一次，新版本会取代错的那个，然后按“更新”的第 3～6 步做。

## GitHub 环境密钥

1. 查看项目编号。结果不要贴到公开的地方：

```bash
gcloud projects describe "$(gcloud config get-value project)" --format="value(projectNumber)"
```

2. 在 GitHub 仓库的 Settings → Environments 里，对 `test` 和 `production` **各做一次**：打开环境，在 Environment secrets 里添加 `GCP_PROJECT_ID` 和 `GCP_PROJECT_NUMBER`。

保存后 GitHub 不再显示内容，只能覆盖。

## OAuth 客户端密钥

- 让 IAP 自动生成，不用自己记。
- 控制台提供下载时不要下载；已经下载的，确认能登录后删掉文件。
- 怀疑泄露时，在 IAP 设置里重新生成，再删除旧的客户端。期间可能要重新登录。

## 以后增加新的 Secret

1. AI 在 `infra/base` 里加一个空的 Secret 和读取权限，在本手册的表里加一行。
2. 用户运行 `infra/base`，按本手册填值。
3. AI 在 `infra/app` 里引用它，用户运行 `infra/app`。

顺序不能反：Secret 没有值时，使用它的 Cloud Run 启动不了。

## 万一泄露

1. 密码、密钥类：先去发出它的地方作废，再填新值。只删掉文件或提交没有用。
2. 管理员邮箱：它不是密码，别人知道了也不能登录。确认 Google 账号开着两步验证即可。
3. 告诉 AI 在哪里泄露的，一起检查还有没有别的。
