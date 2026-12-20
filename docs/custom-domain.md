---
search:
  exclude: true
---

# 绑定自定义域名与 Cloudflare（维护笔记）

以 `gems.example.com` 为例，把它换成你自己的域名。

## 1. 把域名接入 Cloudflare

1. 注册 Cloudflare 免费账号，点 **Add a domain**，输入你的根域名，选 Free 计划。
2. 按提示到域名注册商那里，把 NS（域名服务器）改成 Cloudflare 给的两个地址，等它显示 Active。

## 2. 在 Cloudflare 添加解析

- 用子域名（推荐）：添加 `CNAME` 记录，名称 `gems`，目标 `allenblade21.github.io`。
- 用根域名：添加 4 条 `A` 记录指向 `185.199.108.153`、`185.199.109.153`、`185.199.110.153`、`185.199.111.153`。

第一次先把记录设为 **DNS only（灰色云朵）**，等 GitHub 签好 HTTPS 证书再改成 **Proxied（橙色云朵）**。

## 3. 在 GitHub 设置域名

1. 仓库 **Settings → Pages → Custom domain** 填 `gems.example.com`，保存。
2. 在 `docs/` 下新建文件 `CNAME`，内容只有一行域名，提交（防止以后发布时域名被清掉）。
3. 把 `mkdocs.yml` 里的 `site_url` 改成 `https://gems.example.com/`。
4. 等 DNS 检查通过后，勾选 **Enforce HTTPS**。

## 4. 打开 Cloudflare 代理

回到 Cloudflare，把记录改为橙色云朵，并在 **SSL/TLS** 里选 **Full (strict)**，否则可能出现重定向循环。

## 说明

- Cloudflare 免费版在中国大陆没有节点，国内访问会比直连 GitHub 稳一些，但不保证。
- 站点服务器在海外，不需要 ICP 备案。如果以后改用阿里云、腾讯云等国内服务器或 CDN，就需要先办备案。
