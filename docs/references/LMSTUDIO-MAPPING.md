# LM Studio 版字段映射说明

本目录是 `ollama-models` 管理页面的 **LM Studio 专用分支**：界面元素、样式、交互与主版本保持一致，仅将数据来源替换为 LM Studio 本地服务（LM Studio API v1）。

- 目标 API：LM Studio 0.4.0+ 的 REST API v1（默认地址 `http://127.0.0.1:1234`）
- 依据接口：`GET /api/v1/models`（可选 `Authorization: Bearer <token>`）
- 本文档用于将来与主版本做代码级合并时对照，**不建议直接照搬 Ollama 字段语义**。

## 0. 运行前置条件

- 在 LM Studio 中开启本地服务器（默认 `1234` 端口），并在服务器设置中启用 **CORS**（跨域）与 **网络访问**，否则浏览器页面无法直接读取接口。
- 若服务器开启了 API Token 鉴权，在“供应商”表单的 `API Token` 中填写；未开启则留空。
- 浏览器会因 `Authorization` 头触发 CORS 预检（OPTIONS），若 LM Studio 版本不支持预检，请关闭鉴权或通过反向代理访问。

---

## 1. 概念映射

| 主版本（Ollama）概念 | LM Studio 对应 | 本版本处理 |
| --- | --- | --- |
| 供应商 `baseUrl` | LM Studio 服务地址 | 保留；默认端口由 `11434` 改为 `1234` |
| 模型 `name`（`name:tag`） | `key` + 变体 | `name = key`，有变体时追加 `:变体名` |
| `model`（标识） | `key` | 直接使用 `key` |
| `digest`（内容签名，唯一身份） | **不存在** | 置空；前端“签名”列显示 `-`，签名筛选禁用 |
| `digest` 的去重/唯一统计 | 使用组合键 `uid` | `uid = key + ('@' + selected_variant)`；实体/孤本统计改按 `uid` |
| `tag` | 无对应字段 | 由 `key` 推导（去掉“/”前发布方与“@”后变体，再剔除名称和版本号），规则见第 2.1 节 |
| `latest`（最新标签） | **不存在** | 供应商“最新模型”列显示 `-`，仪表盘显示 `-`，标签筛选不再提供 `latest` |
| `modified_at`（修改时间） | **不存在** | 置空；模型“修改时间”列显示空白 |
| `details.family` / `families` | `architecture` | `family = architecture`，`families = [architecture]` |
| `details.parameter_size` | `params_string` | 直接映射 |
| `details.quantization_level` | `quantization.name` | 直接映射 |
| `size` | `size_bytes` | 直接映射 |
| `details.format` | `format`（`gguf` / `mlx`） | 直接映射 |
| `details.parent_model` | **不存在** | 置空 |
| `details.capabilities` | `type` + `capabilities` | 见第 3 节能力映射 |
| `source`（命名空间/发布方） | `publisher` | `source = publisher || 'lmstudio'` |
| `series`（系列） | 无对应字段 | 仍由 `getSeries(key)` 推导，行为不变 |
| 扩展信息 `/api/show` | `GET /api/v1/models` 已含全部字段 | 扩展查询改为读取 v1 列表，见第 4 节 |

---

## 2. 模型对象字段映射（`mapLmStudioModel`）

| 存储字段 | 来源（LM Studio v1 模型对象） | 说明 |
| --- | --- | --- |
| `vendorId` / `vendorName` | 本地供应商记录 | 不变 |
| `model` | `key` | 标识 |
| `name` | `key` + (`":" + selected_variant`) | 简称列会去掉命名空间前缀 |
| `uid` | `key + ("@" + selected_variant)` | **本版本新增的唯一身份键**，替代 `digest` |
| `digest` | 恒为 `''` | 保留字段以兼容主版本结构 |
| `tag` | 由 `key` 推导（`getLmStudioTag`） | 去掉发布方前缀与变体后缀后的规格/版本标记，见第 2.1 节 |
| `variant` | `selected_variant` | **新增**，LM Studio 独有 |
| `type` | `type`（`llm` / `embedding` / `decision`） | **新增**，LM Studio 独有 |
| `loaded` | `loaded_instances.length > 0` | **新增**，表示是否已加载到内存 |
| `modifiedAt` | 恒为 `''` | 不存在对应字段 |
| `size` | `size_bytes` | 字节数 |
| `parentModel` | 恒为 `''` | 不存在对应字段 |
| `format` | `format` | `gguf` / `mlx` |
| `family` | `architecture` | |
| `families` | `[architecture]` | |
| `parameterSize` | `params_string` | 如 `7B`、`0.6B` |
| `quantizationLevel` | `quantization.name` | 如 `Q4_K_M` |
| `contextLength` | `max_context_length`，回退到 `loaded_instances[0].config.context_length` | 直接写入模型记录 |
| `capabilities` | 由 `type` + `capabilities` 推导 | 逗号分隔字符串，见第 3 节 |
| `series` | `getSeries(key)` | 前端推导 |
| `source` | `publisher`，回退 `lmstudio` | 来源列 |
| `createdAt` / `updatedAt` | 抓取时间 | 本地记录时间 |

> `uid` 同时用于：模型表的实体/孤本统计、供应商计数的去重、`modelExtras` 的主键、详情页“同签名标签聚合”。

### 2.1 标签（`tag`）推导规则 `getLmStudioTag`

1. 取 `key`，先去掉 `@` 之后的变体，再取 `/` 之后的部分（去掉发布方）。
2. 按 `-` 拆分后：
   - 若存在形如 `12b`、`4b`、`0.6b` 的参数量片段，则从该片段起到末尾作为标签；
   - 否则若存在形如 `4`、`4.6v`、`v1.5` 的版本片段（且不在末尾），则取其后所有片段；
   - 都不满足时取最后一段。

| 模型 key | 变体 | 推导标签 |
| --- | --- | --- |
| `google/gemma-4-12b-qat` | `q4_0` | `12b-qat` |
| `google/gemma-4-26b-a4b` | `q4_k_m` | `26b-a4b` |
| `qwen/qwen3-vl-4b` | `q4_k_m` | `4b` |
| `zai-org/glm-4.6v-flash` | `q4_k_m` | `flash` |

> `variant`（变体名，如 `q4_k_m`）仍然独立保留在模型记录与详情弹窗中，不再作为标签使用。

### 2.2 简称展示规则 `getLmStudioShortName`

1. 取 `name`，先去掉 `@` 及其后的量化、`:` 之后的变体、`/` 之前的命名空间。
2. 若以 `text-embedding-` 开头，去掉该类别前缀，并去掉末尾的版本号（`-v1.5`、`-v2` 等）。
3. 若形如 `xxx-v2-m3`（版本 + `m3`/`s1`/`l7` 等规格后缀），去掉末尾规格片段。
4. 其余情况直接使用处理后的名称。

| 模型 name | 简称 |
| --- | --- |
| `text-embedding-bge-m3` | `bge-m3` |
| `text-embedding-nomic-embed-text-v1.5` | `nomic-embed-text` |
| `bge-reranker-v2-m3@fp16` | `bge-reranker-v2` |
| `google/gemma-4-12b-qat:q4_0` | `gemma-4-12b-qat` |

> 简称仅影响列表与详情弹窗的显示，存储字段 `name` 仍保持 `key[:variant]` 不变。

---

## 3. 能力字段映射（`lmCapabilities`）

| 界面上显示的能力 | LM Studio 判定 | 说明 |
| --- | --- | --- |
| `completion` | `type === 'llm'` | |
| `embedding` | `type === 'embedding'` | |
| `decision` | `type === 'decision'` | **LM Studio 独有能力，本版本新增** |
| `vision` | `capabilities.vision === true` | |
| `tools` | `capabilities.trained_for_tool_use === true` | |
| `thinking` | `capabilities.reasoning` 存在且为真 | 该字段可能是对象（含 `allowed_options` / `default`） |
| `audio` | **无对应能力** | 保留复选框但 `disabled`，不参与筛选 |

说明：`capabilities.reasoning` 若为 `false` 或缺失，则不显示 `thinking`。

---

## 4. API 端点对照

| 用途 | 主版本（Ollama） | LM Studio 版本 |
| --- | --- | --- |
| 拉取模型列表 | `GET /api/tags` | `GET /api/v1/models` |
| 模型详情补充 | `POST /api/show` | `GET /api/v1/models`（全量字段一次返回） |
| 连通性测试 | `/`、`/v1/models`、`/api/tags` | `/`、`/api/v1/models`、`/api/v0/models`、`/v1/models` |
| 鉴权 | 无 | 可选 `Authorization: Bearer <token>`（供应商表单新增 `API Token`） |
| 加载/卸载/下载 | 无对应 | 预留：`POST /api/v1/models/load`、`/unload`、`/download`，`GET /api/v1/models/download/status`（本版本未接入） |

### 已禁用的功能

| 功能 | 位置 | 处理方式 | 原因 |
| --- | --- | --- | --- |
| 批量扩展 | 模型管理工具栏 | `disabled` | v1 列表已包含全部字段 |
| 全量扩展 | 模型管理工具栏 | `disabled` | 同上 |
| 更新扩展 | 模型详情弹窗 | `disabled` | v1 列表已包含扩展字段，无需单独更新 |
| 关联扩展 | 系统配置 → 刷新模式 | 复选框 `disabled` | 刷新供应商时已一次性获取完整信息 |
| 签名筛选 | 模型筛选栏 `#filter-digest` | `disabled`，占位符改为“签名(不适用)” | LM Studio 无 `digest` |
| audio 能力筛选 | 能力下拉 | 复选框 `disabled` | LM Studio 无音频能力标记 |
| 最新模型统计 | 供应商列 / 仪表盘卡片 / 仪表盘图表 | 显示 `-`（图表为 0） | LM Studio 无 `latest` 概念 |

### 仍然可用的按钮

- 供应商：刷新（拉取 `/api/v1/models`）、测试、修改、详情、删除
- 模型：查询、重置条件、详情、更新模型（按 `uid`/`key` 重新匹配并回写）

---

## 5. 存储命名空间

为避免与主版本部署在同一 origin 时互相污染：

| 项目 | 主版本 | LM Studio 版本 |
| --- | --- | --- |
| IndexedDB 名称 | `ollamaModelsDB` | `lmstudioModelsDB` |
| localStorage 前缀 | `ollama*` | `lmstudio*` |
| `modelExtras` 主键 | `digest` | `uid` |
| `models` 索引 | `digest`、`vendorId_digest` | `uid`、`vendorId_uid` |

导出文件名前缀同步改为 `lmstudio-*`。

---

## 6. LM Studio 独有且已保留的字段

- `type`：模型类型（`llm` / `embedding` / `decision`），详情弹窗显示为“类型”
- `variant` / `selected_variant`：变体，详情弹窗显示为“变体”
- `loaded`：是否已加载，详情弹窗显示为“加载状态”
- `architecture`：已映射到“家族”列
- `publisher`：已映射到“来源”列
- `decision` 能力：新增能力标签与筛选项

---

## 7. 后续升级建议

1. **模型生命周期管理**：接入 `/api/v1/models/load`、`/unload`，在模型详情或列表增加“加载/卸载”按钮（仅对 `llm` 有意义）。
2. **模型下载**：接入 `/api/v1/models/download` 与 `/api/v1/models/download/status`，可复用现有“扩展查询”进度弹窗的交互骨架。
3. **变体选择**：LM Studio 支持为同一 `key` 选择不同 `variant`；后续可将 `variants` 展开为独立行，或在详情页提供切换。
4. **签名/去重语义**：若未来 LM Studio 增加哈希或版本标识，可将 `uid` 替换为真实签名，并把 `digest` 恢复为唯一键；统计逻辑已集中在 `uid`，替换成本较低。
5. **`latest` 语义**：若需要“最新模型”，可用 `publisher` + 发布时间推导，但需 LM Studio 提供时间字段，目前不可得。
6. **v0 API 兼容**：`/api/v0/models` 已弃用且字段更少，本版本仅作为连通性探测地址，不建议作为数据源。
7. **鉴权**：若 LM Studio 开启鉴权，所有请求需带 `Authorization: Bearer <token>`；新增的 `vendorHeaders()` 已统一处理，后续新增接口请复用。
8. **合并注意事项**：本版本保留主版本的文件结构、函数顺序与命名；合并时建议以主版本为基础，把 `mapLmStudioModel`、`lmCapabilities`、`lmContextLength`、`lmUid`、`vendorHeaders` 作为适配层引入，避免改动主版本 UI 逻辑。
