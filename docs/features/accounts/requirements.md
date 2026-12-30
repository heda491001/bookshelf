# accounts：登录与账号

状态：第 1 阶段需求已定稿（2026-12-30）。

## 要解决什么

所有者自己使用，也能给别人开账号；每个人存自己的数据，互相看不到。

## 验收条件

- **AC-1** 未登录或没有权限的人，看不到任何收藏数据。
- **AC-2** 不开放自助注册，只有管理员能增加账号。
- **AC-3** 用 A 账号查看、修改、删除 B 账号的条目和类型，都被拒绝。已发布的公用模板除外，见 [item-types](../item-types/requirements.md)。
- **AC-4** 有一两个演示账号，里面只有虚构数据。
- **AC-5** 通过 Google Cloud 的 IAP（Identity-Aware Proxy）登录，网站自己不提供密码登录。
- **AC-6** 管理员通过添加对方的 Google 账号邮箱来开账号。
- **AC-7** 管理员能给账号设置有效期，也可以不设；能随时停用账号，也能延期。
- **AC-8** 账号到期或停用后不能再访问，但数据保留，由管理员手动删除。
- **AC-9** 只有管理员能切换到演示账号；切换后只看到演示数据，看不到自己的书架，并能切换回来。
- **AC-10** 管理员能一键把演示账号还原成初始数据。

## 待确认

- 暂无。

## 参考：IAP 调查结果（2026-12-29，依据官方文档）

- 可以直接在 Cloud Run 上启用，不需要负载均衡器，也能保护默认的 `run.app` 网址。
- 没有组织的个人项目可以使用。要先手动配置 OAuth 客户端，用户类型选 External。
- 后端必须验证 `x-goog-iap-jwt-assertion` 里的签名，从中取得用户身份，不能只相信普通的邮箱请求头。
- 可以随时移除某个用户。所查页面没有写如何设置到期时间，需要时由网站自己判断。
- 脚本可以用服务账号通过 IAP；文档没有写浏览器自动化的做法，需要实际验证。
- 文档没有写明 OAuth 应用是否必须发布，搭建时确认。

来源：[Cloud Run 的 IAP](https://docs.cloud.google.com/run/docs/securing/identity-aware-proxy-cloud-run)、[验证签名](https://docs.cloud.google.com/iap/docs/signed-headers-howto)、[程序访问](https://docs.cloud.google.com/iap/docs/authentication-howto)
