# LM Studio Models Manager

> 基于 LM Studio API 的多服务本地模型管理工具 —— 纯前端实现，无需后端和构建。

## ✨ 简介

**LM Studio Models Manager** 基于 [ollama_models](https://github.com/xz1127/ollama_models) 改造，用于集中浏览和管理多个 LM Studio 实例的模型清单。项目保留原有界面与交互，将数据来源适配为 LM Studio REST API v1，支持模型筛选、详情查看和可视化统计，数据保存在浏览器本地。

## 🚀 快速开始

1. 克隆或下载本仓库。
2. 在 LM Studio 中开启本地服务器，默认地址为 `http://127.0.0.1:1234`，并启用 CORS；访问其他设备上的服务时，还需启用网络访问。
3. 使用浏览器打开 `src/index.html`。
4. 切换到「供应商管理」，新增服务根地址，按需填写 API Token，保存后点击「刷新」拉取模型。

> 服务地址无需附加 `/api/v1`。若浏览器限制本地文件访问，可通过静态站点服务打开页面；图表依赖 CDN 资源，需要网络连接。

## 🧩 主要功能

### 📊 模型总览
- 供应商数量、模型总数、实体模型数和孤本模型数统计。
- 饼图、棒图、表格三种视图，直观展示模型分布。
- 按模型标识与变体组合去重，而非按文件签名去重。

### 🗂️ 模型管理
- 按供应商、来源、标识、家族、标签、量化、参数量、大小和上下文长度等条件筛选。
- 按 completion、embedding、vision、tools、thinking、decision 等能力筛选。
- 查看模型规格、变体与加载状态，支持刷新模型详情、表格排序和字段显隐。

### 🏪 供应商管理
- 配置多个 LM Studio 服务，支持新增、修改、删除和连通性测试。
- 刷新服务模型清单，查看各服务的模型统计。
- 支持可选 API Token 鉴权。

### ⚙️ 系统配置
- 配置显示单位、能力筛选逻辑和字段显隐等偏好。
- 使用 IndexedDB 保存本地数据，支持 JSON 导出与导入，便于备份和迁移。

> 导入会覆盖现有数据。LM Studio 无对应字段的签名、修改时间和 latest 统计不适用；批量扩展查询入口已禁用。

## 🔧 技术栈

| 类别 | 技术 |
| --- | --- |
| 前端 | HTML5 + CSS3 + 原生 JavaScript |
| 图表 | Chart.js + chartjs-plugin-datalabels |
| 存储 | IndexedDB + localStorage |
| API | LM Studio REST API v1（目标版本 0.4.0+） |

无需安装依赖或执行构建，浏览器直接请求 LM Studio 服务。

## 📂 项目结构

```text
lmstudio_models/
├── src/
│   ├── index.html
│   ├── app.js
│   └── style.css
├── docs/references/LMSTUDIO-MAPPING.md
├── LICENSE
└── README.MD
```

## 📡 LM Studio API 参考

| 端点 | 用途 |
| --- | --- |
| `GET /api/v1/models` | 拉取模型清单与元信息，包括规格、能力、变体和加载状态；用于模型详情刷新及连通性测试 |
| `GET /` | 探测服务根地址的连通性，不用于读取模型数据 |
| `GET /api/v0/models` | 旧版 REST API 模型列表端点，本项目仅用于连通性测试 |
| `GET /v1/models` | OpenAI 兼容模型列表端点，本项目仅用于连通性测试 |

> 连通性测试按 `/` → `/api/v1/models` → `/api/v0/models` → `/v1/models` 的顺序尝试，判定可达后停止；模型数据始终通过 `/api/v1/models` 获取，不会自动降级到其他接口。测试通过仅表示地址可达，不保证模型接口可正常读取。

配置 Token 后，请求携带 `Authorization: Bearer <token>`。当前未接入聊天推理、模型加载、卸载或下载接口。

详见 [LM Studio 官方 API 文档](https://lmstudio.ai/docs/developer/rest)及本项目的[字段映射说明](docs/references/LMSTUDIO-MAPPING.md)。

## 📝 License

[MIT License](LICENSE) © 2026 LM Studio Models Manager contributors
