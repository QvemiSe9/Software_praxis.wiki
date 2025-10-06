# password_change_servlet 测试用例设计及清单
版本: 1.0 
日期: 2025年10月6日 
测试目标: 全面验证 password_change_servlet 的功能，包括会话管理、输入验证、身份认证、数据库交互及异常处理，确保其行为与定义的测试场景完全一致。

## 1. 功能模块一：会话与登录状态验证
测试目的: 验证 Servlet 能否正确处理用户未登录或会话无效的情况。

用例 TC-SESSION-001: Session 不存在
场景描述: 用户在未创建任何会话（未登录）的情况下尝试访问密码修改功能。
操作: 提交一个POST请求，此时 request.getSession(false) 返回 null。
预期结果: 验证失败。程序应立即终止后续操作，在 request 中设置 errorMessage 属性，内容为“您尚未登录，请先登录后再操作！”，然后将请求转发至 merchantpassword_change.jsp 页面。

用例 TC-SESSION-002: Session 中无用户信息
场景描述: 用户拥有一个有效的会话，但会话中缺少关键的商家身份信息（merchant_name 为 null）。
操作: 提交一个POST请求，request.getSession(false) 返回一个有效的 session 对象，但 session.getAttribute("merchant_name") 返回 null。
预期结果: 验证失败。程序逻辑与 TC-SESSION-001 完全相同，返回“您尚未登录...”的错误提示并转发请求。

## 2. 功能模块二：输入字段验证
测试目的: 验证 Servlet 能否正确处理表单字段为空或为 null 的情况。

用例 TC-VALID-001: 新密码为空
操作: 已登录用户提交表单，但 new_password 字段为空字符串 ""。
预期结果: 验证失败。request 中应设置 errorMessage 属性，内容为“所有字段都不能为空！”，然后转发请求。Session 中的密码不应被更新。

用例 TC-VALID-002: 旧密码为空
操作: 已登录用户提交表单，但 old_password 字段为空字符串 ""。
预期结果: 验证失败，返回“所有字段都不能为空！”的错误提示并转发。

用例 TC-VALID-003: 用户名为空
操作: 已登录用户提交表单，但 username 字段为空字符串 ""。
预期结果: 验证失败，返回“所有字段都不能为空！”的错误提示并转发。

## 3. 功能模块三：身份认证与凭据验证
测试目的: 验证 Servlet 能否正确匹配用户输入的凭据与会话中存储的凭据。

用例 TC-AUTH-001: 旧密码错误
前置条件: 用户已登录，会话中用户名为 "test_merchant"，密码为 "old_pass"。
操作: 用户提交的表单中，用户名为 "test_merchant"，但旧密码为 "wrong_pass"。
预期结果: 验证失败。request 中应设置 errorMessage 属性，内容为“用户名或原密码不正确！”，然后转发请求。不应有任何数据库操作，Session 也不会被更新。

用例 TC-AUTH-002: 用户名错误
前置条件: 用户已登录，会话中用户名为 "test_merchant"，密码为 "old_pass"。
操作: 用户提交的表单中，旧密码为 "old_pass"，但用户名为 "wrong_user"。
预期结果: 验证失败，返回“用户名或原密码不正确！”的错误提示并转发。

## 4. 功能模块四：密码更新流程
测试目的: 验证密码更新的核心业务逻辑，包括数据库交互的成功、失败及异常情况。

用例 TC-UPDATE-001: 成功修改密码
前置条件: 用户已登录，且输入的用户名和旧密码与会话中的信息完全匹配。
操作: 用户提交所有正确的凭据以及新密码 "new_pass"。数据库 UPDATE 操作成功，返回影响行数为 1。
预期结果: 密码修改成功。程序首先更新数据库，然后更新 session 中的 merchant_password 为 "new_pass"。request 中应设置 successMessage 属性，内容为“密码修改成功！”，最后转发请求。

用例 TC-UPDATE-002: 数据库更新时抛出异常
前置条件: 用户凭据验证通过。
操作: 在执行数据库 UPDATE 语句时，模拟数据库连接中断，抛出 SQLException。
预期结果: 程序应捕获该异常。request 中设置 errorMessage 属性，内容为“数据库操作失败，密码未修改！”。重要的是，session 中的密码不应该被更新。

用例 TC-UPDATE-003: 边界场景 - 数据库未找到用户
前置条件: 用户凭据验证通过。
操作: 在执行数据库 UPDATE 时，由于某种原因（例如

