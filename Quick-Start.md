# 快速开始

## 环境要求

- Java 17
- Maven 3.9 或兼容版本
- Node.js 和 npm
- Docker Desktop，且 Docker daemon 可用

## 启动本地服务

先在项目根目录的环境配置中提供 PostgreSQL 所需变量：

```text
POSTGRES_DB
POSTGRES_USER
POSTGRES_PASSWORD
```

不要把真实密码提交到仓库。首次本地登录所需的引导账号也应通过环境变量或本地密钥管理注入，不要写入公开文档或代码。

启动数据库、API 和 Worker：

```bash
docker compose up -d postgres api worker
```

启动前端开发服务器：

```bash
cd frontend
npm install
npm run dev
```

## 默认地址

- 前端：<http://localhost:5173>
- 后端：<http://localhost:8080>
- 健康检查：<http://localhost:8080/actuator/health>

如果 5173 已被占用，Vite 会选择其他可用端口。前端 API 使用同源 `/api/*` 路径；生产环境必须由 Pages 项目或边缘反向代理把这些请求转发到可访问的 Spring Boot API，不能指向本机 `localhost`。

## 首次使用建议

1. 登录排课系统并选择一个学期。
2. 先准备教师、班级、课程、教室和教学需求。
3. 使用 `MASTER_DATA v1` 模板导入，或在基础数据页面逐项维护。
4. 完成数据预检并修复缺失引用、重复编码和资源不足。
5. 配置可用性和排课规则后提交异步求解。
6. 检查候选版本、未排任务和约束报告。
7. 人工调整并锁定必要课程，完成独立校验后再发布。

## Cloudflare Pages 前端构建

从仓库根目录执行：

```bash
npm ci
npm run build
```

发布目录为 `dist/`。也可以把 Base directory 设置为 `frontend`，发布目录设置为 `frontend/dist`。Pages 只负责静态前端，API 仍需要单独部署并配置 `/api/*` 反向代理。
