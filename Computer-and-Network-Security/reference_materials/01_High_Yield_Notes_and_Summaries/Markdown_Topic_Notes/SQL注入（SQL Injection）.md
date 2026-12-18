**SQL注入（SQL Injection）**

* **原理**：当Web应用或其他程序将用户提供的输入（如来自表单、URL参数等）**直接拼接到** SQL 查询语句中，并且没有对输入中的特殊 SQL 字符（如 `'`, `"`, `;`, `--`）进行充分的过滤或转义时，攻击者可以通过构造恶意的输入字符串来改变原始 SQL 查询的语义。这可能导致绕过认证、泄露、篡改、删除数据库中的数据，甚至执行数据库管理命令。

* **经典示例**：

  *   **场景**：登录验证查询 `SELECT * FROM users WHERE username = '提供的用户名' AND password = '提供的密码'`
  *   **攻击输入**：在用户名输入框输入 `admin' OR '1'='1`，密码随意。
  *   **形成的查询**：`SELECT * FROM users WHERE username = 'admin' OR '1'='1' AND password = '随意密码'`
  *   **结果**：`'1'='1'` 永远为真，`OR` 条件使得整个 `WHERE` 子句为真（只要存在用户名为 'admin' 或 1=1 即可，后者恒成立），可能无需正确密码即可登录（取决于数据库如何处理布尔逻辑优先级和后续AND）。更经典的可能是用户名输入 `' OR 1=1 -- ` (注意最后的空格，`--` 是SQL注释符，注释掉后面的密码检查)。
  *   **形成的查询 (使用注释符)**: `SELECT * FROM users WHERE username = '' OR 1=1 -- ' AND password = '...'`
  *   **结果**: `WHERE` 条件因 `OR 1=1` 恒为真，查询返回所有用户（或第一个用户），可能绕过登录。

* **考试重点**：

  *   **漏洞代码识别**：寻找直接使用字符串拼接（concatenation）来构建 SQL 查询的地方，尤其是拼接用户输入的地方。
      *   例如 (PHP): `$query = "SELECT * FROM products WHERE category = '" . $_GET['category'] . "'";` (极其危险)
  *   **防御措施**：
      *   **预编译语句 (Prepared Statements / Parameterized Queries)**：这是**最推荐**的防御方法。将 SQL 查询结构和用户输入数据分开处理。数据库预先编译 SQL 语句框架（带占位符 `?` 或 `:name`），然后将用户输入作为参数绑定到占位符上。数据库引擎确保用户输入只被当作数据处理，不会被解释为 SQL 代码。
      *   **输入验证与过滤 (Input Validation/Sanitization)**：对用户输入进行严格检查。例如，如果期望输入是数字，就验证它是否是数字。如果期望是特定格式的字符串，就进行验证。对可能包含特殊字符的输入进行转义（如将 `'` 替换为 `''`），但这容易出错且不完备，不如预编译语句安全。
      *   **最小权限原则 (Least Privilege)**：数据库连接账户只授予执行其任务所必需的最小权限，避免攻击者获得过高权限。

* **出题例子 (Dr. Hadi - 漏洞分析/防御)**：

  * "The following code snippet is intended to fetch user details based on a user ID provided in the URL: `String userId = request.getParameter("id"); String query = "SELECT name, email FROM users WHERE id = " + userId; Statement stmt = connection.createStatement(); ResultSet rs = stmt.executeQuery(query);` a) Identify the security vulnerability present in this code. b) Provide an example value for the `id` parameter in the URL that an attacker could use to retrieve information for *all* users in the table. c) Explain how using Prepared Statements would prevent this attack."

  * **解答思路**：
    a) SQL注入漏洞，因为 `userId` 直接拼接到查询字符串。
    b) 恶意 `id` 值：`1 OR 1=1`。形成的查询 `SELECT name, email FROM users WHERE id = 1 OR 1=1`，这将返回所有用户的 `name` 和 `email`。或者 `1; DROP TABLE users; --` (如果数据库支持且权限足够，这是毁灭性的)。
    c) 使用 Prepared Statement：

      ```java
    String userId = request.getParameter("id");
    String query = "SELECT name, email FROM users WHERE id = ?"; // Use placeholder
    PreparedStatement pstmt = connection.prepareStatement(query);
    pstmt.setString(1, userId); // Bind userId as a parameter
    ResultSet rs = pstmt.executeQuery();
      ```

      这样，即使用户输入 `1 OR 1=1`，数据库也会将其视为一个字符串值去查找 ID 为 "1 OR 1=1" 的用户（很可能找不到），而不会改变查询逻辑。