# wms-test-automation

软件测试实习项目：围绕本地部署的开源仓库管理系统 **GreaterWMS**（Django + Django REST Framework + SQLite）做接口测试练习，沉淀测试点导图、测试用例、缺陷单与后续的自动化脚本。

## 被测系统

- GreaterWMS 本地部署：<http://127.0.0.1:8008>（代码目录 `C:\Users\cxy\dev\GreaterWMS`，Django 4.1.2 + DRF + SQLite）
- 在线接口文档：Swagger `/api/debug/` ｜ Redoc `/api/docs/`
- 演示账号：`cxy / 123`（首次 `POST /register/` 自动生成演示数据，注册 body 字段为 `name`、`password1`、`password2`）

## 目录结构

```text
wms-test-automation/
├── README.md
├── docs/
│   ├── WMS仓储管理系统.xmind     # 测试点思维导图（XMind 可直接打开）
│   ├── WMS仓储管理系统.png       # 思维导图预览图
│   └── 模拟缺陷单.md             # 8 条缺陷单（BUG-001 ~ BUG-008）
├── testcases/
│   └── WMS测试用例.xlsx          # 73 条接口测试用例（4 个 Sheet）
└── sql/
    └── schema.sql                # 表结构（V1 手写版，待按真实库重写）
```

## 模块一：测试资产（已完成，2026-12-26）

| 文件 | 内容 | 规模 |
| --- | --- | --- |
| `docs/WMS仓储管理系统.xmind` | 5 大模块测试点导图：登录与鉴权 / 入库单（ASN）/ 出库单（DN）/ 库存查询 / 权限与越权 | 5 模块 · 22 分支 · 92 条测试点 |
| `testcases/WMS测试用例.xlsx` | Sheet1 接口测试用例 30 条（入库 12 + 出库 12 + 库存 6）；Sheet2 登录与权限用例 8 条；Sheet4 用例说明（环境、状态字典、缺陷清单、复现顺序） | 38 条：通过 35，失败 3 |
| `docs/模拟缺陷单.md` | BUG-001 缺少 `operator` 请求头返回 500；BUG-002 商品编码不存在返回 500；BUG-003 数量缺失/非数字返回 500 | 3 条（高 2 · 中 1） |

## 第二轮：商品与供应商异常场景（2026-12-29）

在商品（goods）与供应商（supplier）两个基础资料模块的增删改查跑通后，补充 **异常场景** 测试，全部在本地 8008 服务逐条实测：

| 文件 | 内容 | 规模 |
| --- | --- | --- |
| `testcases/WMS测试用例.xlsx` → Sheet3「商品与供应商异常用例」 | 商品异常 22 条（WMS-GDS-001 ~ 022）+ 供应商异常 13 条（WMS-SUP-001 ~ 013）：缺必填字段、类型非法、重复编码/重名、关联数据不存在、注入字符、空请求体、无 token、不存在的 id、PUT/PATCH 差异、负数校验等 | 35 条：通过 21，失败 14 |
| `docs/模拟缺陷单.md` → BUG-004 ~ BUG-008 | BUG-004 商品新增缺部分必填字段/类型错返回 500（高）；BUG-005 商品 PATCH 部分更新返回 500（高）；BUG-006 修改未校验唯一性导致重复编码/重名（中）；BUG-007 供应商新增缺 `supplier_name` 返回 500（中）；BUG-008 商品重量/尺寸/成本/价格可传负数（中） | 5 条（高 2 · 中 3） |

> 核心发现（面试可讲）：`goods/views.py` 的 `create()/partial_update()` 在 `serializer.is_valid()` 之前直接用 `data['goods_w']`、`data['goods_supplier']` 等字段做计算和关联校验 —— 走 serializer 的字段（`goods_desc`、`goods_weight` 等）缺失时正常返回 `status_code=400` JSON，而提前裸取的字段缺失时抛 `KeyError`/`ValueError` 变成 HTTP 500 错误页。同一接口出现“两条校验路径”，这就是 BUG-004/005/007 的共同根因；修改路径则漏掉了创建时的唯一性校验（BUG-006）。

### 使用方式

1. 先看 `docs/WMS仓储管理系统.png` 了解测试范围；
2. 打开 `testcases/WMS测试用例.xlsx` 的「用例说明」Sheet，了解环境、请求头规则、演示数据字典、ASN / DN 状态字典与复现顺序；
3. 用 Postman 按「用例编号」逐条执行：先 `POST /login/` 拿 `data.openid` 作为请求头 `token`，需要操作人的接口再加 `operator: 1`；
4. 失败用例对照 `docs/模拟缺陷单.md` 复现与回归。

### 接口约定速查

| 项目 | 说明 |
| --- | --- |
| 登录 | `POST /login/` body `{"name","password"}` → `data.openid` 作为 token |
| 请求头 | `token` = 登录返回的 openid（64 位）；`operator` = staff.id（cxy 为 1） |
| 成功响应 | HTTP 200 + JSON；列表为 `{count, next, previous, results}` |
| 业务校验失败 | HTTP 200 + `{"detail":"...","status_code":500}`（`utils/my_exceptions.py` 统一包装） |
| 未捕获异常 | HTTP 500 + Django 错误页（BUG-001 ~ 003 均属此类） |

## 更新记录

- **2026-12-29**：新增 Sheet3「商品与供应商异常用例」35 条（商品 22 + 供应商 13），新增缺陷 BUG-004 ~ BUG-008（缺陷单累计 8 条）；用例说明升级到 V3（累计 73 条：通过 56，失败 17）。
- **2026-12-27**：演示账号统一为 `cxy / 123`；后端固定使用 8008 端口（`start_greaterwms.bat` 启动 daphne）。
- **2026-12-26**：模块一完成 —— 测试点导图按 GreaterWMS 真实接口重写（删除批次、多角色权限、并发幂等等不适用节点）；测试用例扩充到 38 条并新增接口路径、请求方式、请求参数、预期响应码、数据库预期结果等列；新增 3 条模拟缺陷单。
- 早期：初始化仓库，上传思维导图 V1、`sql/schema.sql` 与 3 条测试用例。