**这不是社区规范**，这是我们给使用 Git 和 Github 贡献本项目的人的一些建议，旨在避免 Git 新手贡献前使用旧版本仓库，不代表我们强迫你这样做

**如果你对 Git 很熟悉**，你完全可以不使用本 wiki 中的方法。比如使用 `git merge/rebase` 将你的 master 和上游 master 同步

> 我们不推荐使用非快进合并，因为这会导致历史记录无谓地变多，对希望考古的人带来麻烦。因此，只要你的提交存在非快进合并，我们将压缩你的贡献到一条 commit。否则，我们对 commit 非常清晰的 PR 采用正常的合并。对于这种情况，使用 `git rebase` 可能是个好的选择

## 在 Github 上 fork

点击 “fork” 按钮。然后你将得到一个仓库的地址 https://github.com/你的用户名/games

## 将你的仓库 clone 到本地

```
git clone https://github.com/你的用户名/games
```

如果你使用 SSH 协议（可以添加密钥对，从而避免 push 时输入密码）

```
git clone git@github.com:你的用户名/games.git
```

### 如果你在中国大陆，访问 github 可能非常缓慢，可以尝试使用我们的 gitee 镜像，使用如下命令替换上述命令

```
git clone https://gitee.com/FurryGamesIndex/games.git
cd games

# 任选其一，SSH 协议配置密钥对后可以避免输入密码
git remote set-url origin https://github.com/你的用户名/games
git remote set-url origin git@github.com:你的用户名/games.git

git fetch origin
git reset --hard origin/master
```

## 添加上游存储库

```
git remote add upstream https://github.com/FurryGamesIndex/games.git
```

> 这在 clone 后只需要进行一次

### 如果你在中国大陆，访问 github 可能非常缓慢，可以尝试使用我们的 gitee 镜像，使用如下命令替换上述命令

```
git remote add upstream https://gitee.com/FurryGamesIndex/games.git
```

## 每次准备添加或改动前

好了，开始进行每次贡献之前，你都要将上游最新的变化同步

```
git fetch upstream
```

然后，基于当前上游最新版本创建一个分支

```
git checkout -b 分支名 upstream/master
```

## 将你的修改上传到你的 fork 仓库

```
git push -u origin 分支名
```

## 创建 PR 吧

从这个新分支向我们提交 Pull Request！

## 不必删除任何事

你可以保留你的本地存储库和 fork，下次贡献时，重复执行 “每次准备添加或改动前” 步骤即可

## PS: 为 git 设置代理服务器

如果你在一个到 github 服务器速率受限的地区，尝试使用代理服务器优化体验

```
git config --global http.proxy 'socks5://127.0.0.1:1080'
```