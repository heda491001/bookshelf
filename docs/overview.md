# 整体设计

本文件写整个系统“现在是什么样”。为什么这样定，见 [decisions.md](decisions.md)；各功能的细节，见 `features/`。

标记：没有标记的是已定内容；**【待确认】** 是还没定或只是推测的内容，不能当作需求去实现。

## 目标

在店里用手机几秒内查出“这个我买过没有”，买了就当场记上。

## 核心思路

系统本身不认识“漫画”“游戏”，只提供一种保存结构化数据的方式。有哪些类型、每种类型有哪些字段、哪些必填，都是用户定义的**数据**，不写死在代码里。

成套管理、想买清单这类功能需要知道某个字段的含义，所以用户可以给字段指定**用途**（如“卷号”）。指定了用途，对应功能才启用；不指定，就只是普通数据。填几次、必不必填、参不参加查重、在不在列表里显示，也都写在字段的定义里。

## 主要概念

| 概念 | 含义 |
|---|---|
| 账号 | 一个使用者。类型、条目都归属某个账号，互相隔离 |
| 类型 | 用户定义的一种收藏，如漫画、游戏 |
| 字段 | 类型里的一项，有名称、格式、必填程度、默认值，可以设为填多次。名称可以填中日英三种 |
| 组 | 放在一起的几个字段，如 CD 的“曲目”。可以填多次，里面还能再放组，最多 7 层 |
| 用途 | 字段的可选标记，告诉系统这个字段的含义。状态、所属的套、别名也是用途。完整清单见 [data-model.md](data-model.md) |
| 条目 | 一条收藏记录，如某漫画的第 3 卷。还没有的也可以是一条记录，标为“未持有” |
| 套 | 归在一起的多个条目，如一部漫画的各卷。套内可以用数字或名字区分 |
| 模板 | 可复制的类型和字段定义，不含任何收藏数据。网站不自带，从文件导入或由用户发布 |

## 功能一览（第 1 阶段）

| feature | 内容 | 需求 |
|---|---|---|
| accounts | 登录、开账号、数据隔离 | [requirements](features/accounts/requirements.md)、[design](features/accounts/design.md)、[e2e](features/accounts/e2e.md) |
| item-types | 自定义类型和字段、模板 | [requirements](features/item-types/requirements.md)、[design](features/item-types/design.md)、[e2e](features/item-types/e2e.md)、[模板文件](features/item-types/templates.md) |
| collection | 搜索、添加、成套管理、想买清单、导出 | [requirements](features/collection/requirements.md)、[design](features/collection/design.md)、[e2e](features/collection/e2e.md) |

第 2 阶段（扫条形码、封面图）和第 3 阶段（AI 录入：拍封面识别、自动查资料填好、拍书脊批量识别）到时再各建目录。

页面见 [ui.md](ui.md)，后端接口见 [api.md](api.md)。

## 整体约束

- 后端用 FastAPI，前端用 Vue + TypeScript，手机优先。
- 本地在 Docker 里开发，见 [development.md](development.md)。线上部署到 Cloud Run，分测试和正式两套环境，见 [architecture.md](architecture.md)、[infrastructure.md](infrastructure.md) 和 [deployment.md](deployment.md)。
- 登录使用 GCP 的 IAP，网站自己不管理密码。
- 数据库使用 Firestore。数据怎么存，见 [data-model.md](data-model.md)。
- 界面支持中文、日语、英语；收藏数据按实物原文保存。
- 第 1 阶段必须联网使用。
- 现有收藏规模约 300～1000 件。

## 待确认

- 条形码的数据来源、图像识别和自动查资料的实现方法，做到那个阶段再定
