# 测试与当前状态

## 常用验证

后端：

```bash
cd backend
mvn test
mvn package
```

前端：

```bash
cd frontend
npm ci
npm run test:run
npm run build
```

根目录构建：

```bash
npm ci
npm run build
```

镜像构建：

```bash
docker build -t class-schedule-api:local .
```

Testcontainers/Flyway 集成测试需要可用的 Docker daemon，应在具备该条件的 CI 测试任务中执行后再构建后端镜像。

## 求解器基准

普通测试默认跳过规模基准。需要显式运行时：

```bash
mvn -Drun.solver.benchmark=true \
  -Dsolver.benchmark.termination-ms=3000 \
  -Dtest=SolverBenchmarkTest test
```

需要验证 Hard 约束收敛时使用更长预算并要求零 Hard：

```bash
mvn -Drun.solver.benchmark=true \
  -Dsolver.benchmark.termination-ms=10000 \
  -Dsolver.benchmark.require-zero-hard=true \
  -Dtest=SolverBenchmarkTest test
```

## 已有验证结论

截至当前项目验证记录：

- 前端依赖已锁定，前端测试和构建通过。
- 后端 Java 17 编译和测试通过。
- 认证、CSRF、角色写入边界、Job 所有权和已发布/归档不可变性已有回归覆盖。
- staging-like Compose 的 PostgreSQL、API、Worker 和前端健康检查通过。
- 隔离数据库备份、恢复和数据一致性核对通过。
- 示例求解达到 `0hard/0medium/0soft`。

## 尚未完成或需要人工确认

- 完整用户管理和正式跨用户 RBAC。
- 真实中型 K-12 数据的首解、总时长、不可行率、取消率和资源消耗基准。
- 复杂合班拆分、分层走班、跨午休规则和完整教师空档可视化。
- Playwright 截图型验收、移动视口、浏览器 network/console 以及真实 Excel/PDF 下载回执。
- Worker deadline 告警、Outbox、生产部署编排和数据库 runtime 最小权限。
- 正式 RPO/RTO、异地加密备份和灾备演练。
- 应用、基础镜像、系统包和字体的许可证最终确认。

因此当前状态应记录为 **PASS WITH RESIDUAL RISK**，而不是“生产就绪”。每次源代码、依赖、数据库迁移、镜像或部署配置发生变化后，都应重新执行与变更风险匹配的验证。
