# 踩坑速查（做接口测试时亲眼看过的坑）

> 按「现象 → 为什么 → 怎么办」记，面试前翻一遍就能想起来。

## 1. HTTP 200 不等于没问题，HTTP 500 错误页基本是缺陷

- **业务拦截**：返回 HTTP 200 + JSON，如 `{"detail":"You Just Can Add 1 Warehouse","status_code":500}`。这里的 `status_code` 是项目自定义的业务码，**不是 HTTP 状态码**，属于正常。
- **代码崩溃**：Postman 顶部显示 `500 Internal Server Error`，返回一大页 Django HTML 报错（KeyError / TypeError），这是代码没接住异常 → 提缺陷（BUG-001 ~ 005、007、009、010）。
- **HTTP 200 也可能是缺陷**：重复编码/重名能存进去（BUG-006）、负数能存库（BUG-008）、不带 token 能读全部仓库（BUG-011）。判断要看返回数据 + 业务规则，不能只看状态码。
- **404 有两种**：数字 id 不存在 → HTTP 200 + JSON `{"detail":"未找到。","status_code":404}`；id 传字母（`/warehouse/abc/`）→ 路由正则 `(?P<pk>\d+)/$` 匹配不上，返回真正的 HTTP 404 HTML 页。

## 2. 序列化器 Serializer 才是字段校验的入口

- 只有代码执行到 `serializer.is_valid(raise_exception=True)` 才会校验必填、类型、长度，不通过返回 `{"字段":["提示"],"status_code":400}`。
- 很多视图在这行之前就直接 `data['warehouse_name']`、`len(data['goods_w'])` 裸取字段，缺字段直接 `KeyError` → HTTP 500 错误页（BUG-004 / 005 / 007 / 009 / 010 同一个根因）。
- 读 `views.py` 要盯住顺序：业务代码写在 `is_valid()` 前面，就绕开了序列化器保护。

## 3. 写操作试完必须把数据恢复原值

- 动手前先 GET 抄原值（如 `/warehouse/1/` 的 6 个字段、`/supplier/` 的 count = 41）。
- POST 新增的 → 用 DELETE 删掉刚建的那条（如 id 44、45，软删除后列表查不到）。
- PATCH / PUT 改过的 → 把原值再写回去（WH-05 把 city 改成 xiamen，WH-07 改回 hangzhou）。
- DELETE 删掉的 → 恢复不了，所以演示仓库（id = 1）绝对不删，只删自己新建的数据。
- 兜底：改之前复制一份 `C:\Users\cxy\dev\GreaterWMS\db.sqlite3`。
- 集合最后用断言兜底：SUP-A14 断言 count = 41；WH-09、WH-A12 断言仓库 1 还是 Center Warehouse / hangzhou。

## 4. Excel 的 Sheet

- 一个 `.xlsx` 文件 = 工作簿；底部一张张标签 = Sheet（工作表）。`WMS测试用例.xlsx` 有 5 个 Sheet：接口测试用例 / 登录与权限用例 / 商品与供应商异常用例 / 用例说明 / 第二周Postman实测记录。
- Excel 开着文件时会产生 `~$` 锁文件，外部程序写不进去；改表前先保存并关掉 Excel，再复制一份备份。

## 5. Postman Runner 注意点

- 先跑「00-登录（先跑这个）」，它在 Tests 里把 `data.openid` 写进 `{{token}}`；Runner 默认按集合顺序执行，00 必须排第一。
- Runner 里取消勾选「Stop run if an error occurs」；Iterations = 1。
- 缺陷复现用例断言的是「实际错误表现」，名字带 `[缺陷 BUG-xxx]`；Runner 全绿 ≠ 没有缺陷，全绿只说明缺陷稳定复现；缺陷修好后这些断言会变红，正好当回归信号。
- 仓库重名提示是大写 `Data Exists`，供应商是小写 `Data exists`，断言别写错。
- POST 请求 URL 末尾斜杠别漏（`/warehouse/`），否则 Django 的 APPEND_SLASH 重定向会把 POST 变成 GET。

## 6. Git 提交

- 在本地仓库文件夹里拖文件只是改了本地；要 `git status --short` 看一眼 → `git add` → `git commit -m "..."` → `git push origin main`。
- `git ls-remote origin main` 返回的 hash 和本地 `git log --oneline -1` 一致，才算真的推上去了。