# AI学习教育系统 - 小白项目说明文档

## 1️⃣ 关于项目
项目地址：https://github.com/fgwh-hue/ai-education
这是一个**AI学习教育系统**，简单来说就是一个专门用于学习的网站，它可以根据不同用户角色（学生、教师、管理员）提供不同的功能。

**项目基于https://github.com/soybeanjs/soybean-admin项目进行扩展**：
### 🎓 学生端功能
- 个人信息 ： src/views/student/dashboard/ - 包含个人信息、综合得分、学习推荐、能力评估、我的课程、最近考试、待办事项等个性化功能
- AI助教 ： src/views/student/ai-tutor/ - DeepSeek AI对话，支持流式响应、多轮对话
- 学习进度 ： src/views/student/learning-progress/ - 学习进度可视化
- 学习工具 ： src/views/student/tools/ - AI工具推荐（ChatGPT、Gemini、Claude等）
### 👨‍🏫 教师端功能
- 教师仪表板 ： src/views/teacher/dashboard/ - 教学数据展示
- 课程管理 ： src/views/teacher/course/ - 课程CRUD
- 作业管理 ： src/views/teacher/assignment/ - 作业发布与批改
- 学生管理 ： src/views/teacher/student/ - 学生情况跟踪
- 数据分析 ： src/views/teacher/analytics/ - 多维度教学分析
### 🔧 管理端增强
- ui组件库 ： Naive UI - 提供光标流动元素
- 权限管理 ： src/views/manage/permission/ - 角色、权限、菜单等管理
- 菜单管理 ： src/views/manage/menu/ - 菜单CRUD
- 学生管理 ： src/views/manage/student/ - 分页查询、CRUD
- 教师管理 ： src/views/manage/teacher/ - 分页查询、CRUD
- 用户行为分析 ： src/views/manage/user-behavior/ - 行为统计
- 系统监控 ： src/views/manage/system-monitor/ - 系统运行状态监控
### ⚙️ 后端新增模块
- 学生模块 ： backend/src/modules/student/
- 教师模块 ： backend/src/modules/teacher/
- 课程模块 ： backend/src/modules/course/
- 成绩模块 ： backend/src/modules/score/
- 班级模块 ： backend/src/modules/class/
- 公告模块 ： backend/src/modules/announcement/
- 操作日志 ： backend/src/modules/operation-log/
- 文件管理 ： backend/src/modules/file/
### 🤖 AI技术集成
- DeepSeek AI ： src/service-alova/api/ai.ts - 流式响应、多轮对话、历史记录

**项目亮点**：PROJECT_HIGHLIGHTS.md文档

## 2️⃣ 项目使用了哪些技术

### 前端核心技术

| 技术 | 是什么 | 做什么用 |
|------|--------|----------|
| **Vue 3** | 一个流行的前端框架 | 用于构建网站的界面和交互功能，采用 Composition API |
| **TypeScript** | JavaScript的加强版 | 让代码更安全，减少错误，提供完整的类型检查 |
| **Vite** | 一个现代的前端构建工具 | 用于快速搭建和运行项目，秒级冷启动 |
| **Naive UI** | 一个UI组件库 | 提供现成的按钮、表单、菜单等界面元素 |
| **UnoCSS** | 一个CSS框架 | 用于美化网站的样式，原子化CSS引擎 |
| **Pinia** | 状态管理工具 | 用于管理网站的数据和状态 |
| **Alova** | 请求库 | 用于管理前端请求，支持请求拦截和缓存 |
| **@elegant-router/vue** | 路由解决方案 | 自动生成路由和类型定义 |

### 前端辅助技术

| 技术 | 作用 |
|------|------|
| **pnpm** | 用于安装和管理项目的依赖包 |
| **ECharts** | 用于制作各种图表，比如学习进度图、数据分析图 |
| **Vue Router** | 用于管理网站的页面跳转 |
| **vue-i18n** | 用于实现网站的多语言支持（中文/英文） |
| **Pro Naive UI** | 基于Naive UI的高级组件封装 |
| **Tailwind Merge** | 智能的Tailwind CSS类名合并工具 |

### 后端核心技术

| 技术 | 是什么 | 做什么用 |
|------|--------|----------|
| **NestJS** | Node.js企业级框架 | 用于构建高效、可靠的后端API服务 |
| **Prisma** | ORM框架 | 用于数据库操作，支持类型安全的查询 |
| **PostgreSQL** | 关系型数据库 | 用于存储系统数据 |
| **JWT + Passport** | 认证方案 | 用于用户身份验证和授权 |
| **class-validator** | 验证框架 | 用于请求参数的验证和转换 |
| **Swagger/OpenAPI** | API文档 | 自动生成API文档 |

## 3️⃣ 项目亮点

### 前后端分离架构
- **前端**：基于 Vue 3 + TypeScript + Vite 构建，采用 Composition API 实现现代化的代码组织
- **后端**：基于 NestJS 构建，模块化设计，清晰的职责划分
- **数据库**：采用 PostgreSQL + Prisma ORM，提供类型安全的数据库操作

### 完整的角色权限管理
- **三种角色**：学生、教师、管理员，每种角色有独立的仪表板和功能模块
- **JWT认证**：安全的Token认证机制，支持Token刷新
- **路由守卫**：基于角色的动态路由和页面级别权限控制

### AI功能深度集成
- **DeepSeek AI助教**：集成DeepSeek API，提供智能对话和学习辅助功能
- **流式响应**：支持实时流式AI回复，提升用户体验
- **多轮对话**：具备完整的对话历史记录和上下文理解能力

### 现代化UI/UX设计
- **渐变色彩**：采用现代化的渐变色彩方案，提升视觉吸引力
- **响应式布局**：完美适配桌面、平板和移动设备
- **深色模式**：支持明暗主题切换，保护用户视力
- **流畅动画**：流畅的过渡动画和交互反馈

### 数据可视化
- **多图表支持**：集成 ECharts、VChart、AntV G2 等多种图表库
- **数据看板**：为教师提供直观的数据展示和分析功能
- **学习进度追踪**：可视化的学习进度展示

## 4️⃣ AI测试技术落地使用情况

### DeepSeek AI助教功能
项目集成了DeepSeek AI，为学生提供智能学习辅助：

- **智能对话**：学生可以与AI助教进行实时对话，获取学习帮助
- **流式响应**：使用 ReadableStream 实现实时流式输出，无需等待完整响应
- **上下文记忆**：支持多轮对话，保持对话上下文连贯性
- **历史记录**：聊天记录本地持久化存储，方便学生回顾学习内容

### AI工具推荐
项目还集成了多种主流AI工具，为学生推荐：

- **AI对话工具**：ChatGPT、Gemini、Claude、Kimi等
- **AI编程工具**：GitHub Copilot、Cursor、Devin等
- **AI搜索工具**：Perplexity AI、Phind等

### 技术实现
```typescript
// DeepSeek API调用示例
export function fetchDeepSeekCompletion(history: ChatMessage[]) {
  return deepSeekAlova.Post<Response>('/chat/completions', {
    model: 'deepseek-chat',
    messages: history.map(msg => ({ role: msg.role, content: msg.content })),
    stream: true
  });
}
```

## 5️⃣ 项目目录结构说明

### 前端目录结构

```
fgwh-web-master/
├── src/                        # 前端主要代码目录
│   ├── assets/                 # 静态资源（图片、SVG图标等）
│   ├── components/             # 可复用的界面组件
│   ├── hooks/                  # 组合式函数（Vue Composables）
│   │   ├── business/          # 业务相关的hooks
│   │   └── common/            # 通用hooks（如表格分页）
│   ├── layouts/               # 网站的布局模板
│   ├── locales/               # 多语言配置文件
│   ├── router/                # 页面路由配置
│   ├── service/               # 与后端通信的服务
│   │   ├── api/              # API接口定义
│   │   └── request/          # 请求封装
│   ├── service-alova/         # Alova请求相关
│   │   ├── api/              # AI相关API
│   │   └── mocks/            # Mock数据
│   ├── store/                 # Pinia状态管理
│   ├── styles/                # 全局样式
│   ├── utils/                 # 工具函数
│   ├── views/                 # 网站的各个页面
│   │   ├── admin/            # 管理员页面
│   │   ├── manage/           # 管理功能页面（学生/教师/用户管理）
│   │   ├── plugin/           # 插件页面
│   │   ├── student/          # 学生页面
│   │   └── teacher/          # 教师页面
│   ├── App.vue               # 应用的根组件
│   └── main.ts               # 应用的入口文件
├── packages/                   # 公共包
│   └── hooks/                # 共享的hooks
├── backend/                   # 后端代码目录
│   ├── prisma/               # Prisma Schema
│   └── src/                  # 后端源代码
│       ├── common/          # 公共模块（Filters, Guards, Interceptors）
│       ├── config/          # 配置模块
│       ├── database/       # 数据库模块
│       └── modules/        # 业务模块
│           ├── auth/       # 认证模块
│           ├── user/       # 用户模块
│           ├── student/    # 学生模块
│           ├── teacher/    # 教师模块
│           ├── course/     # 课程模块
│           ├── score/      # 成绩模块
│           └── class/      # 班级模块
└── package.json
```

### 关键目录详解

- **src/views/**：存放网站的所有页面，比如学生页、教师页、AI助教页、管理页等
- **src/components/**：存放可复用的界面元素，比如按钮、菜单、表格等
- **src/hooks/**：存放组合式函数，如分页、表格、表单等通用功能
- **src/router/**：管理页面之间的跳转，比如从登录页跳转到首页
- **src/layouts/**：定义网站的整体布局，比如顶部导航栏、左侧菜单等
- **src/service/**：处理与后端服务器的通信，获取和发送数据
- **backend/src/modules/**：后端业务模块，按功能划分

## 6️⃣ 项目运行流程

### 前端运行流程

当你打开这个网站时，发生了以下过程：

1. **加载入口文件**：浏览器首先加载 `src/main.ts` 文件，这是整个应用的入口
2. **初始化应用**：创建Vue实例，设置路由、状态管理等
3. **加载布局**：根据当前页面选择合适的布局模板
4. **渲染页面**：加载并渲染当前URL对应的页面内容
5. **获取数据**：如果页面需要数据，会通过 `service` 模块从后端获取
6. **用户交互**：用户可以与页面交互，触发各种功能

### 后端请求流程

1. **接收请求**：后端通过路由接收前端请求
2. **参数验证**：使用 class-validator 对请求参数进行验证
3. **业务处理**：通过 Service 层处理业务逻辑
4. **数据库操作**：通过 Repository 层进行数据库操作
5. **响应拦截**：通过 Interceptor 统一处理响应格式
6. **返回结果**：返回统一格式的响应数据

## 7️⃣ 如何在本地部署并运行

### 准备工作

在开始之前，你需要安装以下软件：

1. **Node.js**：用于运行JavaScript代码，下载地址：https://nodejs.org/（选择LTS版本）
2. **VS Code**：用于查看和编辑代码，下载地址：https://code.visualstudio.com/
3. **PostgreSQL**：数据库，下载地址：https://www.postgresql.org/

### 详细步骤

#### 第一步：安装依赖

打开命令行工具（Windows系统使用PowerShell或CMD），执行以下命令：

```cmd
# 进入项目目录
cd d:/fgwh-web-master

# 安装前端依赖
pnpm install

# 进入后端目录
cd backend

# 安装后端依赖
npm install
```

#### 第二步：配置环境变量

```cmd
# 在 frontend 目录创建 .env 文件（如果不存在）
# 复制 .env.example 为 .env

# 在 backend 目录创建 .env 文件
cp .env.example .env
```

修改 `backend/.env` 文件中的数据库连接信息：

```env
DATABASE_URL=postgresql://postgres:password@localhost:5432/ai_web
JWT_SECRET=your-super-secret-key
```

#### 第三步：初始化数据库

```cmd
cd backend

# 生成 Prisma Client
npm run prisma:generate

# 运行数据库迁移
npm run prisma:migrate

# 或者直接同步数据库结构（开发环境）
npm run prisma:push

# 初始化种子数据
npm run db:seed
```

#### 第四步：启动开发服务器

```cmd
# 终端1：启动后端服务
cd backend
npm run start:dev

# 终端2：启动前端服务
cd ..
pnpm dev
```

#### 第五步：访问网站

命令执行成功后，你会看到类似这样的输出：

**后端**：
```
[Nest] 12345 - /2024/1/1 09:00:00     LOG [NestApplication] Nest application successfully started
[Nest] 12345 - /2024/1/1 09:00:00     LOG [NestApplication] running on http://localhost:3001
```

**前端**：
```
  VITE v7.0.0  ready in 500 ms
  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
```

打开浏览器访问：
- 前端：http://localhost:5173/
- 后端API：http://localhost:3001
- API文档：http://localhost:3001/api/docs

### 常见错误及解决方法

1. **错误**：`pnpm command not found`
   **解决方法**：先安装pnpm：`npm install -g pnpm`

2. **错误**：安装依赖时网络超时
   **解决方法**：检查网络连接，或使用国内镜像：`pnpm config set registry https://registry.npmmirror.com`

3. **错误**：启动服务器时端口被占用
   **解决方法**：使用其他端口或终止占用端口的进程

4. **错误**：数据库连接失败
   **解决方法**：检查PostgreSQL是否启动，以及DATABASE_URL配置是否正确

## 8️⃣ 项目中最重要的文件讲解

### 前端核心文件

#### 1. `src/main.ts` - 应用的入口文件

**作用**：这是项目的「大脑」，负责初始化整个应用。

**主要功能**：
- 导入并配置Vue实例
- 设置路由、状态管理
- 注册全局组件和插件
- 将应用挂载到浏览器中

#### 2. `src/hooks/common/table.ts` - 分页Hook

**作用**：这是项目的「表格分页管理器」，负责处理列表数据的分页逻辑。

**主要功能**：
- 分页状态管理（当前页、每页数量）
- 分页参数持久化（sessionStorage）
- 表格数据获取和缓存
- 搜索参数管理

#### 3. `src/service/request/index.ts` - 网络请求文件

**作用**：这是项目的「通信中心」，负责与后端服务器通信。

**主要功能**：
- 统一的请求拦截，添加认证信息
- 统一的响应拦截，处理错误和异常
- 自动Token刷新机制
- 后端响应数据转换

### 后端核心文件

#### 4. `backend/src/modules/student/student.repository.ts` - 学生数据访问层

**作用**：负责学生模块的数据库操作。

**主要功能**：
- 学生CRUD操作
- 分页查询和筛选
- 数据转换和响应格式化

#### 5. `backend/src/common/guards/jwt-auth.guard.ts` - JWT认证守卫

**作用**：保护API接口，确保只有认证用户才能访问。

**主要功能**：
- Token验证
- 用户身份提取
- 权限检查

## 9️⃣ 总结：这个项目适合什么水平的人学习

这个项目适合**有一定前端基础**的人学习，特别是已经掌握了Vue 3和TypeScript的开发者。

**为什么这么说？**：
- 项目使用了现代化的前端技术栈，适合想学习最新前端技术的人
- 项目结构清晰，有完整的角色权限管理，适合学习企业级应用开发
- 项目包含了AI助教、数据分析等实用功能，适合学习实际项目的开发流程
- 项目包含前后端分离架构，适合学习全栈开发

**对于零基础的新手**：建议先学习HTML、CSS、JavaScript的基础知识，再学习Vue 3和TypeScript，然后再来学习这个项目。

## 🔟 如何进一步学习

1. **查看代码**：使用VS Code打开项目，浏览各个文件，了解代码结构
2. **运行项目**：按照第7节的步骤启动项目，在浏览器中查看效果
3. **修改代码**：尝试修改一些简单的内容，比如修改页面标题、添加一个按钮等
4. **学习文档**：查看项目中使用的各个技术的官方文档，深入学习

## 最后

这个AI学习教育系统是一个基于SoybeanAdmin开发的功能完整的Web应用，涵盖了现代前端开发的很多方面。希望这份文档能帮助你理解这个项目，祝你学习愉快！

