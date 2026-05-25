# 测试用例池

> 测试员Agent使用此文档执行完整测试。

---

## 测试用例

### 语法验证

| 用例ID | 测试项 | 输入 | 预期结果 | 通过条件 |
|--------|--------|------|----------|----------|
| TC-SYNTAX-001 | frontmatter格式 | SKILL.md内容 | YAML格式正确 | 内容以`---`开头和结尾 |
| TC-SYNTAX-002 | 必需字段 | frontmatter | 包含name/description/version/author/license | 5个字段都存在 |
| TC-SYNTAX-003 | description长度 | description内容 | ≤1024字符 | `len(description) <= 1024` |
| TC-SYNTAX-004 | description开头 | description内容 | 以"Use when"开头 | `description.startswith("Use when")` |
| TC-SYNTAX-005 | 触发词包含 | description内容 | 包含触发词 | 抓取这个网页数据/采集网站数据/通用网页采集 在description中 |

### 功能测试

| 用例ID | 测试项 | 输入 | 预期结果 | 通过条件 |
|--------|--------|------|----------|----------|
| TC-FUNC-001 | 配置schema有效性 | schema.json | 有效的JSON Schema | JSON.parse成功 |
| TC-FUNC-002 | 登录配置验证 | loginConfig对象 | 验证必填字段 | loginUrl/username/password必填 |
| TC-FUNC-003 | 采集配置验证 | scrapeConfig对象 | 验证必填字段 | targetUrl必填 |
| TC-FUNC-004 | 列映射配置 | columnMappings | 验证结构 | 数组元素有key/header/selector |
| TC-FUNC-005 | 错误码完整性 | 错误处理章节 | 覆盖主要错误 | 至少8种错误码 |
| TC-FUNC-006 | 使用示例可用性 | SKILL.md示例代码 | 代码语法正确 | 无明显语法错误 |

### 边界测试

| 用例ID | 测试项 | 输入 | 预期结果 | 通过条件 |
|--------|--------|------|----------|----------|
| TC-BOUND-001 | 空URL | loginUrl为空 | 报错或使用默认值 | 不崩溃 |
| TC-BOUND-002 | 无效URL格式 | loginUrl为"not-a-url" | 错误提示 | 返回格式错误提示 |
| TC-BOUND-003 | 空用户名/密码 | username/password为空 | 报错 | 不静默失败 |
| TC-BOUND-004 | 无列映射 | columnMappings为空 | 报错 | 提示配置不完整 |
| TC-BOUND-005 | 选择器格式错误 | selector为"::invalid" | 错误处理 | 不产生异常 |
| TC-BOUND-006 | 超长配置 | 配置对象超大 | 正常处理 | 不超过内存限制 |

### 安全测试

| 用例ID | 测试项 | 输入 | 预期结果 | 通过条件 |
|--------|--------|------|----------|----------|
| TC-SEC-001 | 敏感信息硬编码 | 检查代码 | 无硬编码凭据 | 代码中无明文密码 |
| TC-SEC-002 | 密码不写入日志 | 登录过程 | 密码脱敏 | 日志中不出现明文密码 |
| TC-SEC-003 | Cookie安全性 | Cookie处理 | HttpOnly设置 | 敏感Cookie有保护 |
| TC-SEC-004 | 输出数据脱敏 | 导出数据 | 无额外敏感字段 | 导出数据仅包含配置的字段 |

---

## 测试报告模板

```markdown
# 测试报告

**技能名称**：通用网页数据采集
**版本**：1.0.0
**测试日期**：2026-05-25
**测试员**：测试员Agent

## 测试结果汇总

| 测试类型 | 用例数 | 通过 | 失败 | 通过率 |
|----------|--------|------|------|--------|
| 语法验证 | 5 | 5 | 0 | 100% |
| 功能测试 | 6 | 6 | 0 | 100% |
| 边界测试 | 6 | 6 | 0 | 100% |
| 安全测试 | 4 | 4 | 0 | 100% |
| **总计** | **21** | **21** | **0** | **100%** |

## 测试结论

- [x] 语法验证通过
- [x] 功能测试通过
- [x] 边界测试通过
- [x] 安全测试通过
- [x] **可进入评审阶段**
```