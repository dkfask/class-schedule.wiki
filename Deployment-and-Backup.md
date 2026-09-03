# 部署与备份

## 服务组成

默认 Docker Compose 包含：

- `postgres`：PostgreSQL 事实源
- `api`：Spring Boot API
- `worker`：以 worker profile 运行的求解进程

staging-like Compose 还包含前端容器，并要求数据库和引导账号配置完整。镜像和基础镜像可以使用固定 digest，但固定 digest 的本地验证不等于生产发布批准。

## 必需配置

根据部署环境配置以下变量，并通过平台密钥管理注入值：

```text
POSTGRES_DB
POSTGRES_USER
POSTGRES_PASSWORD
DATABASE_URL
DATABASE_USERNAME
DATABASE_PASSWORD
APP_AUTH_BOOTSTRAP_USERNAME
APP_AUTH_BOOTSTRAP_PASSWORD
```

`APP_PDF_FONT_PATH` 是可选的 CJK TTF/TTC 字体路径。未配置时，PDF 可能使用西文回退字体，中文字符不保证正常显示。

不要把任何配置值、密码、Token、私有地址或个人信息写入 Wiki、镜像标签或提交记录。

## Cloudflare Pages

前端是静态站点，构建命令和目录如下：

```text
Build command: npm run build
Build output directory: dist
```

可选部署命令为 `npm run deploy:pages`，并由平台提供 `CLOUDFLARE_PAGES_PROJECT`。项目提供 SPA 回退规则。生产环境仍必须把 `/api/*` 反向代理到可访问的 API，并配置 TLS、认证、数据库和日志策略。

## PostgreSQL 备份

备份脚本使用 `pg_dump` 输出自定义格式文件：

```bash
BACKUP_DIR=/path/to/backups ./scripts/backup.sh
```

脚本支持 `COMPOSE_FILE`、`COMPOSE_PROJECT_NAME`、`POSTGRES_SERVICE`、`POSTGRES_USER` 和 `POSTGRES_DB`。建议对备份加密、异地保存并按策略保留多份，不要把备份文件提交到 Git 或 Wiki。

## 恢复

恢复会覆盖目标数据库数据，只能在确认目标、停写维护窗口和备份已可用的前提下执行：

```bash
BACKUP_FILE=/path/to/class_schedule_backup.dump ./scripts/restore.sh
```

恢复后应核对：

- PostgreSQL 和 Flyway 版本
- 版本数量和 assignment 数量
- 已发布版本不可变触发器状态
- 用户认证和权限边界
- 前端、API 和 Worker 健康状态

当前已有隔离容器中的备份恢复演练证据，但实测耗时和零记录差异不等同于正式业务 RPO/RTO。异地备份、加密、灾备演练、告警和数据库 runtime 最小权限仍需由运维负责人确认。

## 发布注意事项

当前项目可以作为本地或 staging-like 发布候选验证，不能据此宣称生产就绪。正式发布前还应完成真实中型数据性能基准、浏览器自动化验收、真实导出文件回执、生产告警和 Outbox、许可证确认及数据库角色隔离。
