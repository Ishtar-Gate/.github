# 作者信息

作者本人的名片：名字、头像、一句话标签、职业、个人网站和社交账号，所有项目共用。发布者「多宝」与付款方式在 `sponsor/`。

作者信息以这里为准，先改这里。博客 re-jeunesse 的 `app/content/authors/<语言>/Toshinaki.json` 与头像照着这里更新；那边有更完整的资料，字段名与这里相同，只有个人网站 `site` 是这里加的。

| 文件 | 内容 |
| --- | --- |
| `author.json` | 不随语言变的部分：`name`、`avatar`（相对这个文件夹的路径）、`site`（个人网站）、`social`（`platform`、`username`、`url`） |
| `locales/<语言>.json` | 随语言变的部分：`avatarAlt`、`tagline`、`jobTitle`，以及个人网站链接的文字 `site` |
| `avatar.webp` | 头像，256×256 |

@ig 框架（`Ishtar-Gate/ig-framework`）自带一份副本：在框架里运行 `pnpm identity <这个仓库的目录>`，把 `author/` 与 `sponsor/` 复制进 `src/@ig/components/DeveloperCard/identity/` 和 `src/@ig/components/SupportAuthor/identity/`，用 @ig 的项目经 `pnpm ig` 拿到，不用自己复制。不在运行时从网上读取。
