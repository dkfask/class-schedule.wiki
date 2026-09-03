# 项目概览

## 项目定位

Class Schedule 是一个独立的中小学排课系统，首期聚焦单校使用、行政班排课和排课员编辑。系统不试图替代完整教务平台，暂不包含成绩、考勤、收费、家长端、学生选课、考试排程、多学校 SaaS 和复杂审批工作流。

## 主要能力

- 学期、星期、节次和作息数据管理
- 年级、行政班、教师、课程、教室和教学需求管理
- 教室容量、类型、特征以及教师、班级、教室可用时间
- `MASTER_DATA v1` Excel 模板导入、预览、校验和确认
- 数据可行性预检和精确到 Sheet、行、列的导入错误
- 异步 Solve Job、状态查询、取消、重试和 Worker 处理
- 草稿、候选、已发布、归档版本，以及版本复制和差异比较
- 班级、教师、教室三维课表视图
- 手工移动、交换、锁定、撤销、重做和调整审计
- Hard、Medium、Soft 分层约束和验证报告
- 已发布课表的 Excel、PDF 导出和打印入口
- UniTime、ITC2007 公开数据到项目模板的转换工具

## 技术架构

```text
Vue Web
   |
Spring Boot API
   |
PostgreSQL + Flyway
   |
持久化 Solve Job 队列
   |
Spring Worker + Timefold Solver
```

默认技术栈：

- 后端：Java 17、Spring Boot、Timefold Solver Community
- 数据库：PostgreSQL、Flyway
- Excel：Apache POI
- 前端：Vue 3、TypeScript、Vite、Pinia、Vue Router、Element Plus、Lucide
- 测试：JUnit 5、ConstraintVerifier、Testcontainers、Vitest、Playwright
- 本地基础设施：Docker Compose

API 负责事务、认证、权限、主数据、版本、校验和任务提交；Worker 负责 CPU 密集型求解。求解不在同步 HTTP 请求中等待完成，候选结果必须经过业务校验后才能发布。

## 版本原则

自动排课、Excel 批量导入和人工调整都通过新版本或派生版本完成，不原地覆盖已发布课表。已发布和归档版本在数据库层保持不可变，发布操作需要通过事务和审计记录完成。

## 发布门禁

候选版本至少需要满足：

1. 全部 LessonOccurrence 已分配。
2. Timefold Hard score 为 0。
3. 独立业务校验器通过。
4. 教师、班级和教室没有硬冲突。
5. 固定课、锁定课、连堂、合班和教室要求未被破坏。
6. 输入快照、规则版本和求解器元数据已保存。
7. 发布操作写入审计日志。

## 许可证边界

项目采用洁净室式业务借鉴和宽松许可证依赖。可以借鉴公开项目的业务概念和约束分类，但不复制 OpenEDU/FET 的 GPL/AGPL 代码、页面、数据库脚本、图片或内部数据结构。正式分发前仍应由许可证负责人复核应用依赖、基础镜像和字体等许可证。
