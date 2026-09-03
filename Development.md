# 开发指南

## 目录结构

```text
class-schedule/
  backend/       Spring Boot API、领域模块和后端测试
  frontend/      Vue 应用、组件和前端测试
  scripts/       备份、恢复和外部数据转换脚本
  docs/          设计、实现审计和验证记录
  datasets/      小规模可行/不可行和示例数据
  docker-compose.yml
  README.md
```

后端按 identity、masterdata、calendar、teaching、constraint、schedule、solver、importexport、publication 和 audit 等边界组织。业务数据库实体和 Timefold Planning DTO 分离，求解器不直接修改业务数据库。

## 本地开发

启动 PostgreSQL、API 和 Worker：

```bash
docker compose up -d postgres api worker
```

单独启动 API：

```bash
cd backend
mvn spring-boot:run
```

单独启动 Worker：

```bash
SPRING_PROFILES_ACTIVE=worker \
SERVER_PORT=8081 \
mvn -f backend/pom.xml spring-boot:run
```

启动前端：

```bash
cd frontend
npm install
npm run dev
```

## 代码和数据约束

- 使用稳定业务 code 做跨表关联，同时保留数据库 ID。
- 不把规则全部塞入无类型 JSON；规则必须有类型、severity、weight、参数和作用域校验。
- 不让求解器直接写入业务数据库。
- 不在同步 HTTP 请求中等待长时间求解。
- 不通过放宽 Hard 约束来伪造成功课表。
- 不原地覆盖已发布版本。
- 不把 Excel 当作长期数据库。
- 不将本机路径、密码、Token、密钥或内部运行证据提交到公开 Wiki。

## 前端构建

根目录支持 npm workspace：

```bash
npm ci
npm run build
```

也可以进入 `frontend` 执行 `npm ci` 和 `npm run build`。前端构建产物位于 `frontend/dist`；根目录构建会将其复制为 `dist/`。

## 依赖和许可证

前端依赖应使用 lockfile 保证可复现。后端和前端都应生成 SBOM，并保留第三方许可证声明。正式分发前需要人工复核应用依赖、基础镜像、系统包和字体许可证，不能只根据应用依赖清单下结论。
