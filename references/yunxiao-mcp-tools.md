# 云效 MCP 测试管理工具参考文档

本文档记录云效 MCP（alibabacloud-devops-mcp-server）中测试管理相关的全部工具定义。

MCP 配置名称为 `yunxiao`，所有工具调用前缀为 `mcp__yunxiao__`。

## 重要限制

云效 MCP **没有** `create_test_plan` 工具。测试计划需要在云效 UI 中手动创建，或通过 `create_work_item` 以工作项形式创建。Skill 可以通过 `list_test_plans` 查询已有测试计划。

### 项目协作工具补充

以下工具用于「Apifox 报告 → 创建缺陷」场景，属于项目协作范畴，需要**项目协作读写**权限（只读场景只需只读）：

| 工具 | 作用 | 权限要求 |
|------|------|----------|
| `search_projects` | 搜索项目列表 | 只读 |
| `get_project` | 获取项目详情 | 只读 |
| `get_work_item_types` | 获取项目工作项类型（如缺陷类型） | 只读 |
| `get_work_item_type_field_config` | 获取工作项类型的字段配置 | 只读 |
| `list_sprints` | 获取项目迭代列表 | 只读 |
| `search_organization_members` | 按姓名搜索组织成员 | 组织管理只读 |
| `create_work_item` | 创建工作项（缺陷/需求/任务） | **读写** |

---

## 1. list_test_repos — 查询用例库列表

获取当前组织下的测试用例库列表，支持按名称模糊筛选。

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| organizationId | string | 是 | 组织 ID |
| page | integer | 否 | 页码，默认 1 |
| perPage | integer | 否 | 每页条数，最大 100，默认 20 |
| name | string | 否 | 用例库名称模糊匹配 |

**使用场景**：写入用例前，先查询用例库获取 `testRepoId`。

---

## 2. list_testcase_directories — 查询用例目录列表

获取指定用例库的目录树。

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| organizationId | string | 是 | 组织 ID |
| testRepoId | string | 是 | 用例库唯一标识 |

**使用场景**：查找用户指定的测试模块对应的目录 ID，用于创建用例时指定目录。

---

## 3. create_testcase_directory — 创建用例目录

在用例库中创建新目录。

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| organizationId | string | 是 | 组织 ID |
| testRepoId | string | 是 | 用例库唯一标识 |
| name | string | 是 | 目录名称 |
| parentIdentifier | string | 否 | 父目录 ID |

**使用场景**：当用户指定的测试模块目录不存在时，先创建目录再写入用例。

---

## 4. get_testcase_field_config — 获取用例字段配置

获取用例库的自定义字段配置。

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| organizationId | string | 是 | 组织 ID |
| testRepoId | string | 是 | 用例库唯一标识 |

**使用场景**：创建用例前获取字段配置，了解哪些自定义字段可用（如优先级、用例类型等）。

---

## 5. create_testcase — 创建测试用例（核心工具）

在指定用例库中创建测试用例。

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| organizationId | string | 是 | 组织 ID |
| testRepoId | string | 是 | 用例库唯一标识 |
| subject | string | 否 | 用例标题，最大 256 字符 |
| assignedTo | string | 否 | 负责人 userId |
| directoryId | string | 否 | 目录 ID |
| preCondition | string | 否 | 前置条件 |
| labels | string[] | 否 | 标签 ID 列表 |
| customFieldValues | object | 否 | 自定义字段值 |
| testSteps | object | 否 | 测试步骤（见下方详细说明） |

### testSteps 结构

| 字段 | 类型 | 必填 | 描述 |
|------|------|------|------|
| contentType | string | 是 | 内容格式：`TABLE` 或 `TEXT` |
| stepContent | string | 否 | TEXT 格式时的步骤内容 |
| expectedResult | string | 否 | TEXT 格式时的期望结果 |
| content | array | 否 | TABLE 格式时的步骤列表 |

### TABLE 格式 content 数组项

| 字段 | 类型 | 描述 |
|------|------|------|
| step | string | 测试步骤 |
| expected | string | 期望结果 |

**使用场景**：将审核后的测试用例逐条写入云效用例库。

**示例（TABLE 格式）**：

```json
{
  "organizationId": "org-xxx",
  "testRepoId": "repo-xxx",
  "subject": "正常登录-手机号验证码登录",
  "directoryId": "dir-xxx",
  "preCondition": "已注册手机号，测试环境可用",
  "testSteps": {
    "contentType": "TABLE",
    "content": [
      {
        "step": "打开登录页面",
        "expected": "登录页面正常展示，包含手机号输入框和验证码按钮"
      },
      {
        "step": "输入已注册手机号，点击获取验证码",
        "expected": "验证码发送成功，提示验证码已发送"
      },
      {
        "step": "输入正确验证码，点击登录",
        "expected": "登录成功，跳转到首页"
      }
    ]
  }
}
```

---

## 6. search_testcases — 搜索测试用例

在用例库中搜索用例，支持目录和条件过滤。

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| organizationId | string | 是 | 组织 ID |
| testRepoId | string | 是 | 用例库唯一标识 |
| directoryId | string | 否 | 目录 ID |
| conditions | string | 否 | 过滤条件（JSON 串） |
| page | integer | 否 | 页码，默认 1 |
| perPage | integer | 否 | 每页条数，最大 200，默认 20 |
| orderBy | string | 否 | 排序字段：`gmtCreate` 或 `name`，默认 `gmtCreate` |
| sort | string | 否 | 排序方式：`desc` 或 `asc`，默认 `desc` |

**使用场景**：写入前检查是否已存在同名用例，避免重复创建。

---

## 7. get_testcase — 获取用例详情

获取单个测试用例的详细信息。

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| organizationId | string | 是 | 组织 ID |
| testRepoId | string | 是 | 用例库唯一标识 |
| testcaseId | string | 是 | 用例唯一标识 |

---

## 8. delete_testcase — 删除用例

删除指定的测试用例。

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| organizationId | string | 是 | 组织 ID |
| testRepoId | string | 是 | 用例库唯一标识 |
| testcaseId | string | 是 | 用例唯一标识 |

---

## 9. list_test_plans — 查询测试计划列表

获取当前组织下的测试计划列表。

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| organizationId | string | 是 | 组织 ID |

**重要**：云效 MCP 没有创建测试计划的工具。测试计划需要在云效 UI 中手动创建。

---

## 10. get_test_result_list — 查询计划中的用例列表

获取测试计划中指定目录下的用例列表。

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| organizationId | string | 是 | 组织 ID |
| testPlanIdentifier | string | 是 | 测试计划 ID |
| directoryIdentifier | string | 是 | 目录 ID |

---

## 11. update_test_result — 更新测试结果

更新测试计划中某条用例的执行状态。

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| organizationId | string | 是 | 组织 ID |
| testplanId | string | 是 | 测试计划唯一标识 |
| testcaseId | string | 是 | 测试用例唯一标识 |
| executor | string | 否 | 执行人 userId |
| status | string | 否 | 状态：`TODO`、`PASS`、`FAILURE`、`POSTPONE` |

---

## 12. get_test_plan_progress — 获取计划执行进度

获取测试计划的用例执行进度统计（通过/失败/延后/待执行）。

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| organizationId | string | 是 | 组织 ID |
| testPlanIdentifier | string | 是 | 测试计划唯一标识 |

---

## 13. list_test_plan_result_directories — 查询计划结果目录

获取测试计划结果目录列表，按用例库分组返回目录树及每个目录下的用例数量。

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| organizationId | string | 是 | 组织 ID |
| testPlanIdentifier | string | 是 | 测试计划唯一标识 |

---

## 14. list_test_repo_tags — 查询用例库标签

获取用例库的标签列表，支持分页和名称过滤。

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| organizationId | string | 是 | 组织 ID |
| id | string | 是 | 用例库唯一标识 |
| q | string | 否 | 按名称关键词过滤 |
| page | integer | 否 | 页码，默认 1 |
| perPage | integer | 否 | 每页条数，最大 100，默认 20 |

---

## 15. create_work_item — 创建工作项

创建项目工作项，可用于创建缺陷（Bug）或测试计划（作为自定义工作项类型）。

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| organizationId | string | 是 | 组织 ID |
| spaceId | string | 是 | 项目唯一标识 |
| subject | string | 是 | 工作项标题 |
| workitemTypeId | string | 是 | 工作项类型 ID |
| assignedTo | string | 是 | 指派人 userId |
| description | string | 否 | 描述 |
| formatType | string | 否 | 描述格式：`RICHTEXT` 或 `MARKDOWN` |
| customFieldValues | object | 否 | 自定义字段值 |
| labels | string[] | 否 | 关联标签 ID |
| parentId | string | 否 | 父工作项 ID |
| participants | string[] | 否 | 参与人 userId 列表 |
| sprint | string | 否 | 关联迭代 ID |
| trackers | string[] | 否 | 抄送人 userId 列表 |
| verifier | string | 否 | 验证人 userId |
| versions | string[] | 否 | 关联版本 ID 列表 |

**使用场景**：创建缺陷时，`workitemTypeId` 使用 Bug 类型（通过 `get_work_item_types` 查询，category 设为 `Bug`）。

---

## 16. get_work_item_types — 查询工作项类型

获取项目的工作项类型列表。

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| organizationId | string | 是 | 组织 ID |
| id | string | 是 | 项目唯一标识 |
| category | string | 是 | 类型类别：`Req`、`Bug`、`Task` 等 |

---

## 17. get_work_item_type_field_config — 获取工作项字段配置

获取指定工作项类型的字段配置，包括必填字段、字段类型、选项列表等。

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| organizationId | string | 是 | 组织 ID |
| projectId | string | 是 | 项目唯一标识（**注意：参数名为 `projectId`，不是 `id`**） |
| workItemTypeId | string | 是 | 工作项类型 ID |

**返回字段结构**：

| 字段 | 类型 | 说明 |
|------|------|------|
| name | string | 字段名称（如"缺陷类型"、"优先级"） |
| id | string | 字段 ID（用于 `customFieldValues`） |
| type | string | 字段类型：`NativeField`、`CustomField`、`SystemCustomField`、`Role`、`Application` |
| format | string | 格式：`string`、`list`、`text`、`user`、`date`、`float`、`sprint`、`tag` 等 |
| required | boolean | 是否必填 |
| options | array | 选项列表（list 格式时） |
| options[].value | string | 选项显示值 |
| options[].id | string | 选项 ID（**传入 customFieldValues 时用这个值，不是显示值**） |
| defaultValue | string | 默认值 |

**使用场景**：创建缺陷前必须调用此工具获取必填字段列表和选项 ID。不同项目的字段配置不同，不能硬编码字段 ID 或选项 ID。

> **已验证**：嘉泰美满项目的缺陷必填字段包括：标题、负责人、缺陷类型（自定义）、优先级、严重程度、环境信息（自定义）、复现概率（自定义）、功能模块（自定义）、迭代。

---

## 18. list_sprints — 查询迭代列表

获取项目的迭代（Sprint）列表。

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| organizationId | string | 是 | 组织 ID |
| id | string | 是 | 项目唯一标识（**注意：参数名为 `id`，不是 `projectId`**） |
| status | string[] | 否 | 按状态过滤：`TODO`、`DOING`、`ARCHIVED` |
| page | integer | 否 | 页码，默认 1 |
| perPage | integer | 否 | 每页条数，最大 100 |

**返回字段**：

| 字段 | 类型 | 说明 |
|------|------|------|
| id | string | 迭代唯一标识 |
| name | string | 迭代名称 |
| status | string | 状态：`TODO`、`DOING`、`ARCHIVED` |
| startDate | integer | 开始时间（时间戳） |
| endDate | integer | 结束时间（时间戳） |

**使用场景**：创建缺陷时需要关联当前迭代，筛选 `status: "DOING"` 的迭代。

---

## 19. search_organization_members — 搜索组织成员

按姓名或关键词搜索组织成员，获取 userId。

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| organizationId | string | 是 | 组织 ID |
| query | string | 否 | 搜索关键词（如成员姓名） |
| page | integer | 否 | 页码，默认 1 |
| perPage | integer | 否 | 每页条数，默认 100 |

**返回字段**：

| 字段 | 类型 | 说明 |
|------|------|------|
| id | string | 成员 userId |
| name | string | 成员姓名 |
| email | string | 邮箱 |
| mobile | string | 手机号 |

**使用场景**：用户提供责任人姓名时，通过此工具搜索对应的 userId，用于 `assignedTo` 字段。

> **权限要求**：需要**组织管理**权限（只读即可）。

---

## 20. search_projects — 搜索项目

搜索当前组织下的项目列表。

| 参数 | 类型 | 必填 | 描述 |
|------|------|------|------|
| organizationId | string | 是 | 组织 ID |
| scenarioFilter | string | 否 | 场景过滤：`participate`（参与的项目）等 |
| userId | string | 否 | 用户 ID |
| page | integer | 否 | 页码 |
| perPage | integer | 否 | 每页条数 |

**使用场景**：列出项目供用户选择，获取 `projectId`（即 `spaceId`）。

---

## 典型调用流程

### 写入测试用例到云效

```
1. list_test_repos(organizationId, name="项目名")
   → 获取 testRepoId

2. list_testcase_directories(organizationId, testRepoId)
   → 查找目标模块目录 directoryId
   → 如果不存在，create_testcase_directory 创建目录

3. get_testcase_field_config(organizationId, testRepoId)
   → 获取自定义字段配置（如优先级字段）

4. search_testcases(organizationId, testRepoId, directoryId)
   → 检查是否已存在同名用例

5. create_testcase(organizationId, testRepoId, subject, directoryId, preCondition, testSteps)
   → 逐条创建用例
```

### 创建缺陷到云效（完整流程）

```
1. search_projects(organizationId, scenarioFilter="participate")
   → 获取项目列表，用户选择目标项目，记录 projectId

2. search_organization_members(organizationId, query="责任人姓名")
   → 搜索责任人，获取 userId

3. get_work_item_types(organizationId, id=projectId, category="Bug")
   → 获取缺陷工作项类型列表，选择"缺陷"，记录 workitemTypeId

4. get_work_item_type_field_config(organizationId, projectId=projectId, workItemTypeId=workitemTypeId)
   → 获取缺陷所有字段配置
   → 识别 required=true 的必填字段
   → 记录各 list 字段的 options 数组（创建时需要传 option.id 而非 value）

5. list_sprints(organizationId, id=projectId)
   → 筛选 status="DOING" 的迭代，记录 sprintId

6. create_work_item(
     organizationId,
     spaceId=projectId,
     subject="缺陷标题",
     workitemTypeId=workitemTypeId,
     assignedTo=责任人userId,
     description="Markdown格式描述",
     formatType="MARKDOWN",
     sprint=sprintId,
     customFieldValues={
       "缺陷类型fieldId": "功能缺陷",        // list 类型：直接传中文 value
       "优先级fieldId": "optionId",          // SystemCustomField：传 option.id
       "严重程度fieldId": "optionId",        // SystemCustomField：传 option.id
       "环境信息fieldId": "环境描述文本",      // text 类型：直接传文本
       "复现概率fieldId": "必现",             // list 类型：直接传中文 value
       "功能模块fieldId": "模块名称"           // string 类型：直接传文本
     }
   )
   → 创建缺陷，返回缺陷 ID
```

> **CustomField vs SystemCustomField 的值传法**（已验证）：
> - `CustomField`（自定义字段，如缺陷类型、环境信息、复现概率、功能模块）：`customFieldValues` 中直接传中文 value 字符串
> - `SystemCustomField`（系统自定义字段，如优先级 priority、严重程度 seriousLevel）：`customFieldValues` 中传字段配置中 `options[].id`（不是 value，也不是 displayValue）
> - `NativeField`（原生字段，如 subject、assignedTo、description）：直接作为 `create_work_item` 的顶层参数传递
