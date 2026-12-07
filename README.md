https://johnnylin707.github.io/CSIS-3380-Final-Project-Chinese/

# RecipeBox 中文说明

RecipeBox 是为 CSIS 3380 Final Project 制作的一个小型全栈食谱管理器，收录了 20 道波斯菜、中国菜和日本菜。应用界面、菜谱数据和代码仍然全部使用英文；本文件是额外提供的中文说明文档。

## 技术栈

- 前端：React，使用函数组件、hooks 和 React Router
- 后端：Express REST API
- 数据库：MongoDB + Mongoose
- 构建工具：Vite

## 功能

- 响应式卡片列表浏览全部食谱
- 按任意 tag 筛选，包括菜系和类别标签
- 详情页展示完整材料清单和分步做法
- 新增、编辑、删除食谱
- Pantry Match：输入手头已有的食材，按匹配度排序食谱

## Interesting Feature

Pantry Match 是本项目的 Interesting Feature，它不是普通 CRUD。用户输入用逗号分隔的食材列表，后端会先做文本归一化，再把输入与每道菜的 `ingredients` 数组逐项比较，只返回至少命中一项的食谱。返回结果包含：命中的食材、缺少的食材、命中数量和覆盖率百分比。

该功能已写入本文档，并在以下文件中实现：

- `server/routes/recipes.js`
- `client/src/components/PantryMatcher.jsx`

## 项目结构

```text
recipebox/
|-- client/
|   |-- src/
|   |   |-- api/
|   |   |-- components/
|   |   |-- pages/
|   |   |-- App.jsx
|   |   |-- main.jsx
|   |   `-- styles.css
|   |-- index.html
|   |-- package.json
|   `-- vite.config.js
`-- server/
    |-- models/
    |-- routes/
    |-- scripts/
    |-- .env.example
    |-- index.js
    `-- package.json
```

## 运行步骤

### 1. 启动 MongoDB

确认 MongoDB 正在本机 27017 端口运行，或者把 `MONGODB_URI` 设成你自己的连接字符串。

### 2. 配置后端

```bash
cd server
cp .env.example .env
npm install
npm run seed
npm run dev
```

API 地址：`http://localhost:5001`

> 说明：项目原本使用 5000 端口，但 macOS 的 AirPlay Receiver 占用了 5000，因此统一改为 5001。

### 3. 配置前端

另开一个终端：

```bash
cd client
npm install
npm run dev
```

React 应用地址：`http://localhost:5173`。Vite 会把 `/api` 请求代理到 Express 服务器。

### 4. 可选：生产构建

```bash
cd client
npm run build
cd ../server
npm start
```

此时 Express 会从 `client/dist` 提供构建后的前端，端口为 5001。

## API 路由

| 方法 | 路由 | 用途 |
| --- | --- | --- |
| GET | `/api/recipes` | 读取全部食谱，可用 `?tag=Persian` 按标签筛选 |
| GET | `/api/recipes/:id` | 读取单道食谱 |
| POST | `/api/recipes` | 新增食谱 |
| PUT | `/api/recipes/:id` | 更新食谱 |
| DELETE | `/api/recipes/:id` | 删除食谱 |
| POST | `/api/recipes/match` | 执行 Pantry Match |

## 数据模型

```js
{
  title: String,
  ingredients: [String],
  steps: [String],
  tags: [String]
}
```

## 食谱内容

种子脚本会创建 20 道菜：

- 波斯菜 7 道
- 中国菜 7 道
- 日本菜 6 道

项目刻意保持小而完整：没有图片上传、登录、支付、实时功能或复杂样式库。

## 答辩提示

现场演示时要准备做小改动，例如增加一个 tag、修改一个步骤，或换一个筛选条件。重点是能解释清楚：React state → API 请求 → MongoDB → UI 更新 这条完整数据流。
