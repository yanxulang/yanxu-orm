# 贡献指南

## 开发环境

- 言序 1.1.12；
- Git；
- 可访问清单固定的稳定依赖标签；
- 运行真实集成时需要原生 SQLite，以及 PostgreSQL 18、MySQL 8.4、MariaDB 11.8 测试服务。

不要把数据库密码、连接串、证书或令牌写入仓库。真实服务地址应通过当前命令参数或 CI 服务环境传入。

## 本地检查

从仓库根目录串行更新和验证各包锁：

```sh
yanxu 包 更新 .
yanxu 包 锁 --离线 .
yanxu 包 更新 examples
yanxu 包 锁 --离线 examples
yanxu 包 更新 benchmarks
yanxu 包 锁 --离线 benchmarks
yanxu 包 更新 integration/真实数据库
yanxu 包 锁 --离线 integration/真实数据库
```

路径依赖的校验和会随包内容变化；源码、文档、示例或清单变化后必须刷新 `examples`、`benchmarks`和`integration/真实数据库`的锁文件。包解析与缓存命令不要并行运行。

格式、静态检查和规格：

```sh
find src tests examples benchmarks integration -name '*.yx' ! -path 'src/言映.yx' -exec yanxu 格 --写 {} \;
yanxu 格 src/言映.yx > /tmp/言映.yx.formatted
cmp -s src/言映.yx /tmp/言映.yx.formatted
find src tests examples benchmarks integration -name '*.yx' -exec yanxu 查 {} \;
yanxu 试 tests --json
yanxu 文 --json src/言映.yx /tmp/yanxu-orm-api.json
```

`src/言映.yx`的 Release 模块接近当前 YXB 单模块 32 MiB 上限。不要直接对它执行批量 `--写`；格式比对不一致时，应先拆分职责模块，再逐步格式化，并在每一步复跑 Release 构建与模块大小检查。

构建和可执行消费者：

```sh
yanxu 编 . --release -o /tmp/yanxu-orm.yxb
yanxu 编 examples --release -o /tmp/yanxu-orm-example.yxb
yanxu 编 benchmarks --release -o /tmp/yanxu-orm-benchmark.yxb
yanxu 编 integration/真实数据库 --release -o /tmp/yanxu-orm-integration.yxb

yanxu 字节 examples/博客模型.yx
yanxu 行 /tmp/yanxu-orm-example.yxb
yanxu --max-steps 10000000 字节 benchmarks/言映性能.yx -- 5
yanxu --max-steps 10000000 行 /tmp/yanxu-orm-benchmark.yxb -- 5
```

真实数据库消费者的参数见 `integration/真实数据库/主.yx`。SQLite 不接收连接地址；其他后端只使用专用临时数据库，并在测试后确认 `yanxu_orm_it_%` 表已清理。

## 设计要求

- ORM 不打开连接，不复制言库连接池、TLS、日志或线协议职责；
- 公开写入和查询 API 必须保持 SQL 与值分离，标识名先通过模型解析；
- 驱动差异由方言和能力决定，不按名称伪造不支持能力；
- 新增字段类型须同时覆盖验证、SQL 类型、序列化、查询参数和读取；
- 新增条件须覆盖 SQLite、PostgreSQL 与 MySQL 方言，并测试空值和注入边界；
- 新增关系行为须证明查询数量有界、分组键正确且不会隐式加载；
- 事务失败必须同时恢复数据库和实体内存状态；
- 迁移变化须覆盖干运行、校验和、互斥、失败回滚和方言限制；
- 资源上限和稳定错误代码必须有边界测试。

## 测试范围

行为变化至少覆盖正常路径、空值、无效输入、资源限制和失败恢复。数据库相关变化除函数连接规格外，还应进入真实 SQLite/PostgreSQL/MySQL/MariaDB 消费者。

文档示例应使用公开 API 和稳定依赖，不引用内部模块。性能变化应更新或扩展 `benchmarks/`，并保留结果校验，不能提交只计时的空循环。

## 提交与审查

每个可独立验证的行为使用单独提交。提交前检查：

```sh
git status --short
git diff --check
git diff --cached
```

拉取请求应说明兼容性、迁移影响、依赖变化、测试命令和真实数据库范围。使用普通合并保留步骤提交，不重写已经共享的历史。

安全问题不要先提交公开修复分支；按 [SECURITY.md](SECURITY.md)私下协调。
