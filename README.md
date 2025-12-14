# orion-exp
![CI](https://github.com/galaxy-sec/origin-exp/workflows/CI/badge.svg)
[![codecov](https://codecov.io/gh/galaxy-sec/orion-exp/graph/badge.svg?token=6SVCXBHB6B)](https://codecov.io/gh/galaxy-sec/orion-exp)
![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)

Rust表达式求值库，支持逻辑运算和比较运算，适用于规则引擎、数据过滤和配置验证等场景。

## 特性

- 🔧 **运算符支持**：逻辑运算（AND、OR、NOT）和比较运算（==、!=、>、>=、<、<=、=* 通配符匹配）
- 🎨 **语法风格**：支持 Rust 风格和 SQL 风格的符号表示
- 📦 **类型安全**：使用泛型和 trait 约束确保编译时类型安全
- 🚀 **性能**：避免递归实现，优化求值性能
- 🔌 **可扩展**：通过实现 trait 可以轻松添加新的数据类型支持
- 💾 **数据类型**：支持数值、字符串、布尔值、IP 地址、日期时间等

## 快速开始

将以下内容添加到你的 `Cargo.toml` 文件中：

```toml
[dependencies]
orion_exp = "0.1.1"
```

## 基本用法

### 创建简单表达式

```rust
use orion_exp::*;
use std::collections::HashMap;

// 创建比较表达式
let age_check = Comparison::new(CmpOperator::Ge, "age", 18);  // age >= 18
let name_check = Comparison::new(CmpOperator::We, "name", "*admin*");  // name 通配匹配 "admin"

// 使用逻辑运算符组合
let expr = LogicalBuilder::and(
    Expression::Compare(age_check),
    Expression::Compare(name_check)
).build();

// 准备数据
let mut data = HashMap::new();
data.insert("age", 25);
data.insert("name", "admin_user");

// 求值
assert!(expr.evaluate(&data));
```

### 使用不同的语法风格

```rust
use orion_exp::*;

// Rust 风格（默认）
let rust_expr: Comparison<i32, RustSymbol> = Comparison::new(CmpOperator::Eq, "value", 42);
println!("{}", rust_expr);  // 输出: $value == 42

// SQL 风格
let sql_expr: Comparison<i32, SQLSymbol> = Comparison::new(CmpOperator::Eq, "value", 42);
println!("{}", sql_expr);   // 输出: value = 42
```

### 复杂逻辑表达式

```rust
use orion_exp::*;

// 构建复杂表达式: (age >= 18 AND status = "active") OR role = "*admin*"
let expr = LogicalBuilder::or(
    Expression::Logic(
        LogicalBuilder::and(
            Expression::Compare(Comparison::new(CmpOperator::Ge, "age", 18)),
            Expression::Compare(Comparison::new(CmpOperator::Eq, "status", "active"))
        ).build()
    ),
    Expression::Compare(Comparison::new(CmpOperator::We, "role", "*admin*"))
).build();

// 求值
let mut data = HashMap::new();
data.insert("age", 16);
data.insert("status", "inactive");
data.insert("role", "system_admin");

assert!(expr.evaluate(&data));  // role 匹配 "*admin*"，所以表达式为 true
```

### 支持的数据类型

```rust
use orion_exp::*;
use ipnet::IpNet;
use std::net::Ipv4Addr;
use chrono::{DateTime, Utc};

// 字符串通配匹配
let expr1 = Comparison::new(CmpOperator::We, "email", "*@example.com");

// IP 网络匹配
let network: IpNet = "192.168.1.0/24".parse().unwrap();
let expr2 = Comparison::new(CmpOperator::In, "ip", network);

// 日期时间比较
let now = Utc::now();
let expr3 = Comparison::new(CmpOperator::Gt, "created_at", now);

// 布尔值
let expr4 = Comparison::new(CmpOperator::Eq, "is_active", true);
```

## 运算符参考

### 逻辑运算符

| Rust 符号 | SQL 符号 | 描述 |
|-----------|----------|------|
| `&&` | `AND` | 逻辑与 |
| `||` | `OR` | 逻辑或 |
| `!` | `NOT` | 逻辑非 |

### 比较运算符

| Rust 符号 | SQL 符号 | 描述 |
|-----------|----------|------|
| `==` | `=` | 等于 |
| `!=` | `!=` 或 `<>` | 不等于 |
| `>` | `>` | 大于 |
| `>=` | `>=` | 大于等于 |
| `<` | `<` | 小于 |
| `<=` | `<=` | 小于等于 |
| `=*` | `LIKE` | 通配符匹配 |
| `in` | `IN` | 包含于（适用于 IP 网络） |

## 高级用法

### 自定义 ValueGetter

```rust
use orion_exp::*;

struct MyContext {
    user_id: u32,
    permissions: Vec<String>,
}

impl ValueGetter<String> for MyContext {
    fn get_value(&self, var: &str) -> Option<&String> {
        match var {
            "user_id" => {
                let id = self.user_id.to_string();
                // 注意：这里需要处理生命周期问题
                None
            }
            _ => None,
        }
    }
}

// 或者使用函数式 API 避免生命周期问题
use orion_exp::evaluator::eval_expression;

let expr = Comparison::new(CmpOperator::Eq, "test", 42);
let result = eval_expression(&expr, |var| match var {
    "test" => Some(42),
    _ => None,
});
```

### 表达式解析（未来功能）

虽然当前版本主要通过代码构建表达式，但未来版本计划支持字符串解析：

```rust
// 未来计划的功能
// let expr = Expression::parse("age >= 18 AND status = 'active'")?;
```

## 性能

本项目经过性能优化：

- 避免递归实现，防止栈溢出
- 使用高效的通配符匹配库（wildmatch）
- 基准测试显示在大多数场景下性能良好

运行基准测试：

```bash
cargo bench
```

## 测试

运行所有测试：

```bash
cargo test
```

## 贡献

欢迎提交 Issue 和 Pull Request！

1. Fork 本仓库
2. 创建你的特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交你的更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 打开一个 Pull Request

## 许可证

本项目采用 MIT 或 Apache-2.0 双重许可证。详见 [LICENSE-MIT](LICENSE-MIT) 和 [LICENSE-APACHE](LICENSE-APACHE)。

## 更新日志

### 0.1.1
- 修复了 black_box 废弃警告
- 优化了性能

### 0.1.0
- 初始发布
- 支持基本的逻辑和比较运算
- Rust 和 SQL 风格符号支持
