# Buyer_message_servlet 测试用例设计及清单
版本: 1.0 
日期: 2025年10月6日 
测试目标: 全面验证 Buyer_message_servlet 的功能、稳定性和异常处理能力，确保其行为与定义的测试场景一致。

## 1. 功能模块一：用户输入验证
测试目的: 验证 Servlet 是否能正确处理各种合法及非法的用户输入，并给出正确的反馈。此模块对应 invalid_buyer_data.csv 文件中的数据。

用例 TC-VALID-001: 成功场景
操作: 提交一个包含所有合法参数的表单，例如姓名“张三”，手机号“13800138000”，地址“测试地址”以及时间“2025-10-26 10:00”。
预期结果: 输入验证应通过，程序流程将继续进入后续的数据库操作阶段。

用例 TC-VALID-002: 姓名无效 - 过长
操作: 提交表单，但buyer_name字段的长度超过5个字符，例如“这是一个非常长的名字”。
预期结果: 验证失败，请求将被转发回 buyer_message.jsp 页面，并在 request 中设置 errorMessage 为“输入不符合要求，请重新输入”。

用例 TC-VALID-003: 姓名无效 - 含特殊字符
操作: 提交表单，但buyer_name字段包含字母、数字和中文以外的特殊字符，例如“张三@”。
预期结果: 验证失败，请求将被转发回 buyer_message.jsp 页面，并设置相应的错误提示。

用例 TC-VALID-004: 手机号无效 - 过短
操作: 提交表单，但buyer_phonenumber字段的长度少于11位，例如“12345”。
预期结果: 验证失败，请求将被转发回 buyer_message.jsp 页面，并设置相应的错误提示。

用例 TC-VALID-005: 手机号无效 - 含非数字
操作: 提交表单，但buyer_phonenumber字段包含字母或符号等非数字字符，例如“1391234567a”。
预期结果: 验证失败，请求将被转发回 buyer_message.jsp 页面，并设置相应的错误提示。

用例 TC-VALID-006: 地址无效 - 为空
操作: 提交表单，但trading_address字段的值为空字符串 ""。
预期结果: 验证失败，请求将被转发回 buyer_message.jsp 页面，并设置相应的错误提示。

用例 TC-VALID-007: 时间无效 - 为空
操作: 提交表单，但trading_time字段的值为空字符串 ""。
预期结果: 验证失败，请求将被转发回 buyer_message.jsp 页面，并设置相应的错误提示。

用例 TC-VALID-008: 任意字段为 null
操作: 发起一个缺少任意必需参数的请求，例如请求中不包含 buyer_name 参数。
预期结果: 验证失败，请求将被转发回 buyer_message.jsp 页面，并设置相应的错误提示。

## 2. 功能模块二：成功预订流程
测试目的: 验证在输入合法的情况下，Servlet 能否正确完成所有数据库操作，并转向成功页面。此模块对应 success_buyer_data.csv 文件中的数据。

用例 TC-SUCCESS-001: 标准流程 - 预订成功
前置条件: 数据库可正常连接，Works 表中存在商品（最新 work_id 为101），且 Reservation 表中当前最大的订单号为 DD00004。
操作: 提交一组完整的合法参数，例如姓名为“王五”。
预期结果: 程序应成功执行整个业务流程：首先获取到最新的 work_id (101)，接着生成新的订单号 DD00005，然后将完整的预订信息存入数据库，最后查询出该商品的详细信息（“测试商品”，“99.99”），并将所有结果（order_id, work_name, work_price）设置到 request 中，转发至 booking_success.jsp 页面。

用例 TC-SUCCESS-002: 边界场景 - 首单预订
前置条件: 数据库可正常连接，Works 表中存在商品（最新 work_id 为5），但 Reservation 表为空。
操作: 提交一组完整的合法参数，例如姓名为“张三”。
预期结果: generateNewOrderId 方法应能正确处理表中无记录的情况，生成初始订单号 DD00001。其余流程与 TC-SUCCESS-001 相同。

用例 TC-SUCCESS-003: 边界场景 - 关联商品被删除
前置条件: 数据库可正常连接。
操作: 提交合法参数后，在程序执行 getLatestWorkId 和 getWorkDetailsAndForward 两次数据库查询的间隙，模拟该 work_id 对应的商品记录从 Works 表中被删除。
预期结果: getWorkDetailsAndForward 方法在查询商品详情时将找不到记录。此时，程序应优雅地处理此情况，将 work_name 设置为“商品信息未知”，work_price 设置为“N/A”，并依然转发到 booking_success.jsp 成功页面。

## 3. 功能模块三：异常处理
测试目的: 验证在发生各种预期内外的错误时，Servlet 是否能妥善处理并给出合理的反馈。此模块对应 exception_scenarios.csv 文件中的数据。

用例 TC-EXCP-001: 系统中无商品
前置条件: 数据库可连接，但 Works 表为空，导致 getLatestWorkId() 方法返回 -1。
操作: 提交合法的用户输入。
预期结果: 程序应在 doPost 方法内部抛出一个内容为“系统中当前没有任何可预订的商品。”的 ServletException。随后，该异常被外层的 catch (Exception e) 块捕获，并重新抛出一个内容为“数据库操作失败”的 ServletException。

用例 TC-EXCP-002: 保存预订信息失败
前置条件: 数据库可连接。
操作: 提交合法参数，并模拟在执行 saveToReservation 方法中的 executeUpdate() 时，数据库抛出 SQLException。
预期结果: Servlet 的主 try-catch 块应捕获此 SQLException，并最终向上层抛出一个内容为“数据库操作失败”的 ServletException。

用例 TC-EXCP-003: 数据库连接失败
前置条件: 模拟数据库服务不可用或JDBC连接参数错误。
操作: 提交合法参数。
预期结果: getConnection() 方法将抛出 SQLException 或 ClassNotFoundException。该异常被捕获后，程序最终应抛出一个内容为“数据库操作失败”的 ServletException。

用例 TC-EXCP-004: 获取商品详情失败
前置条件: 数据库可连接。
操作: 提交合法参数，并模拟在执行 getWorkDetailsAndForward 方法中的 executeQuery() 时，数据库抛出 SQLException。
预期结果: Servlet 的主 try-catch 块应捕获此异常，并最终抛出一个内容为“数据库操作失败”的 ServletException。

