#### **3. 攻击与防御技术**

* **缓冲区溢出（Buffer Overflow）**

  * **原理**：当程序向一个固定大小的缓冲区（通常是栈上的局部变量数组）写入数据时，没有检查输入数据的长度是否超过了缓冲区的容量。如果输入过长，多余的数据就会覆盖掉缓冲区**之后**内存区域的内容。在典型的栈结构中，缓冲区之后通常存放着**栈帧指针（EBP/Frame Pointer）**和**返回地址（Return Address）**。攻击者精心构造的输入可以覆盖返回地址，使其指向一段恶意代码（Shellcode）或者一个已存在的、具有攻击者所需功能的函数（如 `system()` 或题目中的 `hacked()`）。当存在漏洞的函数执行完毕，准备返回调用者时，CPU会跳转到被覆盖后的返回地址，从而执行了攻击者的代码或逻辑，导致**控制流劫持（Control Flow Hijacking）**。

  * **漏洞函数**：C语言标准库中很多字符串操作函数默认不进行边界检查，是常见的漏洞来源：

    *   `gets()`: **极其危险**，完全不检查输入长度，已从标准中废弃。
    *   `strcpy()`, `strcat()`: 不检查目标缓冲区大小。
    *   `sprintf()`: 类似 `printf` 但输出到字符串，不检查目标缓冲区大小。
    *   `scanf()` 与 `%s` 等格式符：如果不指定宽度限制（如 `%10s`），则不检查输入长度。

  * **考试题型**：

    * **代码分析 (Dr. Hadi)**：

      * **题目**：

        ```c
        #include <stdio.h>
        #include <string.h>
        
        void hacked() {
            printf("Function hacked has been called!\n");
            // In a real attack, this could be shellcode execution
        }
        
        void vulnerable_function(char *user_input) {
            char buffer[12];
            // Vulnerable line:
            strcpy(buffer, user_input);
            printf("Input received: %s\n", buffer);
        }
        
        int main(int argc, char *argv[]) {
            if (argc < 2) {
                printf("Usage: %s <input>\n", argv[0]);
                return 1;
            }
            vulnerable_function(argv[1]);
            printf("Exiting normally.\n");
            return 0;
        }
        ```

        "a) Identify the specific security vulnerability in the `vulnerable_function`. Which line of code causes it? b) Explain why this line is vulnerable. c) Assume a standard 32-bit architecture where the stack grows towards lower memory addresses, and the return address is stored immediately after the saved EBP, which is stored immediately after the `buffer`. Draw a simplified stack layout for `vulnerable_function` just before `strcpy` executes, labeling `buffer`, saved EBP, and the return address. d) How would an attacker craft the `user_input` string (argument to the program) to cause the `hacked` function (assume its address is `0x080484ab`) to be executed instead of returning normally to `main`? Specify the components of the input string and their approximate lengths."

      * **解答思路**：
        a) 漏洞是缓冲区溢出，发生在 `strcpy(buffer, user_input);` 这一行。
        b) `strcpy` 不检查 `user_input` 的长度，如果其长度超过 `buffer` 的大小 (12 bytes)，就会写入 `buffer` 后面的内存。
        c) **堆栈图绘制 (高地址在上，低地址在下)**：

           ```
        +---------------------+ <-- Higher Memory Addresses
        | ...                 |
        | Function arguments  | (e.g., char *user_input pointer)
        +---------------------+
        | Return Address      | (4 bytes, address in main to return to)
        +---------------------+
        | Saved EBP           | (4 bytes, previous function's frame pointer)
        +---------------------+ <-- EBP points here (usually)
        | buffer[11]          | \
        | buffer[10]          |  |
        | ...                 |  > 12 bytes for buffer
        | buffer[1]           |  |
        | buffer[0]           | /
        +---------------------+ <-- Stack Pointer (ESP) points here before strcpy
                              <-- Lower Memory Addresses (Stack Grows Down)
           ```

           (标注：溢出方向是从低地址 `buffer[0]` 向高地址覆盖，先覆盖完 buffer，然后是 Saved EBP，最后是 Return Address)。
        d) **攻击构造**：

           *   需要确定 `buffer` 到 `Return Address` 的确切距离。假设 `buffer` 占用12字节，Saved EBP 占用4字节。那么从 `buffer` 开始，需要填充 `12 + 4 = 16` 字节才能到达 Return Address。
           *   攻击输入 `user_input` 结构：`[Padding (e.g., 'A' * 16)] + [Address of hacked() (0x080484ab)]`
           *   具体字符串（小端序 Little-Endian，地址字节反转）：`"AAAAAAAAAAAAAAAA\xab\x84\x04\x08"`
           *   （注意：实际距离可能因编译器、架构、编译选项有所不同，可能需要 slight 调整，例如可能需要覆盖 EBP，或者栈上有其他对齐填充。但基本原理是 填充 + 目标地址）。

        ### **详细讲解危险函数与缓冲区溢出（Buffer Overflow）**

        ---

        ## **一、高危函数列表及风险分析**
        以下函数因**缺乏边界检查**或**设计缺陷**，容易引发缓冲区溢出（Buffer Overflow）：

        | 函数类别       | 高危函数                  | 风险原因                                                     |
        | -------------- | ------------------------- | ------------------------------------------------------------ |
        | **字符串复制** | `strcpy()`, `strecpy()`   | 无长度限制，直接复制源字符串到目标缓冲区，可能覆盖相邻内存。 |
        | **字符串拼接** | `strcat()`, `streadd()`   | 直接在目标缓冲区末尾追加内容，不检查剩余空间。               |
        | **输入函数**   | `gets()`                  | 从标准输入读取一行，无长度限制，已被弃用（C11标准移除）。    |
        | **格式化输入** | `scanf()`, `fscanf()`     | 使用 `%s` 或 `%[^n]` 时未指定缓冲区大小，可能溢出。          |
        |                | `sscanf()`, `vscanf()`    | 同上。                                                       |
        | **格式化输出** | `sprintf()`, `vsprintf()` | 生成的字符串可能超出目标缓冲区大小。                         |
        | **转换函数**   | `strtrns()`               | 某些实现中可能不检查目标缓冲区大小。                         |

        ---

        ## **二、缓冲区溢出原理**
        ### **1. 什么是缓冲区溢出？**
        当向固定大小的缓冲区（如数组）写入数据时，如果数据长度**超过缓冲区容量**，多余数据会覆盖相邻内存区域，导致：
        • **程序崩溃**（覆盖返回地址或关键数据）。
        • **代码执行劫持**（覆盖返回地址为恶意代码地址）。
        • **敏感信息泄露**（覆盖栈中的变量或指针）。

        ### **2. 栈帧中的溢出示例**
        假设有以下代码：
        ```c
        void vulnerable() {
            char buffer[4];  // 缓冲区仅4字节
            gets(buffer);    // 输入超过4字节会溢出！
        }
        ```
        栈帧结构：
        ```
        | buffer[0-3] | ← 正常写入位置
        | 旧 %ebp      | ← 若溢出，会覆盖这里
        | 返回地址      | ← 进一步溢出可劫持程序流
        ```
        输入 `"AAAAA"`（5字节）时，多余的 `'A'` 会覆盖 `旧 %ebp` 的最低字节。

        ---

        ## **三、高危函数的具体案例**
        ### **1. `strcpy()` 溢出**
        ```c
        char dest[8];
        strcpy(dest, "123456789");  // 溢出1字节（含终止符n）
        ```
        • **后果**：`dest` 后的内存被覆盖（如其他变量或返回地址）。

        ### **2. `strcat()` 溢出**
        ```c
        char dest[8] = "123";
        strcat(dest, "45678");  // 总长度=6+5=11（溢出3字节）
        ```
        • **关键点**：`strcat` 会从目标字符串的**末尾**（`n`的位置）开始追加。

        ### **3. `gets()` 溢出**
        ```c
        char buf[10];
        gets(buf);  // 输入超过10字节必然溢出
        ```
        • **替代方案**：使用 `fgets(buf, sizeof(buf), stdin)`。

        ### **4. `scanf()` 溢出**
        ```c
        char name[16];
        scanf("%s", name);  // 输入超16字节即溢出
        ```
        • **安全写法**：指定长度限制：
          ```c
          scanf("%15s", name);  // 最多读取15字符（留1字节给n）
          ```

        ### **5. `sprintf()` 溢出**
        ```c
        char path[16];
        sprintf(path, "/home/%s", "very_long_username");  // 可能溢出
        ```
        • **安全替代**：`snprintf(path, sizeof(path), "...", ...)`。

        ---

        ## **四、如何防御缓冲区溢出？**
        ### **1. 使用安全函数**
        | 高危函数      | 安全替代                         |
        | ------------- | -------------------------------- |
        | `strcpy()`    | `strncpy()` 或 `strlcpy()`       |
        | `strcat()`    | `strncat()` 或 `strlcat()`       |
        | `gets()`      | `fgets()`                        |
        | `scanf("%s")` | `scanf("%ns")`（n=缓冲区大小-1） |
        | `sprintf()`   | `snprintf()`                     |

        ### **2. 编译器保护**
        • **栈保护机制**（如GCC的 `-fstack-protector`）：在栈中插入**金丝雀值**（Canary），检测溢出。
        • **地址随机化（ASLR）**：随机化内存布局，增加攻击难度。

        ### **3. 代码审计**
        • 静态分析工具（如Clang静态分析器、Coverity）。
        • 动态测试（如Valgrind、模糊测试）。

        ---

        ## **五、总结**
        • **高危函数**的共同问题是**缺乏边界检查**，导致缓冲区溢出。
        • **溢出后果**：从程序崩溃到远程代码执行（如经典攻击：栈溢出+Shellcode）。
        • **防御措施**：使用安全函数、启用编译器保护、严格代码审计。

        **示例攻击场景**：  
        通过溢出覆盖返回地址，跳转到恶意代码（如Shellcode），获取系统权限。  
        **防御代码示例**：  
        ```c
        char buf[64];
        fgets(buf, sizeof(buf), stdin);  // 安全输入
        snprintf(buf, sizeof(buf), "%s", user_input);  // 安全格式化
        ```



### **安全替代函数示例（附代码）**

根据幻灯片中提到的栈帧管理原则（如局部变量和参数通过栈帧分配），以下是高危函数的安全替代方案及具体示例：

---

## **一、字符串操作函数**
### **1. `strcpy()` → `strncpy()` 或 `strlcpy()`**
#### **不安全代码**
```c
char dest[8];
strcpy(dest, "123456789");  // 溢出（源字符串长度 > dest大小）
```

#### **安全替代**
• **`strncpy()`**（需手动添加终止符 `\0`）：
  ```c
  char dest[8];
  strncpy(dest, "123456789", sizeof(dest) - 1);  // 最多复制7字符
  dest[sizeof(dest) - 1] = '\0';                  // 强制终止
  ```
• **`strlcpy()`**（非标准但更安全，BSD/Linux支持）：
  ```c
  strlcpy(dest, "123456789", sizeof(dest));  // 自动截断并添加\0
  ```

---

### **2. `strcat()` → `strncat()` 或 `strlcat()`**
#### **不安全代码**
```c
char dest[8] = "123";
strcat(dest, "45678");  // 溢出（总长度 > 8）
```

#### **安全替代**
• **`strncat()`**（需计算剩余空间）：
  ```c
  char dest[8] = "123";
  strncat(dest, "45678", sizeof(dest) - strlen(dest) - 1);  // 剩余空间-1
  ```
• **`strlcat()`**（自动计算剩余空间）：
  ```c
  strlcat(dest, "45678", sizeof(dest));  // 自动截断
  ```

---

## **二、输入函数**
### **3. `gets()` → `fgets()`**
#### **不安全代码**
```c
char buf[10];
gets(buf);  // 输入超10字节即溢出
```

#### **安全替代**
```c
fgets(buf, sizeof(buf), stdin);  // 最多读取 sizeof(buf)-1 字符
buf[strcspn(buf, "\n")] = '\0';  // 去除fgets自带的换行符（可选）
```

---

### **4. `scanf("%s")` → `scanf("%<n>s")` 或 `fgets()`**
#### **不安全代码**
```c
char name[16];
scanf("%s", name);  // 无长度限制
```

#### **安全替代**
• **指定长度限制**：
  ```c
  scanf("%15s", name);  // 最多读取15字符（留1字节给\0）
  ```
• **更推荐 `fgets()`**：
  ```c
  fgets(name, sizeof(name), stdin);
  ```

---

## **三、格式化输出函数**
### **5. `sprintf()` → `snprintf()`**
#### **不安全代码**
```c
char path[16];
sprintf(path, "/home/%s", "very_long_username");  // 可能溢出
```

#### **安全替代**
```c
snprintf(path, sizeof(path), "/home/%s", "very_long_username");  // 自动截断
```

---

## **四、综合防御策略**
### **结合栈帧管理的安全实践**
根据幻灯片中栈帧的原理（局部变量在栈中分配），安全代码需确保：
1. **缓冲区大小匹配栈帧分配**：
   ```c
   void safe_function() {
       char buffer[64];  // 栈帧中分配64字节
       fgets(buffer, sizeof(buffer), stdin);  // 严格限制输入长度
   }
   ```
2. **启用编译器保护**：
   ```bash
   gcc -fstack-protector-strong -D_FORTIFY_SOURCE=2 -O2 program.c
   ```
   • `-fstack-protector-strong`：插入栈溢出检测代码（金丝雀值）。
   • `-D_FORTIFY_SOURCE=2`：替换高危函数为安全版本（如 `strcpy` → `__strcpy_chk`）。

---

## **五、为什么这些替代更安全？**
| 高危函数      | 安全替代                | 关键改进                                           |
| ------------- | ----------------------- | -------------------------------------------------- |
| `strcpy()`    | `strncpy()`/`strlcpy()` | 显式指定最大复制长度，避免溢出。                   |
| `strcat()`    | `strncat()`/`strlcat()` | 计算目标剩余空间，防止拼接后溢出。                 |
| `gets()`      | `fgets()`               | 强制指定输入长度，截断超长输入。                   |
| `scanf("%s")` | `scanf("%ns")`          | 限制读取字符数，`n=缓冲区大小-1`。                 |
| `sprintf()`   | `snprintf()`            | 限制输出长度，返回实际所需大小（可检测是否截断）。 |

---

## **六、实战示例**
### **安全函数调用栈帧分析**
```c
void safe_example() {
    char username[16];                  // 栈帧中分配16字节
    snprintf(username, sizeof(username), "user_%d", 123);  // 安全格式化
    printf("Username: %s\n", username); // 输出保证不溢出
}
```
**栈帧布局**：
```
| username[0-15] | ← 局部变量（安全写入）
| 旧 %ebp         | ← 未被覆盖
| 返回地址         | ← 安全
```

---

### **总结**
• **安全替代的核心**：**显式指定缓冲区大小**，避免依赖隐式终止符或无限长度。
• **结合栈帧管理**：局部变量大小需与安全函数限制一致（如 `char buf[64]` 配 `fgets(buf, 64, stdin)`）。
• **扩展阅读**：幻灯片中的栈帧示意图（`%ebp` 和 `%esp`）解释了为何溢出会覆盖返回地址——安全函数通过长度限制保护了这些关键区域。



![image-20250415210437905](C:\Users\kleen\AppData\Roaming\Typora\typora-user-images\image-20250415210437905.png)

![image-20250415210451509](C:\Users\kleen\AppData\Roaming\Typora\typora-user-images\image-20250415210451509.png)