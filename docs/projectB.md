下面细化项目 B（原生 Node 对照版），按阶段展开，覆盖功能、技术点、接口、表/实体、测试与性能对照。目标是用最小但具代表性的实现，练习原生能力，同时与 Nest 主项目形成对照。默认栈：Node 18+、TypeORM + Postgres、Redis（缓存/队列 BullMQ）、可选 Meilisearch（只做文档索引）。

## 阶段 0：基础与骨架

- 目标：有最小可运行的 HTTP 服务与配置体系，铺好 DB/Redis 连接与日志。
- 任务
  - 选路由层：原生 `http` 自写轻路由，或用极轻框架（fastify/express 二选一，建议 fastify 便于与 Nest(Fastify) 对照）。
  - 配置：dotenv + 启动校验必需环境变量（DB/REDIS/JWT/MEILI 可选）。
  - 日志：pino（结构化）；请求日志中包含 req-id。
  - TypeORM 连接 Postgres，迁移脚本（可用 TypeORM CLI）。
  - 健康检查：`GET /health`（DB/Redis ping）。
  - 中间件（若用 fastify/express）：CORS、Helmet（安全头）、基础错误处理中间件。

## 阶段 1：Auth（用户）与简化租户

- 目标：完成登录鉴权、极简租户（owner/member）。
- 实体/表
  - users：id, email(unique), password_hash, name, created_at, updated_at
  - tenants：id, name, created_at
  - memberships：id, user_id, tenant_id, role(enum: owner|member), created_at
- 功能
  - 注册/登录（JWT），密码哈希（bcrypt/argon2）。
  - 约定 tenant 来源：header `x-tenant-id` 或 query；校验 membership。
  - RBAC 极简：owner 可管理成员，member 仅访问内容。
- 接口
  - `POST /auth/register`（可同时创建租户并设为 owner）
  - `POST /auth/login`
  - `GET /me`
  - `POST /tenants`（创建）
  - `GET /tenants/:id/members`，`POST /tenants/:id/members`（添加成员/改角色）
- 技术点
  - JWT 签发/校验；中间件提取 userId/tenantId。
  - 输入校验（可用 zod/joi，或手写简单校验）。
- 测试
  - 单测：密码哈希/校验；JWT 校验。
  - e2e：注册→登录→带 token 访问 `/me`；跨租户访问被拒。

## 阶段 2：文档与评论

- 目标：CRUD + 评论 + 基础缓存。
- 实体
  - documents：id, tenant_id, title, content(text/json), version(int), updated_by, created_at, updated_at
  - comments：id, doc_id, user_id, body, created_at
- 功能
  - 文档 CRUD；更新时检查 version（乐观锁），冲突返回 409。
  - 评论新增/分页查询；简单限速（同用户同文档每分钟 N 条）。
  - 缓存：热门/最近文档列表，Redis key `doc:list:${tenant}`，TTL 60~300s；单文档缓存可选。
- 接口
  - `POST /docs`，`GET /docs`（分页）`GET /docs/:id`，`PUT /docs/:id`（需 version）`DELETE /docs/:id`
  - `GET /docs/:id/comments`（分页），`POST /docs/:id/comments`，`DELETE /comments/:id`
- 测试
  - e2e：version 正常/冲突用例；评论分页。
  - 缓存：更新/删除后缓存失效。

## 阶段 3：任务与简易通知

- 目标：任务 CRUD + 状态流转 + 异步通知（队列）。
- 实体
  - tasks：id, tenant_id, title, description, status(enum: todo/doing/done), assignees(jsonb user_id[]), due_date, created_by, updated_at
  - notifications：id, user_id, type(enum: task_assigned|comment_reply|custom), payload(jsonb), read(boolean), created_at
- 功能
  - 任务创建/更新/状态流转；校验 assignees 属于租户。
  - 事件入队（BullMQ）：任务分配/状态变化 → 生成通知记录。
- 接口
  - `POST /tasks`，`GET /tasks`（过滤 status/assignee），`GET /tasks/:id`，`PATCH /tasks/:id`（状态/指派）`DELETE /tasks/:id`
  - `GET /notifications`（分页/未读），`PATCH /notifications/:id/read`
- 测试
  - e2e：任务创建→状态更新→通知队列→落库→查询通知。
  - 单测：队列消费者，状态校验。

## 阶段 4：文件（简化版）

- 目标：练习流与文件操作，可先做单文件上传/下载，再扩展分片。
- 实体
  - files：id, tenant_id, filename, size, mime, storage_path, created_by, created_at
- 功能
  - 上传：multipart/form-data，限制大小/MIME，保存本地 `uploads/tenant/...`。
  - 下载：`GET /files/:id`，流式传输，支持 Range（断点续传）。
  - 可选分片：`POST /files/init` → `POST /files/:id/chunk` → `POST /files/:id/complete`。
- 接口
  - `POST /files`（单文件）
  - `GET /files/:id`
- 技术点
  - `fs` 流，头校验（魔数），MIME/大小校验。
- 测试
  - e2e：上传→下载→越权拒绝；Range 下载。
  - 单测：存储服务。

## 阶段 5：搜索（可选但推荐）

- 目标：用 Meilisearch 做文档/任务搜索。
- 索引
  - documents：id, tenant_id, title, content 摘要, updated_at
  - tasks：id, tenant_id, title, description, status
- 同步
  - 创建/更新/删除时入队同步（复用 BullMQ）。
- 接口
  - `GET /search?q=...&type=document|task&tenant=...`
- 测试
  - e2e：创建文档→搜索命中；删除后失效。

## 阶段 6：WebSocket（实时简化）

- 目标：练习 `ws` 或 fastify/express 的 ws 插件。
- 功能
  - 鉴权：连接时附带 JWT，校验 tenant。
  - 房间：`tenant:{id}:doc:{id}` or `tenant:{id}:task:{id}`。
  - 事件：`comment:new`，`task:update` 广播到房间。
  - 心跳/超时，简单频控。
- 测试
  - e2e：连接→订阅文档→发评论→收到推送。
  - 单测：房间路由与鉴权（可简化）。

## 阶段 7：事件、队列、定时任务、worker 线程

- 事件总线
  - `EventEmitter` 用于应用内事件（如 doc.updated）；对照队列的异步模式。
- 队列（BullMQ）
  - 任务事件、搜索索引、通知生成。
- 定时任务
  - `node-cron`：清理过期文件/重建索引/定期统计。
- worker_threads（CPU 负载演练）
  - 示例任务：Markdown → HTML，或文本摘要；在 worker 中运行，对比主线程阻塞差异。
- 测试
  - 单测：worker 输入输出；cron 的调度（可用假时钟）。

## 阶段 8：安全、限流、运维

- 安全头：Helmet；CSP（可简化为 self）；X-Frame-Options, Referrer-Policy, Permissions-Policy, HSTS（生产）。
- 限流：登录/上传接口按 IP/用户限流。
- CORS：白名单。
- 日志与追踪：req-id；错误分级。
- 健康与监控：`/health`；可选 `/metrics`（prom-client）。
- 优雅停机：处理 SIGTERM，关闭 HTTP、Redis、队列，结束 WS。

## 阶段 9：测试与性能对照

- 单测：核心服务（auth/doc/task/file/search）；中间件（auth/tenant）。
- e2e：Auth 流程、租户隔离、文档 version 409、任务→通知、文件上传下载、搜索、WS 推送。
- 压测对照（可选）
  - 取 1~2 条接口，压测：原生/fastify vs Nest (Express/Fastify) 的 QPS/延迟。
  - 开启/关闭 Redis 缓存的差异。
  - 文件下载 Range 性能。

## 目录建议（简洁版）

- `src/server.ts`（启动 HTTP/WS，注册路由/中间件）
- `src/config`（env 加载/校验）
- `src/db`（typeorm 数据源/实体/迁移）
- `src/modules/*`（auth/tenant/doc/comment/task/notification/file/search）
- `src/queue`（bullmq 实例与 processors）
- `src/events`（EventEmitter）
- `src/ws`（ws server/handlers）
- `src/cron`（定时任务）
- `src/workers`（worker_threads 脚本）
- `test`（unit/e2e）

## 实施建议

- 先完成阶段 0~2（跑通 Auth/租户/文档/评论），再加队列/任务，最后文件、搜索、WS。
- 搜索、分片上传、worker_threads 可视时间决定深度。
- 与项目 A 对照：在相同接口上做简单压测和代码行/复杂度对比，体会框架抽象与原生的取舍。
