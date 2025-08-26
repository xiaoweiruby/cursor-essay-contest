# 🎯 首届 Cursor 中文社区征文大赛官网

> **为你把聚光灯打开，你的下一个项目，值一个舞台**

一个基于 React + TypeScript + Vite 构建的现代化比赛官网，采用黑白极简设计风格，为开发者提供展示才华的舞台。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8.3-blue.svg)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-18.3.1-blue.svg)](https://reactjs.org/)
[![Vite](https://img.shields.io/badge/Vite-6.3.5-646CFF.svg)](https://vitejs.dev/)

## 📖 项目简介

本项目是首届 Cursor 中文社区征文大赛的官方网站，由 Cursor 中文社区联合阿里云数据库共同举办。网站采用"聚光灯"主题设计，旨在为优秀的开发者项目提供展示平台，帮助创作者从幕后走向台前。

### 🎪 比赛亮点

- **🏆 丰厚奖励**：总价值超过3万元的现金奖励和精美实物奖品
- **👨‍🏫 专家评审**：技术专家团队深度验证，确保公平公正的评选标准
- **🎤 直通云栖**：特别奖获得者直通杭州云栖大会，包办门票与差旅
- **📚 官方收录**：获奖作品收录进官方《Cursor × Supabase Handbook》
- **🌟 展示平台**：为优秀项目提供专业展示舞台，让创意被更多人看到

## 🛠️ 技术栈

### 核心框架
- **React 18.3.1** - 现代化前端框架
- **TypeScript 5.8.3** - 类型安全的 JavaScript 超集
- **Vite 6.3.5** - 快速的前端构建工具

### UI 与样式
- **Tailwind CSS 3.4.17** - 原子化 CSS 框架
- **Framer Motion 12.23.12** - 强大的动画库
- **Lucide React 0.511.0** - 精美的图标库

### 路由与状态管理
- **React Router DOM 7.3.0** - 客户端路由
- **Zustand 5.0.3** - 轻量级状态管理

### 工具库
- **clsx 2.1.1** - 条件类名工具
- **tailwind-merge 3.0.2** - Tailwind 类名合并工具

### 开发工具
- **ESLint** - 代码质量检查
- **PostCSS** - CSS 后处理器
- **TypeScript ESLint** - TypeScript 代码规范

## 🏗️ 项目结构

```
cursor-china-web-main/
├── public/                    # 静态资源
│   ├── logo/                 # Logo 图片
│   ├── *.png                 # 评委头像等图片
│   └── *.jpg                 # 其他图片资源
├── src/
│   ├── components/           # 组件库
│   │   ├── common/          # 通用组件
│   │   │   ├── Header.tsx   # 页面头部
│   │   │   └── SpotlightEffect.tsx  # 聚光灯效果
│   │   ├── details/         # 详情页组件
│   │   ├── home/            # 首页组件
│   │   ├── layout/          # 布局组件
│   │   │   ├── Layout.tsx   # 主布局
│   │   │   ├── Navigation.tsx  # 导航栏
│   │   │   └── Footer.tsx   # 页脚
│   │   ├── sections/        # 页面区域组件
│   │   │   ├── HeroSection.tsx     # 英雄区域
│   │   │   ├── IntroSection.tsx    # 介绍区域
│   │   │   ├── RewardsSection.tsx  # 奖励区域
│   │   │   ├── ProcessSection.tsx  # 流程区域
│   │   │   ├── ScheduleSection.tsx # 时间安排
│   │   │   ├── RulesSection.tsx    # 规则说明
│   │   │   └── CTASection.tsx      # 行动号召
│   │   └── ui/              # UI 基础组件
│   │       ├── Button.tsx   # 按钮组件
│   │       ├── Input.tsx    # 输入框组件
│   │       ├── Textarea.tsx # 文本域组件
│   │       └── FileUpload.tsx  # 文件上传组件
│   ├── pages/               # 页面组件
│   │   ├── Home.tsx         # 首页
│   │   ├── Submit.tsx       # 作品提交页
│   │   ├── Success.tsx      # 提交成功页
│   │   └── NotFound.tsx     # 404页面
│   ├── hooks/               # 自定义 Hooks
│   │   └── useTheme.ts      # 主题管理
│   ├── lib/                 # 工具函数
│   │   └── utils.ts         # 通用工具函数
│   ├── App.tsx              # 应用根组件
│   ├── main.tsx             # 应用入口
│   └── index.css            # 全局样式
├── .trae/                   # Trae AI 文档
│   └── documents/           # 项目文档
├── package.json             # 项目配置
├── vite.config.ts           # Vite 配置
├── tailwind.config.js       # Tailwind 配置
├── tsconfig.json            # TypeScript 配置
├── vercel.json              # Vercel 部署配置
└── 比赛文档.md               # 比赛详细文档
```

## ✨ 功能特性

### 🎨 设计特色
- **黑白极简风格**：采用黑白色调，体现极简、现代、科技感
- **聚光灯主题**：贯穿整站的聚光灯视觉效果，突出"舞台"概念
- **响应式设计**：完美适配桌面端和移动端
- **流畅动画**：基于 Framer Motion 的精美过渡动画

### 📱 页面功能

#### 🏠 首页 (Home)
- **英雄区域**：聚光灯开场效果，主标题展示
- **比赛介绍**：详细的比赛背景和价值说明
- **奖励展示**：分级奖励体系，包含特别奖、一等奖、二等奖等
- **参赛流程**：三步参赛指南
- **时间安排**：关键时间节点展示
- **规则说明**：参赛规则和要求
- **合作伙伴**：主办方和赞助方展示

#### 📝 作品提交页 (Submit)
- **表单验证**：完整的前端表单验证
- **文件上传**：支持多文件上传功能
- **分类选择**：作品类别选择
- **团队信息**：支持个人和团队参赛
- **实时反馈**：表单状态实时提示

#### ✅ 提交成功页 (Success)
- **成功确认**：提交成功状态展示
- **后续指引**：下一步操作说明

#### 🔍 404页面 (NotFound)
- **友好提示**：自定义404错误页面
- **导航引导**：返回首页引导

### 🎯 核心组件

#### 🌟 聚光灯效果 (SpotlightEffect)
- 动态聚光灯动画
- 可配置的光晕效果
- 响应式适配

#### 🏆 奖励展示 (RewardsSection)
- 分级奖励卡片
- 评委团队展示
- 奖品详情说明

#### 📋 表单组件
- **Button**：多种样式的按钮组件
- **Input**：带验证的输入框
- **Textarea**：多行文本输入
- **FileUpload**：拖拽上传文件组件

## 🚀 快速开始

### 📋 环境要求

- **Node.js**: >= 18.0.0
- **npm**: >= 8.0.0 或 **pnpm**: >= 7.0.0

### 📦 安装依赖

```bash
# 克隆项目
git clone https://github.com/cursor-china/contest-website.git
cd contest-website

# 使用 npm
npm install

# 或使用 pnpm (推荐)
pnpm install
```

### 🏃‍♂️ 启动开发服务器

```bash
# 使用 npm
npm run dev

# 或使用 pnpm
pnpm dev
```

访问 [http://localhost:5174](http://localhost:5174) 查看网站

### 🔧 可用脚本

```bash
# 开发服务器
npm run dev

# 构建生产版本
npm run build

# 预览生产构建
npm run preview

# 代码检查
npm run lint

# 类型检查
npm run check
```

## 🏗️ 构建部署

### 📦 构建生产版本

```bash
npm run build
```

构建文件将生成在 `dist/` 目录中。

### 🚀 部署到 Vercel

项目已配置 Vercel 部署，包含：
- `vercel.json` 配置文件
- SPA 路由重写规则
- 自动部署工作流

直接连接 GitHub 仓库即可自动部署。

### 🌐 其他部署平台

项目支持部署到任何静态网站托管平台：
- **Netlify**
- **GitHub Pages**
- **阿里云 OSS**
- **腾讯云 COS**

## 🎨 设计系统

### 🎨 色彩规范

```css
/* 主色调 */
--color-black: #000000;     /* 主背景色 */
--color-white: #FFFFFF;     /* 主文字色 */
--color-gray: #666666;      /* 辅助文字色 */
--color-gray-dark: #2A2A2A; /* 深灰背景 */

/* 阿里橙色系 (重点元素) */
--color-orange: #FF6A00;    /* 阿里橙主色 */
--color-orange-light: #FF8533; /* 阿里橙浅色 */
--color-orange-dark: #E55A00;  /* 阿里橙深色 */
```

### 📝 字体规范

```css
/* 主字体 */
font-family: 'Helvetica Neue', 'Arial', sans-serif;

/* 代码字体 */
font-family: 'Consolas', 'Monaco', monospace;

/* 字号规范 */
--text-xs: 12px;    /* 小字 */
--text-sm: 14px;    /* 正文小 */
--text-base: 16px;  /* 正文 */
--text-lg: 18px;    /* 正文大 */
--text-xl: 20px;    /* 小标题 */
--text-2xl: 24px;   /* 标题 */
--text-3xl: 30px;   /* 大标题 */
--text-4xl: 36px;   /* 主标题 */
```

### 🎭 动画规范

```css
/* 过渡时间 */
--duration-fast: 0.2s;     /* 快速过渡 */
--duration-normal: 0.3s;   /* 正常过渡 */
--duration-slow: 0.5s;     /* 慢速过渡 */

/* 缓动函数 */
--ease-in-out: cubic-bezier(0.4, 0, 0.2, 1);
--ease-out: cubic-bezier(0, 0, 0.2, 1);
```

## 🔧 开发指南

### 📁 组件开发规范

1. **组件命名**：使用 PascalCase，如 `HeroSection.tsx`
2. **Props 接口**：定义清晰的 TypeScript 接口
3. **函数注释**：每个组件添加 JSDoc 注释
4. **样式规范**：使用 Tailwind CSS 类名

```typescript
interface ComponentProps {
  className?: string
  children?: React.ReactNode
}

/**
 * 组件描述
 * @param props - 组件属性
 * @returns JSX 元素
 */
const Component: React.FC<ComponentProps> = ({ className, children }) => {
  return (
    <div className={`base-styles ${className}`}>
      {children}
    </div>
  )
}
```

### 🎨 样式开发规范

1. **优先使用 Tailwind**：避免自定义 CSS
2. **响应式设计**：使用 `sm:` `md:` `lg:` `xl:` 前缀
3. **暗色主题**：默认黑色背景，白色文字
4. **动画效果**：使用 Framer Motion

### 🔍 代码质量

- **ESLint**：代码规范检查
- **TypeScript**：类型安全保证
- **Prettier**：代码格式化（建议配置）

## 📚 相关文档

- [比赛详细文档](./比赛文档.md) - 完整的比赛设计稿和规则
- [技术架构文档](./.trae/documents/技术架构文档.md) - 技术实现细节
- [产品需求文档](./.trae/documents/产品需求文档.md) - 产品功能需求

## 🤝 贡献指南

1. **Fork** 本仓库
2. **创建** 功能分支 (`git checkout -b feature/amazing-feature`)
3. **提交** 更改 (`git commit -m 'feat: add amazing feature'`)
4. **推送** 到分支 (`git push origin feature/amazing-feature`)
5. **创建** Pull Request

### 📝 提交规范

遵循 [Conventional Commits](https://www.conventionalcommits.org/) 规范：

- `feat`: 新功能
- `fix`: 修复问题
- `docs`: 文档更新
- `style`: 代码格式（不影响功能）
- `refactor`: 重构
- `test`: 测试相关
- `chore`: 构建过程或辅助工具的变动

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情。

## 🙏 致谢

- **Cursor 中文社区** - 主办方
- **阿里云数据库** - 赞助方
- **所有贡献者** - 感谢每一位参与者的贡献

## 📞 联系我们

- **官方网站**: [Cursor 中文社区](https://cursor-china.com)
- **技术支持**: [GitHub Issues](https://github.com/cursor-china/contest-website/issues)
- **社区交流**: 加入 Cursor 中文圈

## 📈 项目状态

- ✅ 基础框架搭建完成
- ✅ 响应式设计实现
- ✅ 聚光灯动画效果
- ✅ 表单提交功能
- ✅ 移动端适配
- 🔄 持续优化中...

---

**🎯 让我们一起，为优秀的项目把聚光灯打开！**

> 你的下一个项目，值一个舞台。我们，在聚光灯下等你。
