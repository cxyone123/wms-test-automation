# wms-test-automation

软件测试实习项目：围绕本地部署的开源仓库管理系统 **GreaterWMS**（Django + Django REST Framework + SQLite）做接口测试，沉淀测试点导图、测试用例、缺陷单、Postman 接口集合和每周复盘笔记。

## 一、项目速览

| 产出 | 位置 | 规模 |
| --- | --- | --- |
| 测试点思维导图 | `docs/WMS仓储管理系统.xmind`（预览图 `.png`） | 5 大模块 · 22 分支 · 92 条测试点 |
| 测试用例 | `testcases/WMS测试用例.xlsx` | 5 个 Sheet：73 条用例 + 54 条 Postman 实测记录 |
| 缺陷单 | `docs/模拟缺陷单.md` | 11 条（高 7 · 中 4），BUG-001 ~ BUG-011 |
| Postman 集合 | `postman/GreaterWMS第二周-供应商与仓库.postman_collection.json` | 6 个文件夹 · 54 请求 · 57 断言（Runner 全部通过） |
| 实测截图 | `docs/screenshots/` | 3 张 |
| 学习复盘 | `notes/` | 第一周、第二周复盘手记 + 踩坑速查 + SQL 笔记 |

## 二、被测系统与本地环境

- GreaterWMS 本地部署：<http://127.0.0.1:8008>（源码 `C:\Users\cxy\dev\GreaterWMS`，Django 4.1.2 + DRF + SQLite）
- 启动方式：双击 `C:\Users\cxy\dev\GreaterWMS\start_greaterwms.bat`（daphne 固定 8008 端口）
- 在线接口文档：Swagger `/api/debug/` ｜ Redoc `/api/docs/`
- 演示账号：`cxy / 123`（首次 `POST /register/` 自动生成演示数据，注册 body 字段为 `name`、`password1`、`password2`）
- 数据库文件：`C:\Users\cxy\dev\GreaterWMS\db.sqlite3`（SQLite；要直接改数据前先复制一份备份）

## 三、目录结构

```text
wms-test-automation/
├── README.md                      # 本文件：项目总览 + 怎么跑
├── docs/                          # 文档与证据
│   ├── WMS仓储管理系统.xmind       # 测试点思维导图（XMind 可直接打开）
│   ├── WMS仓储管理系统.png         # 思维导图预览图
│   ├── 模拟缺陷单.md               # 11 条缺陷单（BUG-001 ~ BUG-011）
│   └── screenshots/               # 第二周 Postman 实测截图（3 张）
├── postman/                       # 导出的 Postman 集合
│   └── GreaterWMS第二周-供应商与仓库.postman_collection.json
├── testcases/                     # 测试用例与实测记录
│   └── WMS测试用例.xlsx            # 73 条用例 + 54 条实测记录（5 个 Sheet）
├── notes/                         # 每周学习复盘与踩坑笔记
│   ├── README.md                  # 笔记目录说明
│   ├── week1-模块1复盘学习手记.docx
│   ├── week2-供应商与仓库接口测试复盘学习手记.docx
│   ├── troubleshoot.md            # 踩坑速查（状态码 / 序列化器 / 恢复原值 / Sheet）
│   └── sql_notes.md               # 第三周 SQL 笔记（进行中）
└── sql/                           # SQL 练习
    ├── schema.sql                 # 表结构（V1 手写版，待按真实库重写）
    └── practice.sql               # 第三周 SQL 练习（进行中）
```

## 四、怎么跑（以第二周 Postman 集合为例）

1. **启动被测系统**：双击 `C:\Users\cxy\dev\GreaterWMS\start_greaterwms.bat`，浏览器打开 <http://127.0.0.1:8008> 能显示页面就是启动好了。
2. **导入集合**：Postman 左上角 Import → 选 `postman/GreaterWMS第二周-供应商与仓库.postman_collection.json`。
3. **确认变量**：点集合名 → 右侧 Variables 看 `base_url=http://127.0.0.1:8008`、`warehouse_id=1`（`token` 不用手填，登录请求会自动写入）。
4. **用 Runner 跑**：点集合右侧 ▶ Run → 确认 54 个请求全部勾选、Iterations = 1、**取消勾选**「Stop run if an error occurs」→ Start run。
5. **看结果**：约 7 秒跑完，顶部应为 **All 57 / Passed 57 / Failed 0 / Skipped 0 / Errors 0，Duration 7s 332ms**（对应截图 `docs/screenshots/postman-第二周-run-result.png`）。
6. **核对数据恢复原值**：集合最后几条请求 SUP-A14（`/supplier/` count = 41）、WH-09、WH-A12（仓库 1 仍是 Center Warehouse / hangzhou）会自动断言通过。

> 注意：`00-登录（先跑这个）` 必须排第一个跑（Runner 默认按集合顺序执行）；集合里带 `[缺陷 BUG-xxx]` 的 8 个请求断言的是「错误表现」，绿色只代表缺陷稳定复现，不代表系统没有 bug。

## 五、测试资产明细

### 5.1 测试用例 Excel（5 个 Sheet）

| Sheet | 内容 | 规模 |
| --- | --- | --- |
| 接口测试用例 | 第一轮基础接口用例：入库 12 + 出库 12 + 库存 6 | 30 条 |
| 登录与权限用例 | 登录、token、operator 相关用例 | 8 条 |
| 商品与供应商异常用例 | 商品异常 22 条 + 供应商异常 13 条 | 35 条 |
| 用例说明 | 版本记录、环境、编号规则、缺陷清单、第二周实测说明（V4） | 87 行 |
| 第二周Postman实测记录 | 54 条 Postman 实测：请求、实测 HTTP、关键返回、断言数、结论、关联缺陷 | 54 行 |

第一轮 38 条：通过 35，失败 3；第二轮 35 条：通过 21，失败 14；累计 73 条（通过 56，失败 17），另加第二周 54 条实测记录。执行前先看「用例说明」Sheet。

### 5.2 缺陷单汇总（11 条：高 7 · 中 4）

| 编号 | 缺陷标题 | 模块 | 严重 | 优先级 |
| --- | --- | --- | --- | --- |
| BUG-001 | 缺少 `operator` 请求头调用入库明细接口 `/asn/detail/` 返回 HTTP 500 | 入库单（ASN）/ 鉴权 | 高 | P1 |
| BUG-002 | 入库明细 `goods_code` 不存在时返回 HTTP 500 | 入库单（ASN） | 高 | P1 |
| BUG-003 | 入库明细 `goods_qty` 缺失或非数字时返回 HTTP 500 | 入库单（ASN） | 中 | P2 |
| BUG-004 | 新增商品缺少部分必填字段或 `goods_w` 非数字时返回 HTTP 500 | 商品 goods | 高 | P1 |
| BUG-005 | 商品 PATCH 部分更新只传变更字段时返回 HTTP 500 | 商品 goods | 高 | P1 |
| BUG-006 | 修改接口未校验唯一性：商品 `goods_code` / 供应商 `supplier_name` 可改成已存在值 | 商品 / 供应商 | 中 | P2 |
| BUG-007 | 新增供应商缺少 `supplier_name` 或请求体为空时返回 HTTP 500 | 供应商 supplier | 中 | P2 |
| BUG-008 | 新增商品可传负数重量/尺寸/成本/价格，`unit_volume` 计算为负 | 商品 goods | 中 | P2 |
| BUG-009 | 新增仓库缺少 `warehouse_name` 或 `warehouse_name` 非字符串时返回 HTTP 500 | 仓库 warehouse | 高 | P1 |
| BUG-010 | 仓库 PATCH 只传要改的字段（不带 `warehouse_name`，含空 PATCH）返回 HTTP 500 | 仓库 warehouse | 高 | P1 |
| BUG-011 | `GET /warehouse/multiple/` 不带 token 即可读取全部仓库并泄露 `openid` | 仓库 / 鉴权 | 高 | P1 |

每条缺陷的前置条件、复现请求、实际结果、预期结果、影响范围、修复建议、回归验证见 `docs/模拟缺陷单.md`。

### 5.3 第二周 Postman 集合（6 个文件夹 · 54 请求 · 57 断言）

| 文件夹 | 用例编号 | 请求数 | 说明 |
| --- | --- | --- | --- |
| 00-登录（先跑这个） | LOGIN | 1 | 登录成功，Tests 把 `data.openid` 写入 `{{token}}` |
| 01-供应商 supplier 正向 | SUP-01 ~ 08 | 8 | 新增、查询、改字段、PUT、删除、核对 count |
| 02-仓库 warehouse 正向 + 业务规则 | WH-01 ~ 09 | 9 | 查询、改城市 / 改回、PUT、重名、只允许 1 个仓库 |
| 03-鉴权异常 | AUTH-01 ~ 10 | 10 | 无 token / 空 token / 错 token；AUTH-10 是 BUG-011 |
| 04-供应商 supplier 参数 / 业务异常 | SUP-A01 ~ A14 | 14 | 缺字段、类型错、重名、不存在的 id、BUG-006 / 007 复现 |
| 05-仓库 warehouse 参数 / 业务异常 | WH-A01 ~ A12 | 12 | 缺字段、超长、重名、PATCH 只传 city（BUG-009 / 010） |

### 5.4 学习复盘（notes/）

- `notes/week1-模块1复盘学习手记.docx`：第一周从零搭起测试资产的全过程，每一步「怎么做 + 为什么」。
- `notes/week2-供应商与仓库接口测试复盘学习手记.docx`：第二周手动摸底、搭集合、跑 Runner、回填 Excel、写缺陷单、提交 GitHub 的全过程，附录有名词解释。
- `notes/troubleshoot.md`：踩坑速查（HTTP 200 / 500、序列化器、恢复原值、Sheet、Runner 注意点、Git）。
- `notes/sql_notes.md`：第三周 SQL 笔记（周三开始填）。

## 六、接口约定速查

| 项目 | 说明 |
| --- | --- |
| 登录 | `POST /login/` body `{"name","password"}` → `data.openid` 作为 token |
| 请求头 | `token` = 登录返回的 openid（64 位）；`operator` = staff.id（cxy 为 1） |
| 成功响应 | HTTP 200 + JSON；列表为 `{count, next, previous, results}` |
| 业务校验失败 | HTTP 200 + `{"detail":"...","status_code":500}`（`utils/my_exceptions.py` 统一包装） |
| 参数校验失败 | HTTP 200 + `{"字段":["提示"],"status_code":400}`（走 serializer 时） |
| 未捕获异常 | HTTP 500 + Django 错误页（BUG-001 ~ 003、004、005、007、009、010 均属此类） |
| 写操作约定 | 测完把数据恢复原值：新增的删掉、改过的写回原值，跑完用 SUP-A14 / WH-09 / WH-A12 断言核对 |

## 七、测试记录（按轮次）

### 第一轮：模块一测试资产（2026-12-26）

| 文件 | 内容 | 规模 |
| --- | --- | --- |
| `docs/WMS仓储管理系统.xmind` | 5 大模块测试点导图：登录与鉴权 / 入库单（ASN）/ 出库单（DN）/ 库存查询 / 权限与越权 | 5 模块 · 22 分支 · 92 条测试点 |
| `testcases/WMS测试用例.xlsx` | Sheet1 接口测试用例 30 条（入库 12 + 出库 12 + 库存 6）；Sheet2 登录与权限用例 8 条；Sheet4 用例说明（环境、状态字典、缺陷清单、复现顺序） | 38 条：通过 35，失败 3 |
| `docs/模拟缺陷单.md` | BUG-001 缺少 `operator` 请求头返回 500；BUG-002 商品编码不存在返回 500；BUG-003 数量缺失/非数字返回 500 | 3 条（高 2 · 中 1） |

### 第二轮：商品与供应商异常场景（2026-12-29）

在商品（goods）与供应商（supplier）两个基础资料模块的增删改查跑通后，补充 **异常场景** 测试，全部在本地 8008 服务逐条实测：

| 文件 | 内容 | 规模 |
| --- | --- | --- |
| `testcases/WMS测试用例.xlsx` → Sheet3「商品与供应商异常用例」 | 商品异常 22 条（WMS-GDS-001 ~ 022）+ 供应商异常 13 条（WMS-SUP-001 ~ 013）：缺必填字段、类型非法、重复编码/重名、关联数据不存在、注入字符、空请求体、无 token、不存在的 id、PUT/PATCH 差异、负数校验等 | 35 条：通过 21，失败 14 |
| `docs/模拟缺陷单.md` → BUG-004 ~ BUG-008 | BUG-004 商品新增缺部分必填字段/类型错返回 500（高）；BUG-005 商品 PATCH 部分更新返回 500（高）；BUG-006 修改未校验唯一性导致重复编码/重名（中）；BUG-007 供应商新增缺 `supplier_name` 返回 500（中）；BUG-008 商品重量/尺寸/成本/价格可传负数（中） | 5 条（高 2 · 中 3） |

> 核心发现（面试可讲）：`goods/views.py` 的 `create()/partial_update()` 在 `serializer.is_valid()` 之前直接用 `data['goods_w']`、`data['goods_supplier']` 等字段做计算和关联校验 —— 走 serializer 的字段（`goods_desc`、`goods_weight` 等）缺失时正常返回 `status_code=400` JSON，而提前裸取的字段缺失时抛 `KeyError`/`ValueError` 变成 HTTP 500 错误页。同一接口出现“两条校验路径”，这就是 BUG-004/005/007 的共同根因；修改路径则漏掉了创建时的唯一性校验（BUG-006）。

### 第三轮：第二周任务 —— 供应商 + 仓库 Postman 接口测试（2026-12-29）

按执行手册第 2 周要求，把供应商（supplier）与仓库（warehouse）两个模块的正向 + 异常场景做成**可一键复现**的 Postman 集合，在本机 8008 服务上实际跑完并留下截图证据：

| 文件 | 内容 | 规模 |
| --- | --- | --- |
| `postman/GreaterWMS第二周-供应商与仓库.postman_collection.json` | 6 个文件夹：00-登录（先跑这个）｜01-供应商正向 8 条（SUP-01 ~ 08）｜02-仓库正向 + 业务规则 9 条（WH-01 ~ 09）｜03-鉴权异常 10 条（AUTH-01 ~ 10）｜04-供应商参数 / 业务异常 14 条（SUP-A01 ~ A14）｜05-仓库参数 / 业务异常 12 条（WH-A01 ~ A12）；用集合变量（token、supplier_id、supplier_b_id、warehouse_id 等）把请求串成一条链 | 54 请求 / 57 条断言 |
| `docs/screenshots/` | `postman-第二周-run-result.png`（Runner 结果 All 57 / Passed 57）、`postman-第二周-缺陷条目.png`（缺陷复现条目）、`postman-第二周-WH-A05-500.png`（WH-A05 的 500 响应） | 3 张 |
| `testcases/WMS测试用例.xlsx` → Sheet5「第二周Postman实测记录」 | 54 行实测记录：请求、实测 HTTP、关键返回（断言要点）、断言数、结论、关联缺陷；「用例说明」升级 V4 并新增第十节 | 54 条 |
| `docs/模拟缺陷单.md` → BUG-009 ~ BUG-011 | BUG-009 新增仓库缺 `warehouse_name` / 类型非字符串返回 500（高）；BUG-010 仓库 PATCH 不带 `warehouse_name` 返回 500（高）；BUG-011 `/warehouse/multiple/` 无鉴权可读全部仓库并泄露 `openid`（高） | 3 条（高 3） |

> 实测结果（2026-12-29，Iteration 1）：**All 57 / Passed 57 / Failed 0 / Skipped 0 / Errors 0，Duration 7s 332ms**。
>
> 核心发现（面试可讲）：
> 1. `warehouse/views.py` 的 `create()`（第 69 行）/ `partial_update()`（第 104 行）在 `serializer.is_valid()` 之前就 `len(data['warehouse_name'])` —— 字段缺失 `KeyError`、传数字 `TypeError` 都是 HTTP 500 错误页（BUG-009 / 010），与 BUG-004 / 005 / 007 是同一个“两条校验路径”根因。
> 2. 校验顺序会“抢答”：账号已有 1 个仓库时，缺 `warehouse_city` 的请求先被第 75 行的数量检查拦成 `You Just Can Add 1 Warehouse`，走不到 serializer 的字段提示（WH-A04、WH-A11 只作观察记录，未单独立缺陷）。
> 3. `MultipleViewSet`（`/warehouse/multiple/`）写了 `authentication_classes = []`、`permission_classes = []`，且 `get_queryset()` 没按 openid 过滤 —— 不带 token 返回全表，还把 `openid`（就是请求头 `token` 的值）吐了出来（BUG-011）。
> 4. **Runner 全绿 ≠ 没有缺陷**：8 个缺陷复现请求（WH-A01、WH-A03、WH-A05、WH-A06、AUTH-10、SUP-A01、SUP-A07、SUP-A12）的断言写的是“实际错误表现”，绿色只代表稳定复现；缺陷修好后这些断言会变红，正好当作回归信号。

## 八、更新记录

- **2026-12-30（第三周周一）**：整理仓库结构 —— 新增 `notes/`（第一周、第二周复盘手记、`troubleshoot.md` 踩坑速查、`sql_notes.md`）与 `sql/practice.sql` 练习模板；README 重写为「项目速览 + 环境 + 怎么跑 + 资产明细 + 测试记录」格式。
- **2026-12-29（第三轮）**：新增 Postman 集合「GreaterWMS 第二周：供应商 + 仓库」（54 请求 / 57 断言，Runner 全通过）与 3 张实测截图；新增缺陷 BUG-009 ~ BUG-011（累计 11 条：高 7 · 中 4）；Excel 新增 Sheet5「第二周Postman实测记录」，「用例说明」升级 V4。
- **2026-12-29**：新增 Sheet3「商品与供应商异常用例」35 条（商品 22 + 供应商 13），新增缺陷 BUG-004 ~ BUG-008（缺陷单累计 8 条）；用例说明升级到 V3（累计 73 条：通过 56，失败 17）。
- **2026-12-27**：演示账号统一为 `cxy / 123`；后端固定使用 8008 端口（`start_greaterwms.bat` 启动 daphne）。
- **2026-12-26**：模块一完成 —— 测试点导图按 GreaterWMS 真实接口重写（删除批次、多角色权限、并发幂等等不适用节点）；测试用例扩充到 38 条并新增接口路径、请求方式、请求参数、预期响应码、数据库预期结果等列；新增 3 条模拟缺陷单。
- 早期：初始化仓库，上传思维导图 V1、`sql/schema.sql` 与 3 条测试用例。