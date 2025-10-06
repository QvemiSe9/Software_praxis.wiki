# Buyercheck_ordermessage 测试用例设计及清单
版本: 1.0 
日期: 2025年10月6日 
测试目标: 全面验证 Buyercheck_ordermessage Servlet 的各项功能，包括请求验证、订单查询、订单取消以及直接访问处理，确保其行为与定义的测试场景一致。

## 1. 功能模块一：GET 请求处理
测试目的: 验证当用户通过 GET 方法直接访问 Servlet 时，系统能否正确地重定向并给出提示。

用例 TC-GET-001: 直接访问 Servlet
操作: 用户通过在浏览器地址栏输入URL等方式，以 GET 方法请求此 Servlet。
预期结果: 系统应将请求转发至 check_order.jsp 页面，并在 request 对象中设置一个 errorMessage 属性，其内容为“请先输入订单号并点击查询按钮。”。

## 2. 功能模块二：请求参数验证
测试目的: 验证 doPost 方法能否正确处理无效或缺失的输入参数。此模块对应 post_validation_scenarios.csv 文件中的数据。

用例 TC-VALID-001: 订单ID为 null


操作: 提交一个 action 为 "query" 的 POST 请求，但不包含 order_id 参数。
预期结果: 验证失败，请求被转发至 check_order.jsp 页面，并在 request 中设置 errorMessage 属性，内容为“订单编号不能为空！”。

用例 TC-VALID-002: 订单ID为空白字符串
操作: 提交一个 action 为 "query"、order_id 为 " " (一个或多个空格) 的 POST 请求。
预期结果: 验证失败，请求被转发至 check_order.jsp 页面，并设置 errorMessage 属性，内容为“订单编号不能为空！”。

用例 TC-VALID-003: 无效的 action 参数
操作: 提交一个 order_id 为 "DD00001"、action 为 "other" (非 "query" 或 "cancel") 的 POST 请求。
预期结果: 验证失败，请求被转发至 check_order.jsp 页面，并设置 errorMessage 属性，内容为“无效的操作请求！”。

## 3. 功能模块三：订单查询 (handleQuery)
测试目的: 验证订单查询功能在各种不同业务场景下的处理逻辑是否正确。此模块对应 query_scenarios.csv 文件中的数据。

用例 TC-QUERY-001: 订单有效，商品可用
前置条件: 订单 "DD00001" 在 Reservation 表中存在，其关联的 work_id 为 101，且 Works 表中 work_id 为 101 的商品 work_status 为 "available"。
操作: 提交 action 为 "query"、order_id 为 "DD00001" 的请求。
预期结果: 查询成功。request 中应设置 resultMessage 属性，内容包含“商品状态正常”；同时设置 showCancelButton 属性为 true，并设置 orderIdToCancel 为 "DD00001"。

用例 TC-QUERY-002: 订单存在，但商品已售
前置条件: 订单 "DD00002" 存在，其关联商品的 work_status 为 "sold"。
操作: 提交 action 为 "query"、order_id 为 "DD00002" 的请求。
预期结果: 查询成功。request 中应设置 resultMessage 属性，内容为“此商品已成功售罄。”，并且不显示取消按钮。

用例 TC-QUERY-003: 商品冻结，且正在交易
前置条件: 订单 "DD00003" 存在，关联商品的 work_status 为 "frozen"，且该订单号存在于 Trade 表中。
操作: 提交 action 为 "query"、order_id 为 "DD00003" 的请求。
预期结果: 查询成功。request 中应设置 resultMessage 属性，内容为“订单正在等待交易，请耐心等候。”。

用例 TC-QUERY-004: 商品冻结，但未在交易
前置条件: 订单 "DD00004" 存在，关联商品的 work_status 为 "frozen"，但该订单号不存在于 Trade 表中。
操作: 提交 action 为 "query"、order_id 为 "DD00004" 的请求。
预期结果: 查询成功。request 中应设置 resultMessage 属性，内容应包含“商品已被冻结...您的订单已失效。”。

用例 TC-QUERY-005: 订单号不存在
前置条件: 订单 "DD00005" 在 Reservation 表中不存在。
操作: 提交 action 为 "query"、order_id 为 "DD00005" 的请求。
预期结果: 查询失败。request 中应设置 errorMessage 属性，内容包含“未找到订单”。

用例 TC-QUERY-006: 订单存在，但关联商品不存在
前置条件: 订单 "DD00006" 存在并关联 work_id 106，但 Works 表中不存在 work_id 为 106 的记录。
操作: 提交 action 为 "query"、order_id 为 "DD00006" 的请求。
预期结果: 查询失败。request 中应设置 errorMessage 属性，内容包含“关联的商品信息不存在”。

## 4. 功能模块四：订单取消 (handleCancel)
测试目的: 验证订单取消功能在各种场景下的处理逻辑是否正确。此模块对应 cancel_scenarios.csv 文件中的数据。

用例 TC-CANCEL-001: 成功取消订单
前置条件: 订单 "DD00001" 在 Reservation 表中存在。
操作: 提交 action 为 "cancel"、order_id 为 "DD00001" 的请求。
预期结果: 数据库 DELETE 操作成功影响1行。request 中应设置 successMessage 属性，内容为“订单 DD00001 已成功取消！”。

用例 TC-CANCEL-002: 取消失败（订单不存在）
前置条件: 订单 "DD00002" 在 Reservation 表中不存在。
操作: 提交 action 为 "cancel"、order_id 为 "DD00002" 的请求。
预期结果: 数据库 DELETE 操作影响0行。request 中应设置 errorMessage 属性，内容为“取消失败，可能订单已被处理或不存在。”。

用例 TC-CANCEL-003: 数据库操作时抛出异常
前置条件: 模拟在执行 DELETE 语句时数据库连接中断，抛出 SQLException。
操作: 提交 action 为 "cancel"、order_id 为 "DD00003" 的请求。
预期结果: 程序捕获异常。request 中应设置 errorMessage 属性，内容为“

