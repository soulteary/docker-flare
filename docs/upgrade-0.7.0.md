# 升级到 Flare 0.7.0

本仓库的默认、登录、私有和 Traefik 部署示例使用已发布的 [Flare 0.7.0](https://github.com/soulteary/flare/releases/tag/0.7.0)。应用镜像标签不带 `v`。

1. 停止写入并备份完整 `app/` 目录（含 `.flare-security/`）、Compose、`.env` 和外部密钥。
2. 保留原有项目名、卷、挂载路径和访问配置，将服务的 `image` 更新为 `soulteary/flare:0.7.0`。
3. 在原部署目录运行 `docker compose pull flare` 和 `docker compose up -d --force-recreate flare`。
4. 运行 `docker compose exec flare flare --version`，确认版本为 `0.7.0`。检查导航读取、设置保存和重启后的状态，并用独立无 Cookie 窗口核对匿名访问权限。

0.7.0 支持自定义配色和主题文件。请备份主题目录。自定义页脚若引用旧版图标路径，请按[上游升级说明](https://github.com/soulteary/flare/blob/0.7.0/docs/release-0.7.0.md)调整。使用外部主题遇到显示异常时，可加上 `?theme-safe-mode` 临时检查。完整变更和行为说明以[应用发布记录](https://github.com/soulteary/flare/releases/tag/0.7.0)和[对应版本文档](https://github.com/soulteary/flare/blob/0.7.0/docs/README.md)为准。

已于 2027-01-01 核对 Docker Hub 与 GHCR 的公开多架构索引。两个仓库的摘要相同。

```text
soulteary/flare:0.7.0@sha256:135f4449fbf309d8d0c68afb02400c38175e4270cd0252c43451c3de36472931
```

索引包含 Linux amd64、arm64、arm/v6 和 arm/v7。示例继续使用明确的版本标签。需要不可变部署时可以使用上述完整引用。此核对覆盖公开镜像元数据与部署配置，不代表已完成所有浏览器的真机测试。

需要回滚时，停止实例并恢复升级前的完整数据与配置备份，再切换镜像。不要只换旧镜像而继续使用新版本已修改的数据。
