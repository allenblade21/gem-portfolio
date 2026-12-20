# 宝石笔记（gem-portfolio）

个人宝石知识库，用 [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) 搭建，推送到 `main` 后由 GitHub Actions 自动发布到 GitHub Pages。

网站地址：https://allenblade21.github.io/gem-portfolio/

## 怎么加内容

1. 在 `docs/` 下新建或修改 `.md` 文件（图片放 `docs/assets/`）。
2. 如果是新页面，在 `mkdocs.yml` 的 `nav` 里加一行。
3. 提交到 `main`，一两分钟后网站自动更新。

## 本地预览

```bash
pip install -r requirements.txt
mkdocs serve
```

然后打开 http://127.0.0.1:8000 。

## 绑定自定义域名和 Cloudflare

见 [docs/custom-domain.md](docs/custom-domain.md)（不在网站导航里显示）。
