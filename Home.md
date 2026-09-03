# Class Schedule 项目 Wiki

独立中小学排课系统，面向单校、行政班和排课员编辑场景。教师和管理人员可以只读查看已发布课表。

## 快速导航

- [项目概览](Project-Overview)
- [快速开始](Quick-Start)
- [业务流程](User-Workflow)
- [主数据与 Excel 导入](Master-Data-Import)
- [开发指南](Development)
- [部署与备份](Deployment-and-Backup)
- [测试与当前状态](Testing)

## 核心流程

```text
选择学期
  -> 导入或维护基础数据
  -> 配置排课规则
  -> 数据预检
  -> 自动排课
  -> 人工调整和锁定
  -> 冲突校验
  -> 发布课表
  -> 查询、打印和导出
```

## 当前状态

项目已经形成可运行的 MVP 和本地发布候选，包含主数据、Excel 导入、异步求解、版本管理、手工调整、发布门禁和课表导出等能力。

当前结论为 **PASS WITH RESIDUAL RISK**。这表示已有本地构建、测试、健康检查和备份恢复证据，但不等同于生产发布批准。完整 RBAC、真实中型数据性能、生产告警、数据库最小权限、正式 RPO/RTO 和部分浏览器及导出验收仍需完成。

## 设计原则

- 只有全部任务已分配、Hard 约束为零并通过独立校验，候选版本才可发布。
- 已发布版本不可原地覆盖，修改必须从新草稿或派生版本开始。
- 求解任务异步执行，API、Worker 和 PostgreSQL 分工明确。
- 不复制 GPL/AGPL 项目的代码、页面、数据库脚本或图片。

## 相关仓库

- 源码：[class-schedule](https://github.com/dkfask/class-schedule)
- Wiki：[class-schedule Wiki](https://github.com/dkfask/class-schedule/wiki)
