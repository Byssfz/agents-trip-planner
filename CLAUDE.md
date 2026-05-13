# CLAUDE.md

本文件为 Claude Code (claude.ai/code) 在此仓库中工作时提供指导。

## 项目概述

基于 HelloAgents 框架构建的 AI 智能旅行规划助手。采用多智能体架构，由专门的智能体（景点搜索、天气查询、酒店推荐、行程规划）通过 MCP 协议协作，生成详细的旅行行程。集成高德地图提供 POI 搜索、路线规划和天气查询功能。

## 开发命令

### 后端 (Python 3.10+)

```bash
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env      # 然后填入 API 密钥
uvicorn app.api.main:app --reload --host 0.0.0.0 --port 8000
```

也可以直接运行 `python run.py`，效果相同。

### 前端 (Node.js 16+)

```bash
cd frontend
npm install
cp .env.example .env      # 然后填入高德地图 Web 端密钥
npm run dev                # 开发服务器 http://localhost:5173
npm run build              # 类型检查 + 生产构建
```

### 环境变量

**后端 `.env`**：必须配置 `AMAP_API_KEY`，需要 `LLM_API_KEY` 或 `OPENAI_API_KEY`（驱动 Agent LLM），`UNSPLASH_ACCESS_KEY`（可选，用于景点图片）。LLM 配置使用 `LLM_MODEL_ID`、`LLM_BASE_URL`、`LLM_API_KEY` 环境变量（HelloAgents 约定）。

**前端 `.env`**：`VITE_API_BASE_URL`（默认 `http://localhost:8000`）、`VITE_AMAP_WEB_KEY`、`VITE_AMAP_WEB_JS_KEY`。

## 架构

### 多智能体流水线

`MultiAgentTripPlanner`（backend/app/agents/trip_planner_agent.py）编排一个 4 步顺序流水线：

1. **景点搜索智能体** — 通过高德地图 MCP 搜索 POI（`maps_text_search`）
2. **天气查询智能体** — 通过高德地图 MCP 查询天气（`maps_weather`）
3. **酒店推荐智能体** — 通过高德地图 MCP 搜索酒店（`maps_text_search`）
4. **行程规划智能体** — 整合所有结果生成结构化 JSON 行程（无需工具）

每个智能体是 HelloAgents 的 `SimpleAgent`，共享同一个 `MCPTool` 实例，通过 `uvx` 连接 `amap-mcp-server`。MCP 工具只创建一次，挂载到多个智能体上。

### 后端结构

- **agents/** — `MultiAgentTripPlanner` 类，通过 `get_trip_planner_agent()` 单例访问
- **api/routes/** — FastAPI 路由：`trip`（POST /api/trip/plan）、`map`（POI/天气/路线端点）、`poi`（详情/图片端点）
- **services/** — `AmapService`（MCP 工具封装，用于直接 API 调用）、`UnsplashService`（图片搜索）、`LLMService`（单例 `HelloAgentsLLM`）
- **models/schemas.py** — 所有请求/响应类型的 Pydantic v2 模型
- **config.py** — 基于 `pydantic-settings` 的配置管理，加载 `.env` 并可选加载 HelloAgents 根目录 `.env`

所有服务采用单例模式，通过模块级全局变量和 `get_*()` 访问函数实现。

### 前端结构

Vue 3 + TypeScript + Vite + Ant Design Vue。两个视图：`Home.vue`（表单输入）、`Result.vue`（行程展示）。API 调用通过 `src/services/api.ts`（Axios，2 分钟超时）。Vite 开发服务器将 `/api` 代理到后端。`src/types/index.ts` 中的 TypeScript 类型与后端 Pydantic 模型一一对应。

## 主要 API 端点

- `POST /api/trip/plan` — 主端点；接收 TripRequest，返回 TripPlanResponse
- `GET /api/map/poi` — POI 搜索（keywords, city）
- `GET /api/map/weather` — 天气查询（city）
- `POST /api/map/route` — 路线规划（起点、终点、类型）
- `GET /api/poi/detail/{poi_id}` — POI 详情（含图片）
- `GET /api/poi/photo?name=` — 根据景点名称获取 Unsplash 图片
- `GET /health`、`GET /api/trip/health`、`GET /api/map/health` — 健康检查

后端运行后可在 `http://localhost:8000/docs` 查看 API 文档。

## 注意事项

- 高德地图 MCP 服务器通过 `uvx amap-mcp-server` 启动，需确保 `uvx` 在 PATH 中可用
- `amap_service.py` 中有若干 `TODO` 标记，MCP 工具响应解析尚未完成（当前返回空列表/空字典）
- 智能体提示词使用自定义的 `[TOOL_CALL:tool_name:key=value,key=value]` 语法调用工具
- 行程规划智能体的备用方案（`_create_fallback_plan`）会生成硬编码北京坐标的占位数据
