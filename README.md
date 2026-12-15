# xq-com-treegrid
新齐通用后台管理页面系统的可拖动的树状表格页面的js、css等前端程序的composer包。

> ⚠️ 注意：本项目依赖的 `php-xqkeji` 扩展（源码仓库：https://github.com/xqkeji/php-xqkeji）为**闭源软件**。本仓库采用 Apache-2.0 协议仅适用于本仓库内的代码，不涉及、不涵盖 `php-xqkeji`。

## 产物来源

`src/` 是 npm 包 [`xq-treegrid`](https://www.npmjs.com/package/xq-treegrid) 的 `dist/` 浏览器产物镜像（js + css + images，逐字节一致），
由 `xq-treegrid` 仓库的 `.githooks/pre-push` 在推 `v*` 标签时自动同步并推到本仓库 `main`——只推 commit、不打标签，
所以发 npm 版时不需要手工拷贝。本包的版本仍由人工 `git tag` 开闸（Packagist 认 tag 出新版，同步 commit 只推进 `dev-main`）。

