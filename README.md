# Legal

托管我所有 App 的隐私政策（Privacy Policy）和使用条款（Terms of Use）。GitHub Pages 自动渲染为 HTML。

## URL 结构

```
https://hacksman.github.io/legal/                   # 首页（列出所有 App）
https://hacksman.github.io/legal/<app>/privacy/     # 中文隐私政策（默认）
https://hacksman.github.io/legal/<app>/privacy/en/  # 英文
https://hacksman.github.io/legal/<app>/terms/       # 中文使用条款
https://hacksman.github.io/legal/<app>/terms/en/    # 英文
```

## 加一个新 App

1. 复制 `_template/_app/` 整个目录到根目录，重命名为 App 的小写英文名（如 `myapp/`）
2. 把 4 份 markdown 里所有 `{{APP_NAME}}` / `{{BUNDLE_ID}}` / `{{CONTACT_EMAIL}}` / `{{LAST_UPDATED}}` 占位替换成实际值
3. 编辑 `index.md` 加一行链接到新 App 的隐私政策入口
4. `git commit && git push` — 几秒后 GitHub Pages 自动 deploy

## 本地预览（可选）

```sh
bundle install
bundle exec jekyll serve
```

不预览也行，直接 push 看线上。

## 自定义域名（可选）

把 `legal.snapsafe.app`（或别的）CNAME 到 `hacksman.github.io`，然后在仓库根目录加一个 `CNAME` 文件，内容写域名，push。
