# How to deploy

> 部署到 GitHub Pages，每个步骤都给了对应的 Git 命令。

## 1. 在 GitHub 上新建仓库

在你的 GitHub 账号下创建一个 **public** 仓库，名字必须是：

```
<你的用户名>.github.io
```

例如用户名为 `CodeSeed`，则创建 `CodeSeed.github.io`。

> 一个账号只能有一个同名仓库，创建后仓库地址就是你的主页：
> `https://<你的用户名>.github.io`

## 2. 把本地仓库关联到远程

```bash
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/<你的用户名>/<你的用户名>.github.io.git
git push -u origin main
```

## 3. 开启 GitHub Pages

1. 打开仓库页面 → **Settings** → **Pages**
2. 在 **Source** 下选 **Deploy from a branch**
3. Branch 选 `main`，目录选 `/ (root)`
4. 点击 **Save**

第一次部署大约需要 1-2 分钟。之后每次 `git push` 都会自动重新部署。

## 4. 等待 & 验证

等几分钟后打开 `https://<你的用户名>.github.io`，生效后页面就完成了。

> GitHub Pages（免费版）每次都自动更新，后续改代码只需 `git push`。
> 首次部署如果访问是 404，稍等几分钟再刷新。若仍失败，检查仓库是否为 **public**、分支是否为 `main`。

---

> 部署前，确保 `index.html` 中的 GitHub 链接（Hero 区、联系区、项目卡片）已替换为你的真实仓库地址。
> 默认使用 `/CodeSeed/CodeSeed.github.io` 作为占位链接，部署后自动指向同仓库下的页面。