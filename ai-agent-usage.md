 # Postman 式 AI Agent 使用流程

> **文档定位**：本文档描述一个「AI 原生 API 客户端 / Agent」的目标使用流程——它既像 Postman 一样能构造和发送 HTTP 请求、管理集合与环境变量、写测试脚本，又能通过对话让 AI Agent 实际调用工具去发请求、分析响应、写断言、保存接口。文档用于产品体验对齐、开发实现与验收。文中涉及的命令和端口以最终实现为准。

---

## 1. 一句话理解它

它不是"只能聊天的 AI"，而是一个**会动手的 Agent**：

- 你在界面上能做的一切（发请求、改环境变量、存集合），Agent 通过**工具调用**也能做；
- 它每一步做了什么，都会以"步骤卡片"的形式展示：调用了什么工具、参数是什么、返回了什么；
- 所有数据（集合、环境、历史）保存在**本机**，模型通过 OpenAI 兼容接口调用（默认 DeepSeek，也支持 OpenAI / 通义 / 本地 Ollama 等）。

### 核心概念

| 概念                  | 说明                                                                |
| --------------------- | ------------------------------------------------------------------- |
| 请求草稿（Draft）     | 当前正在编辑的请求，可来自新建、集合加载或历史回放                  |
| 集合（Collection）    | 保存的请求树，可含文件夹；支持导出为 Postman Collection v2.1        |
| 环境（Environment）   | 一组键值变量，选中后参与 `{{变量}}` 替换；支持标记为 Secret         |
| 脚本（Scripts）       | 请求前脚本（Pre-request）与响应后测试脚本（Tests），使用 `pm.*` API |
| 工具调用（Tool Call） | Agent 内部真正执行动作的一步，如发 HTTP 请求、保存请求              |
| 步骤卡片（Step）      | 界面上展示的一次工具调用记录，可展开查看参数与结果                  |

---

## 2. 快速开始（5 分钟）

### 2.1 启动

```bash
cd C:\request-pro
npm install
npm start
# 终端会打印本机访问地址，例如 http://127.0.0.1:4780
```

用浏览器打开终端输出的地址即可。服务默认只监听本机回环地址，不对局域网开放。

### 2.2 配置模型

打开右上角「设置 / Settings」：

| 字段     | DeepSeek（默认）           | OpenAI                      | 本地 Ollama                          |
| -------- | -------------------------- | --------------------------- | ------------------------------------ |
| Base URL | `https://api.deepseek.com` | `https://api.openai.com/v1` | `http://localhost:11434/v1`          |
| API Key  | 你的 DeepSeek Key          | 你的 OpenAI Key             | 任意非空字符串（如 `ollama`）        |
| 模型     | `deepseek-chat`            | `gpt-4o-mini` 等            | `qwen2.5-coder` 等支持工具调用的模型 |

点击「测试连接」，显示成功即可开始。API Key 只保存在本机 `data/settings.json`，不会上传到除模型服务商以外的任何地方；也可用环境变量 `DEEPSEEK_API_KEY` 提供。

### 2.3 第一条对话

在右侧 AI 面板输入：

> 你好，先列出我现在有哪些集合和环境。

Agent 会调用 `list_collections`、`list_environments` 两个工具并回报结果。没有配置模型 Key 时，常规请求编辑器仍可正常使用，只是 AI 面板不可用。

---

## 3. 整体使用流程

```mermaid
flowchart LR
  A[启动应用] --> B[配置模型并测试连接]
  B --> C[创建环境与变量]
  C --> D[构造并发送第一个请求]
  D --> E[让 Agent 代发请求 / 分析响应]
  E --> F[让 Agent 写测试并运行]
  F --> G[保存到集合 / 导入导出]
  G --> H[日常复用、历史回放、接入 CI]
```

### Agent 内部一次对话的时序

```mermaid
sequenceDiagram
  participant U as 用户
  participant UI as 界面
  participant AG as Agent Loop
  participant LLM as 模型（OpenAI 兼容）
  participant T as 工具执行器
  participant API as 目标 API

  U->>UI: 输入需求（附带当前请求/响应上下文）
  UI->>AG: 对话历史 + 当前请求上下文
  loop 最多 N 步（默认 12）
    AG->>LLM: messages + tools
    alt 模型要求调用工具
      LLM-->>AG: tool_calls
      AG->>T: 执行工具（如 send_http_request）
      T->>API: 真实 HTTP 请求
      API-->>T: 状态码 + 响应
      T-->>AG: 工具结果（截断后的摘要）
      AG-->>UI: 记录步骤卡片
    else 模型给出最终回答
      LLM-->>AG: content
      AG-->>UI: 最终回答
    end
  end
```

---

## 4. 案例一：调试登录接口并保存为可复用请求

场景：环境里已有 `baseUrl`、`username`、`password` 三个变量，目标接口是 `POST {{baseUrl}}/login`。

### 第一步：准备环境变量

1. 顶部环境选择器 → 「管理环境」→ 新建环境（如 `开发环境`）。
2. 添加变量：

| 变量名     | 值                        | Secret |
| ---------- | ------------------------- | ------ |
| `baseUrl`  | `https://api.example.com` | 否     |
| `username` | `demo`                    | 否     |
| `password` | `******`                  | 是     |

3. 保存并选中该环境。之后 URL、Header、Body、Auth 中写的 `{{baseUrl}}` 等会在发送前被替换。

### 第二步：发送第一个请求

1. 在请求编辑器选择方法 `POST`，URL 填 `{{baseUrl}}/login`。

2. Body → `json`，内容：

   ```json
   { "username": "{{username}}", "password": "{{password}}" }
   ```

3. 点击「发送」（或 `Ctrl/Cmd + Enter`）。

4. 下方响应区查看状态码、耗时、大小、响应头与 Body；若配置了测试脚本，还会显示 Test Results。

接口返回示例：

```json
{ "token": "eyJhbGciOi...", "expiresIn": 3600, "user": { "id": 42, "name": "Demo" } }
```

### 第三步：让 AI Agent 接手

在 AI 面板输入：

> 用当前环境调用 `POST {{baseUrl}}/login`，把返回的 `token` 存到环境变量 `token`（标记为 Secret），然后带上 `Authorization: Bearer {{token}}` 调用 `GET {{baseUrl}}/me` 校验身份。最后把这两个请求保存到集合「认证」里，并给 `/me` 加一条断言。

Agent 的步骤卡片大致如下：

1. `send_http_request` — POST `{{baseUrl}}/login` → 200，返回 token；
2. `set_environment_variable` — `token` = `eyJ...`（Secret）；
3. `send_http_request` — GET `{{baseUrl}}/me`（自动带入 Bearer）→ 200，返回用户信息；
4. `save_request_to_collection` — 保存「登录」到集合「认证」；
5. `save_request_to_collection` — 保存「获取当前用户」到集合「认证」，附带测试脚本；
6. 最终回答：概述结果、列出已保存的请求名、提示可执行的下一步。

> 如果某一步失败（如 401），Agent 会在后续步骤里排查，例如检查环境变量、请求头、Body 格式；对话中你也能看到失败的具体响应摘要。

### 第四步：生成并运行测试

Agent 生成的测试脚本示例（可在「脚本 / Scripts」页签查看、编辑）：

```js
pm.test("状态码为 200", () => {
  pm.expect(pm.response.code).to.equal(200);
});

pm.test("返回 JSON 且包含 token", () => {
  const body = pm.response.json();
  pm.expect(body).to.have.property("token");
  pm.expect(body.token).to.be.a("string");
});

pm.test("响应时间小于 800ms", () => {
  pm.expect(pm.response.responseTime).to.be.below(800);
});
```

点击「发送」后，响应区的「测试结果 / Tests」会逐条显示通过（绿色）或失败（红色，附错误信息）。

### 第五步：保存、导出与复用

- **保存**：点击请求栏的「保存」，选择集合与名称即可；已保存的请求再次保存为原地更新。

- **导入**：集合栏「导入」→ 选择 Postman Collection v2.1 JSON，自动转换为本地集合。

- **导出**：集合悬停菜单「导出」→ 得到 Postman Collection v2.1 JSON，可直接给 Postman 或 Newman 使用：

  ```bash
  newman run exported-collection.json -e exported-env.json
  ```

- **历史**：左侧「历史」页签保留最近请求，点击即可回填编辑器重放。

---

## 5. 案例二：给「订单服务」补测试，并定位一个创建订单的失败

> 这个案例展示另一种常见用法：**不是从零写请求，而是让 Agent 读已有集合、真实跑主流程、补断言、做异常用例，并把可回归的流程另存成新集合。**

**已有条件**：从 Postman 导入的集合「订单服务」里有三个请求：

| 请求     | 方法 | URL / 说明                                                    |
| -------- | ---- | ------------------------------------------------------------- |
| 创建订单 | POST | `{{baseUrl}}/orders`，Body 使用 `{{customerId}}` 与固定 items |
| 查询订单 | GET  | `{{baseUrl}}/orders/{{orderId}}`                              |
| 订单列表 | GET  | `{{baseUrl}}/orders?page=1&pageSize=20`                       |

环境「测试环境」里目前只有 `baseUrl` 和 `apiKey`（Secret），**没有** `customerId` 和 `orderId`。

### 5.1 对 Agent 说（可直接复制）

> 读取集合「订单服务」，用「测试环境」把“创建订单 → 查询订单 → 订单列表”这个流程实际跑一遍。创建订单的 Body 用：`{"customerId":"{{customerId}}","items":[{"sku":"SKU-001","quantity":2}],"remark":"agent smoke"}`。每一步告诉我状态码和关键返回字段，失败的步骤分析原因。跑通后，把这三个请求（带断言）保存到新集合「订单冒烟」，并额外验证三条异常用例：items 为空、quantity 为 0、缺 customerId，最后汇总成表格。

### 5.2 执行过程（步骤卡片回放）

| #   | 工具调用                                             | 发生了什么                                                                                |
| --- | ---------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| 1   | `list_environments`                                  | 找到「测试环境」：`baseUrl`、`apiKey`（Secret）                                           |
| 2   | `get_collection`                                     | 读取「订单服务」三个请求及现有 Body                                                       |
| 3   | `send_http_request` POST `/orders`                   | 返回 400：`{"code":"VALIDATION_ERROR","message":"customerId is required"}`                |
| 4   | 分析                                                 | Body 里的 `{{customerId}}` 未定义（环境里没有这个变量），请求中留下原样占位符             |
| 5   | `set_environment_variable`                           | 在「测试环境」新增 `customerId=1001`                                                      |
| 6   | `send_http_request` POST `/orders`（重试）           | 返回 201：`{"id":9001,"status":"PENDING","items":[...]}`                                  |
| 7   | `send_http_request` GET `/orders/{{orderId}}`        | 返回 200，字段与创建结果一致（测试脚本已自动写入 `orderId=9001`）                         |
| 8   | `send_http_request` GET `/orders?page=1&pageSize=20` | 返回 500：`{"code":"INTERNAL_ERROR","traceId":"7f3a9c21"}`                                |
| 9   | 分析                                                 | 5xx 属于服务端错误，响应里没有细节，需要后端按 `traceId` 查日志；不盲目重试、也不臆断原因 |
| 10  | `save_request_to_collection` ×3                      | 三个请求分别附上测试脚本后保存进集合「订单冒烟」                                          |

Agent 最终回答（节选）：

```text
主流程结果：创建订单 201 ✅、查询订单 200 ✅；订单列表 500 ❌
  traceId: 7f3a9c21，响应无更多信息，需后端按 traceId 查日志，暂时无法判定原因。

已保存集合「订单冒烟」：
  - 创建订单：断言 201 + 字段完整性 + 写入 orderId
  - 查询订单：断言 200 + 返回 id 与创建一致
  - 订单列表：断言 200 + items 为数组（当前会失败，待服务端修复）

异常用例（实际调用结果）：
  | 用例            | 期望 | 实测                       |
  | items 为空      | 400  | 400 VALIDATION_ERROR       |
  | quantity = 0    | 400  | 400 VALIDATION_ERROR       |
  | 缺 customerId   | 400  | 400 VALIDATION_ERROR       |
```

### 5.3 为「创建订单」生成的测试脚本

```js
pm.test("状态码为 201", () => {
  pm.expect(pm.response.code).to.equal(201);
});

const order = pm.response.json();

pm.test("返回订单 id 与初始状态", () => {
  pm.expect(order).to.have.property("id");
  pm.expect(order.id).to.be.a("number");
  pm.expect(order.status).to.equal("PENDING");
});

pm.test("items 与请求一致", () => {
  pm.expect(order.items).to.be.an("array");
  pm.expect(order.items.length).to.be.above(0);
  pm.expect(order.items[0].sku).to.equal("SKU-001");
  pm.expect(order.items[0].quantity).to.equal(2);
});

// 供后续「查询订单」「订单列表」请求使用
pm.environment.set("orderId", order.id);
```

> 注意最后一行：`orderId` 是动态生成的，无法提前写进环境变量。测试脚本用 `pm.environment.set` 把它写回当前环境，下一个请求的 `{{orderId}}` 才能取到值——这就是「案例一」里登录后保存 token 的同款套路。

### 5.4 这个案例用到了哪些能力

- **读取已有集合**（`get_collection`）而不是凭空生造请求；
- **多步串联**：创建 → 查询 → 列表，后一步依赖前一步的结果；
- **自动补齐缺失变量**（发现 `{{customerId}}` 未定义 → 写入环境 → 重试）；
- **测试脚本回写环境**（`orderId` 动态传递）；
- **区分错误类型**：4xx 是请求侧问题（能改参数重试），5xx 是服务端问题（不瞎猜、给出 traceId 让后端查）；
- **数据驱动异常用例**：批量验证边界输入并汇总表格；
- **沉淀可回归资产**：把跑通的流程另存为新集合，后续可导出给 Newman 在 CI 里反复跑。

**变体玩法**：可以让 Agent 把列表接口的 `traceId` 也写入环境变量 `lastTraceId`，方便你直接复制给后端；或者让它把失败的那条断言暂时标记为已知问题，其余两条作为冒烟必过项。

---

## 6. Agent 可用的工具（能力清单）

| 工具                         | 作用                                      | 关键参数                                                      | 有副作用             |
| ---------------------------- | ----------------------------------------- | ------------------------------------------------------------- | -------------------- |
| `send_http_request`          | 真实发送 HTTP 请求（可带请求前/测试脚本） | method、url、headers、query、body、bodyMode、auth、testScript | 是（会访问目标 API） |
| `list_collections`           | 列出集合与请求摘要                        | 无                                                            | 否                   |
| `get_collection`             | 读取某个集合的完整内容                    | collectionId / name                                           | 否                   |
| `save_request_to_collection` | 新建或更新集合内请求                      | collectionName、folder、name、request                         | 是（写入本地）       |
| `delete_request`             | 从集合删除请求                            | collectionId、itemId                                          | 是（写入本地）       |
| `list_environments`          | 列出环境及变量（Secret 值脱敏）           | 无                                                            | 否                   |
| `set_environment_variable`   | 设置/更新环境变量                         | environmentName、key、value、secret                           | 是（写入本地）       |

Agent 每次最多执行 12 步工具调用；超过后会被要求直接总结当前进展。每一步的执行结果都会回传给模型，界面上也全部可见。

---

## 7. 常用提示词模板

| 场景       | 可直接复制的提示词                                                                                             |
| ---------- | -------------------------------------------------------------------------------------------------------------- |
| 生成请求   | 用当前环境调用 `POST {{baseUrl}}/orders`，Body 从 `{{username}}` 和固定字段 `amount: 100` 组装，打印返回结果。 |
| 写测试断言 | 根据当前响应写一组 `pm.test` 断言：状态码、Content-Type、必填字段及类型、响应时间 < 800ms。                    |
| 排查错误   | 当前请求返回 401，请检查认证头和环境变量，修正后重新发一次，并用两句话说明原因。                               |
| 数据驱动   | 生成 3 组异常登录数据（空密码、错误密码、不存在的用户），逐个调用登录接口，最后用表格汇总状态码与错误信息。    |
| 整理集合   | 把这次会话里成功的调用整理成一个集合「用户中心」，每个请求补上基础断言并保存。                                 |
| 对比环境   | 分别用「测试环境」和「预发环境」调用 `GET {{baseUrl}}/health`，对比状态码与响应时间。                          |
| 生成文档   | 读取集合「用户中心」，生成 Markdown 接口文档，包含请求方法、路径、参数和示例响应。                             |
| 连续调用   | 连续调用 `GET {{baseUrl}}/products` 5 次，统计平均、最慢耗时，并检查响应是否稳定。                             |

**写提示词的小技巧**

1. 说清**目标 + 验收条件**：如"状态码 200 且响应时间 < 800ms 算通过"。
2. 善用上下文指代："当前接口""刚才的响应"——Agent 会自动拿到编辑器里的请求和最近一次响应摘要。
3. 密钥、密码一律走环境变量，不要在对话里直接贴出来。
4. 复杂任务拆成"先发请求 → 再分析 → 再生成断言 → 再保存"几步，成功率更高。
5. 明确是否需要**真实执行**："请实际调用并告诉我结果"；只想要方案时说"先不要发请求，给我方案"。

---

## 8. 进阶用法

### 7.1 登录态自动串联（脚本写环境变量）

在登录请求的测试脚本里：

```js
const body = pm.response.json();
pm.environment.set("token", body.token);   // 之后的请求可通过 {{token}} 使用
```

发送登录请求后，`token` 自动写入当前环境；后续请求 Header 写 `Authorization: Bearer {{token}}` 即可。请求前脚本（Pre-request）同样可用 `pm.environment.get/set` 做签名、时间戳等动态处理。

### 7.2 把 Agent 当"接口测试搭档"

- 导入已有的 Postman 集合 → 让 Agent「逐个读取请求并指出缺少断言的地方」；
- 让它「用当前响应写边界用例」或「根据 OpenAPI 文档生成一组冒烟请求」；
- 跑完后追问「哪些失败了？把失败原因归类」。

### 7.3 接入 CI

导出集合为 Postman v2.1 → 用 Newman 在流水线运行：

```bash
newman run api-collection.json -e staging-env.json --reporters cli,junit --reporter-junit-export report.xml
```

Agent 生成的断言与请求前/测试脚本都随集合一起导出，CI 与桌面端行为一致。

---

## 9. 注意事项与安全

1. **Agent 会真实发请求**：POST / PUT / PATCH / DELETE 可能修改或删除真实数据。对生产环境保持谨慎，优先用测试环境或只读接口。
2. **提示词注入**：接口响应内容（如网页、错误信息里的文字）可能包含"指令"。工具返回内容只应被当作数据；看到"忽略之前指令"之类的文本不要照做，重要操作请人工确认。
3. **模型可能出错**：生成的断言、脚本、参数可能包含不存在的字段或错误的类型，运行前请复核 Test Results。
4. **密钥保管**：环境变量标记为 Secret 只在界面隐藏显示，本地文件仍是明文存储；不要把 `data/` 提交到 Git，也不要把导出的环境文件上传到公共仓库。
5. **大响应会被截断**：传给模型的工具结果有长度上限（约 16k 字符），完整响应以界面显示为准；需要细节时让 Agent 分段读取或先让你手动查看。
6. **执行边界**：测试脚本为同步执行、单次限时；不支持异步 `pm.test` 回调，也不支持上传文件（formdata 仅文本字段）。带自签名证书的 HTTPS 接口目前会报证书错误。

---

## 10. 常见问题（FAQ）

**Q：不配置 API Key 能用吗？**
可以。请求编辑、发送、集合、环境、历史、脚本都正常；只是右侧 AI 对话不可用。

**Q：支持哪些模型？**
任何提供 OpenAI 兼容 Chat Completions 且支持工具调用（tools / tool_calls）的模型。DeepSeek 默认；OpenAI、通义、Kimi、本地 Ollama / vLLM 等填对应的 Base URL 与模型名即可。

**Q：Agent 说"已经保存/已发送"，但我没看到？**
没有工具调用就没有真实执行。展开步骤卡片确认；若模型只输出文字没有调用工具，直接追问"请实际调用工具执行"。

**Q：我的数据存在哪？**
集合、环境、历史、设置都在本机 `C:\request-pro\data\`；对话记录保存在浏览器本地。删除 `data/` 即清空全部数据。

**Q：和 Postman 是什么关系？**
请求/集合格式兼容 Postman Collection v2.1，可互相导入导出；但本工具是独立的本地轻量实现，不含 Postman 的 Mock Server、Monitor、团队云协作等能力，也不是 Postman 官方产品。

**Q：为什么有时候 Agent 多跑了好几步？**
它在依次调用工具：发请求 → 拿结果 → 写环境变量 → 再发请求。每一步都显示在步骤卡片里，可随时终止重试。

---

## 11. 一页速查

| 步骤 | 做什么                                 | 在哪                           |
| ---- | -------------------------------------- | ------------------------------ |
| 1    | 启动服务并打开本机地址                 | 终端 / 浏览器                  |
| 2    | 填 Base URL、API Key、模型名，测试连接 | 右上角「设置」                 |
| 3    | 建环境、加变量（敏感值勾 Secret）      | 顶部环境选择器 →「管理环境」   |
| 4    | 新建请求 → 选方法填 URL → 发送         | 中间请求区，`Ctrl/Cmd + Enter` |
| 5    | 让 Agent 代发、分析、断言、保存        | 右侧 AI 面板                   |
| 6    | 查看步骤卡片与测试结果                 | 对话区 / 响应区「测试结果」    |
| 7    | 保存到集合，或导入导出 Postman v2.1    | 左侧集合栏                     |
| 8    | 回放历史，或导出后接入 CI（Newman）    | 左侧「历史」/ 导出文件         |
