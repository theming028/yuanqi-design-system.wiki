# Yuanqi Design Vue Pages — 项目 Wiki

> 源启设计 Vue 组件库的独立静态交互展示包完整文档  
> **文档版本**：v2.0（合并版） · **最后更新**：2026-05-18

---

## 目录

- [1. 项目概述](#1-项目概述)
- [2. 技术架构](#2-技术架构)
- [3. 目录结构](#3-目录结构)
- [4. 快速开始](#4-快速开始)
- [5. 核心设计原则](#5-核心设计原则)
- [6. 资源加载机制](#6-资源加载机制)
- [7. 构建与部署](#7-构建与部署)
- [8. 与源项目的关系](#8-与源项目的关系)
- [9. 开发规范](#9-开发规范)
- [10. 运维手册](#10-运维手册)
- [11. 已知限制](#11-已知限制)
- [12. 常见问题（FAQ）](#12-常见问题 faq)
- [13. 参考资料](#13-参考资料)
- [附录 A：文件清单](#附录 a 文件清单)

---

## 1. 项目概述

### 1.1 基本信息

| 项目 | 说明 |
|------|------|
| **项目名称** | yuanqi-design-vue-pages |
| **中文名称** | 源启设计 Vue 组件库展示平台 |
| **定位** | 源启设计（Yuanqi Design）Vue 组件库的独立静态交互展示包 |
| **源项目** | yuanqi-design-vue（单体仓库 Monorepo） |
| **GitHub** | https://github.com/theming028/yuanqi-design-system |
| **产出路径** | `packages/yuanqi-vue-docs/dist/` |

### 1.2 核心特点

- **60+ Vue 3 组件**完整交互演示，涵盖表单、数据展示、导航、反馈等全品类
- **无需构建工具**，零依赖安装，开箱即用
- **支持离线访问**，所有资源内聚于单一目录
- **中英双语文档**，每个组件均提供 zh-CN / en-US 文档与示例
- **多种预览方式**，支持 HTTP 服务器、Live Server 甚至 `file://` 协议直接打开

### 1.3 组件品类覆盖

| 品类 | 组件数量 | 典型组件 |
|------|---------|---------|
| 表单组件 | 15+ | Button, Input, Select, Form, DatePicker |
| 数据展示 | 12+ | Table, List, Tree, Carousel |
| 导航组件 | 8+ | Menu, Breadcrumb, Pagination, Steps |
| 反馈组件 | 10+ | Modal, Message, Notification, Spin |
| 布局组件 | 8+ | Grid, Layout, Divider, Space |
| 其他组件 | 7+ | Icon, Typography, Avatar, Badge |

---

## 2. 技术架构

### 2.1 技术栈全景

| 层次 | 技术 | 版本 | 用途 |
|------|------|------|------|
| **框架** | Vue | 3.5.32 | 核心 UI 框架 |
| **语言** | TypeScript | 5.x | 类型安全 |
| **构建** | Vite | 8.0.4 | 打包与代码分割 |
| **UI 库** | Yuanqi Design（Arco Design 内核） | — | 组件库 |
| **状态管理** | Pinia | 3.0.4 | 全局状态 |
| **路由** | Vue Router | — | Hash 模式路由 |
| **包管理** | pnpm | 9.5.0 | Monorepo 工作区 |

### 2.2 架构图

```
┌───────────────────────────────────────────────────────┐
│                    index.html                         │
│  ┌─────────────┐  ┌─────────────┐  ┌──────────────┐  │
│  │  index.*.js  │  │ index.*.css │  │  favicon.ico │  │
│  │  (主应用)    │  │  (全局样式) │  │  (站点图标)   │  │
│  └──────┬───────┘  └─────────────┘  └──────────────┘  │
│         │                                             │
│  ┌──────▼───────┐                                     │
│  │  Vue Router  │  ← createWebHashHistory             │
│  │  (Hash 模式) │                                     │
│  └──────┬───────┘                                     │
│         │  动态 import()                               │
│  ┌──────▼─────────────────────────────────────────┐   │
│  │           按需加载的组件模块                     │   │
│  │  ┌──────────┐ ┌──────────┐ ┌───────────────┐  │   │
│  │  │  basic   │ │  README  │ │  其他演示模块  │  │   │
│  │  │ (基础演示)│ │(组件文档) │ │  (交互示例)   │  │   │
│  │  └──────────┘ └──────────┘ └───────────────┘  │   │
│  └────────────────────────────────────────────────┘   │
└───────────────────────────────────────────────────────┘
```

### 2.3 资源加载分层

| 分层 | 文件 | 大小 | 内容 |
|------|------|------|------|
| 框架层 | `vendor-vue.*.js` | 166 KB | Vue 3 运行时核心 |
| 组件库层 | `vendor-yuanqi.*.js` | 136 KB | Yuanqi Design 组件 |
| 依赖层 | `vendor-deps.*.js` | 66 KB | 第三方库 (lodash 等) |
| 业务层 | `index.*.js` | 1.2 MB | 应用逻辑 + 路由 |
| 样式层 | `index.*.css` | 1.1 MB | 全局聚合样式 |

---

## 3. 目录结构

### 3.1 完整目录树

```
yuanqi-design-vue-pages/
├── index.html              # 应用入口 HTML (23 行)
├── README.md               # 项目简要说明 (37 行)
├── WIKI.md                 # 完整文档
├── preview.sh              # 本地预览脚本 (10 行)
├── .gitignore              # Git 忽略配置 (4 行)
├── .git/                   # Git 版本控制
└── assets/                 # 静态资源目录 (1350 个文件，约 11MB)
    ├── index.2f2236a2.js       # 主应用代码 (1.2 MB)
    ├── index.fee8f671.css      # 全局样式 (1.1 MB)
    ├── vendor-vue.1f7fe4ab.js  # Vue 3 运行时 (166 KB)
    ├── vendor-yuanqi.27f606af.js # 组件库代码 (136 KB)
    ├── vendor-deps.56d1df21.js # 第三方依赖 (66 KB)
    ├── README.zh-CN.*.js       # 中文组件文档 (73 个文件)
    ├── README.en-US.*.js       # 英文组件文档 (73 个文件)
    ├── basic.*.js              # 基础演示文件 (145 个文件)
    ├── *.css                   # 组件级样式 (63 个文件)
    └── ...                     # 其他组件演示与工具模块
```

### 3.2 资源文件分类统计

| 文件命名模式 | 数量 | 说明 |
|-------------|------|------|
| `index.*.js` | ~5 | 应用入口与路由配置 |
| `index.*.css` | 1 | 全局聚合样式 |
| `vendor-vue.*.js` | 1 | Vue 3 运行时核心 |
| `vendor-yuanqi.*.js` | 1 | Yuanqi Design 组件库 |
| `vendor-deps.*.js` | 1 | 第三方依赖 (lodash 等) |
| `README.zh-CN.*.js` | 73 | 中文组件 API 文档 |
| `README.en-US.*.js` | 73 | 英文组件 API 文档 |
| `basic.*.js` | 145 | 组件基础交互演示 |
| `*.css` | 63 | 组件级独立样式 |

### 3.3 关键文件说明

#### index.html
- 入口 HTML 文件
- 配置 `modulepreload` 预加载关键资源
- 定义 `#root` 和 `#react-root` 两个挂载节点

#### preview.sh
```bash
#!/bin/bash
DIR="$(cd "$(dirname "$0")" && pwd)"
python3 -m http.server 8080 --directory "$DIR"
```

#### assets/
- 所有构建产出的静态资源
- 文件采用 `[name].[contenthash].ext` 命名
- 支持长期缓存和 CDN 分发

---

## 4. 快速开始

### 方式一：命令行预览（推荐）

使用项目自带的 Shell 脚本，基于 Python 内置 HTTP 服务器：

```bash
cd yuanqi-design-vue-pages
chmod +x preview.sh
./preview.sh
```

启动后访问 [http://localhost:8080](http://localhost:8080) 即可查看完整展示页面。

### 方式二：VS Code Live Server

1. 在 VS Code 中打开 `yuanqi-design-vue-pages` 目录
2. 安装 **Live Server** 扩展（`ritwickdey.LiveServer`）
3. 右键 `index.html` → **Open with Live Server**
4. 浏览器自动打开，支持热重载

### 方式三：直接打开 HTML

双击 `index.html` 文件，浏览器通过 `file://` 协议加载。

> **注意**：部分浏览器（尤其是 Chromium 内核）的安全策略可能限制 `file://` 协议下的 ES Module 动态导入，导致部分页面白屏。推荐使用方式一或方式二。

### 手动启动 HTTP 服务器

如果不想使用 `preview.sh`，也可以手动执行：

```bash
# Python 3
python3 -m http.server 8080

# Node.js（需先安装 serve）
npx serve -s . -l 8080

# PHP
php -S localhost:8080
```

---

## 5. 核心设计原则

### 5.1 相对路径加载

**设计决策**：Vite 构建配置中设置 `base: './'`

```ts
// vite.site.prod.ts
export default defineConfig({
  base: './',  // 关键：使资源以相对路径加载
  // ...
})
```

**优势**：
- 不依赖固定域名或根路径
- 可在任意目录下运行
- 支持 `file://` 协议直接打开

### 5.2 Hash 路由模式

**设计决策**：Vue Router 使用 `createWebHashHistory`

```ts
import { createRouter, createWebHashHistory } from 'vue-router'

const router = createRouter({
  history: createWebHashHistory(),  // Hash 模式
  routes: [...]
})
```

**为什么不用 History 模式？**
- History 模式需要服务器端配置 fallback 到 `index.html`
- `file://` 协议下无服务器，History 模式路由完全失效
- Hash 模式的 URL 格式为 `index.html#/component/button`，纯客户端解析

### 5.3 ES Module 动态导入

**设计决策**：所有组件文档和演示页面均通过 `import()` 动态加载

```ts
// 路由懒加载示例
{
  path: '/button',
  component: () => import('./basic.button.js')
}
```

**优势**：
- 按需加载，减少首屏体积
- 用户访问某个组件页面时，仅下载对应的 JS/CSS 资源

### 5.4 按组件维度代码分割

**设计决策**：Vite 的 `splitVendorChunkPlugin` 将代码分为四层

| 分层 | 文件 | 内容 |
|------|------|------|
| 框架层 | `vendor-vue.*.js` | Vue 3 运行时 |
| 组件库层 | `vendor-yuanqi.*.js` | Yuanqi Design 组件 |
| 依赖层 | `vendor-deps.*.js` | 第三方库 |
| 业务层 | `index.*.js` | 应用逻辑 + 路由 |

组件演示与文档按组件名称独立分文件（如 `basic.button.js`、`README.zh-CN.button.js`），实现真正的按需加载。

### 5.5 哈希化文件命名

**设计决策**：所有产出文件采用 `[name].[contenthash].js` 命名格式

```
index.2f2236a2.js
vendor-vue.1f7fe4ab.js
basic.68089b7a.js
README.zh-CN.daae2073.js
```

**优势**：
- 内容不变则哈希不变，天然支持长期缓存
- 内容更新后哈希自动变化，无需手动清理缓存
- 适合 CDN 分发场景，最大化缓存命中率

---

## 6. 资源加载机制

### 完整加载流程

```
1. 浏览器请求 index.html
   │
2. 解析 HTML，发现：
   │  ├── <link rel="stylesheet" href="./assets/index.fee8f671.css">
   │  │   └── 加载全局样式（同步，阻塞渲染）
   │  ├── <link rel="modulepreload" href="./assets/vendor-vue.*.js">
   │  │   └── 预加载 Vue 运行时
   │  ├── <link rel="modulepreload" href="./assets/vendor-deps.*.js">
   │  │   └── 预加载第三方依赖
   │  ├── <link rel="modulepreload" href="./assets/vendor-yuanqi.*.js">
   │  │   └── 预加载组件库
   │  └── <script type="module" src="./assets/index.2f2236a2.js">
   │       └── 加载主应用代码（异步模块）
   │
3. 主应用代码执行：
   │  ├── 初始化 Vue 3 应用实例
   │  ├── 注册 Pinia 状态管理
   │  ├── 注册 Vue Router（Hash 模式）
   │  └── 挂载到 #root 节点
   │
4. 路由解析当前 Hash：
   │  └── 例如 #/button → 动态 import('./basic.button.js')
   │
5. 按需加载组件模块：
   │  ├── basic.button.js     → 按钮组件演示
   │  ├── README.zh-CN.button.js → 中文 API 文档
   │  └── button.css          → 按钮组件样式（如有）
   │
6. 渲染完成，用户可交互
```

### 关键加载优化

- **modulepreload**：对三个核心 vendor 文件使用 `<link rel="modulepreload">` 提前预加载，避免串行等待
- **代码分割**：每个组件的文档和演示独立文件，首屏不加载未访问的组件
- **CSS 提取**：全局样式提取为独立 CSS 文件，组件级样式按需加载

---

## 7. 构建与部署

### 7.1 源项目构建流程

```bash
# 1. 在源项目中构建文档站
cd yuanqi-design-vue
pnpm build:site

# 2. 构建产出位于
# packages/yuanqi-vue-docs/dist/

# 3. 将 dist/ 内容复制到本项目
cp -r packages/yuanqi-vue-docs/dist/* ../yuanqi-design-vue-pages/
```

### 7.2 关键构建配置

```ts
// 源项目 vite.site.prod.ts
export default defineConfig({
  base: './',
  build: {
    outDir: 'dist',
    rollupOptions: {
      output: {
        manualChunks: {
          'vendor-vue': ['vue'],
          'vendor-yuanqi': ['@yuanqi-design/web-vue'],
          'vendor-deps': ['lodash', 'highlight.js'],
        }
      }
    }
  }
})
```

### 7.3 本地预览方式

| 方式 | 命令 | 适用场景 |
|------|------|---------|
| preview.sh | `./preview.sh` | 推荐，跨平台 |
| Python | `python3 -m http.server 8080` | 手动控制 |
| Node.js | `npx serve -s . -l 8080` | 已有 Node 环境 |
| Live Server | VS Code 右键打开 | 开发调试 |
| 直接打开 | 双击 index.html | 快速查看 (可能受限) |

### 7.4 内网服务器部署（Nginx）

将 `yuanqi-design-vue-pages` 目录整体复制到服务器，配置 Nginx：

```nginx
server {
    listen       80;
    server_name  yuanqi-design.internal.company.com;

    root /usr/share/nginx/yuanqi-design-vue-pages;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    # 静态资源长期缓存
    location /assets/ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # HTML 文件不缓存
    location = /index.html {
        expires -1;
        add_header Cache-Control "no-cache";
    }

    # 开启 gzip 压缩
    gzip on;
    gzip_types text/css application/javascript application/json image/svg+xml;
    gzip_min_length 1024;
}
```

部署步骤：

```bash
# 1. 复制文件到服务器
scp -r yuanqi-design-vue-pages/ user@server:/usr/share/nginx/

# 2. 测试 Nginx 配置
nginx -t

# 3. 重载 Nginx
nginx -s reload
```

### 7.5 CDN 分发

由于所有文件使用哈希化命名，非常适合 CDN 分发：

```bash
# 上传到阿里云 OSS
ossutil cp -r yuanqi-design-vue-pages/ oss://your-bucket/yuanqi-design/

# 上传到 AWS S3
aws s3 sync yuanqi-design-vue-pages/ s3://your-bucket/yuanqi-design/
```

CDN 缓存策略建议：

| 文件类型 | 缓存策略 | 说明 |
|---------|---------|------|
| `index.html` | 不缓存 / 短缓存 | 入口文件，需及时更新 |
| `assets/*.js` | 长期缓存（1 年） | 哈希化命名，内容变即换名 |
| `assets/*.css` | 长期缓存（1 年） | 同上 |

### 7.6 Docker 容器化（可选）

```dockerfile
FROM nginx:alpine

# 复制静态文件
COPY . /usr/share/nginx/html/

# 复制 Nginx 配置
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

构建与运行：

```bash
# 构建镜像
docker build -t yuanqi-design-pages .

# 运行容器
docker run -d -p 8080:80 yuanqi-design-pages

# 访问
# http://localhost:8080
```

---

## 8. 与源项目的关系

### 8.1 源项目结构

```
yuanqi-design-vue/                    ← 源项目（Monorepo）
├── packages/
│   ├── web-vue/                      ← 组件库源码
│   │   ├── components/               ← 60+ 组件源码
│   │   └── ...
│   ├── yuanqi-vue-docs/             ← 文档站源码
│   │   ├── src/                      ← 文档站 Vue 应用
│   │   ├── vite.site.prod.ts         ← 构建配置（base: './'）
│   │   └── dist/                     ← ★ 构建产出 = 本项目
│   ├── yuanqi-vue-scripts/           ← 构建脚本
│   └── ...                           ← 其他工具包
├── package.json
└── pnpm-workspace.yaml
```

### 8.2 更新流程

当源项目组件库更新后，重新构建并导出：

```bash
# Step 1: 拉取源项目最新代码
cd yuanqi-design-vue
git pull origin main

# Step 2: 重新构建
pnpm build:site

# Step 3: 清空旧文件并复制新产出
rm -rf ../yuanqi-design-vue-pages/assets/*
cp -r packages/yuanqi-vue-docs/dist/* ../yuanqi-design-vue-pages/

# Step 4: 验证
cd ../yuanqi-design-vue-pages
./preview.sh
```

> **注意**：每次构建后，`index.html` 中引用的哈希文件名会变化，需确保整体替换，不要遗漏 `index.html` 的更新。

---

## 9. 开发规范

### 9.1 源项目开发流程

本项目为构建产物展示包，**不接受直接修改**。如需修改组件或文档内容，请前往源项目 `yuanqi-design-vue`。

### 9.2 版本更新检查清单

- [ ] 确认源项目组件库已更新
- [ ] 重新执行 `pnpm build:site`
- [ ] 清空 `yuanqi-design-vue-pages/assets/` 旧文件
- [ ] 复制新产出到展示包
- [ ] 验证 `index.html` 中引用的哈希文件名已更新
- [ ] 本地预览验证所有组件页面正常
- [ ] 提交 Git 变更

### 9.3 Git 提交规范

```bash
# 更新展示包
git add .
git commit -m "chore: update vue pages build artifacts"
git push origin main
```

---

## 10. 运维手册

### 10.1 性能指标

| 指标 | 原始大小 | Gzip 后 |
|------|---------|---------|
| 主应用 JS | 1.2 MB | ~300 KB |
| 全局 CSS | 1.1 MB | ~150 KB |
| Vue 运行时 | 166 KB | ~55 KB |
| 组件库 | 136 KB | ~40 KB |
| 第三方依赖 | 66 KB | ~20 KB |
| **首屏总计** | **~2.7 MB** | **~565 KB** |

### 10.2 监控要点

1. **首屏加载时间**：目标 < 3 秒 (4G 网络)
2. **组件页面加载**：目标 < 1 秒
3. **缓存命中率**：目标 > 95%
4. **404 错误率**：目标 < 0.1%

### 10.3 日志配置

```nginx
# Nginx 访问日志
access_log /var/log/nginx/yuanqi-design-access.log;
error_log /var/log/nginx/yuanqi-design-error.log;
```

### 10.4 健康检查

```bash
# 检查服务状态
curl -I http://localhost:8080

# 检查关键资源
curl -I http://localhost:8080/assets/index.*.js
curl -I http://localhost:8080/assets/index.*.css

# 检查组件页面
curl -I http://localhost:8080/#/button
```

### 10.5 备份策略

```bash
# 备份当前版本
tar -czf yuanqi-design-pages-$(date +%Y%m%d).tar.gz yuanqi-design-vue-pages/

# 保留最近 3 个版本
ls -t yuanqi-design-pages-*.tar.gz | tail -n +4 | xargs rm -f
```

---

## 11. 已知限制

### 11.1 首屏加载体积

| 指标 | 原始大小 | Gzip 后 |
|------|---------|---------|
| 主应用 JS | 1.2 MB | ~300 KB |
| 全局 CSS | 1.1 MB | ~150 KB |
| Vue 运行时 | 166 KB | ~55 KB |
| 组件库 | 136 KB | ~40 KB |
| 第三方依赖 | 66 KB | ~20 KB |
| **首屏总计** | **~2.7 MB** | **~565 KB** |

通过 gzip/brotli 压缩可有效缓解，但弱网环境下首屏仍需数秒加载。

### 11.2 file:// 协议限制

- **ES Module 动态导入受限**：Chrome 等浏览器出于安全策略，可能阻止 `file://` 下的 `import()` 调用
- **解决方案**：使用 HTTP 服务器（`preview.sh` / Live Server）而非直接双击打开
- **Firefox 兼容性较好**：Firefox 对 `file://` 协议下的模块加载限制较宽松

### 11.3 无状态持久化

- 所有交互状态（表单输入、展开/折叠等）仅在内存中维护
- 刷新页面后状态丢失
- 无后端 API 支持，不涉及数据持久化

### 11.4 搜索功能依赖客户端

- 文档站内置搜索基于客户端索引，需加载完整文档模块
- 在慢速网络下搜索响应可能有延迟

---

## 12. 常见问题（FAQ）

### Q1：双击 index.html 打开后页面白屏怎么办？

**原因**：浏览器安全策略阻止了 `file://` 协议下的 ES Module 动态导入。

**解决方案**：
```bash
# 方案 A：使用 preview.sh（推荐）
./preview.sh

# 方案 B：使用 Python 手动启动
python3 -m http.server 8080

# 方案 C：Chrome 启动参数关闭安全检查（仅开发用）
open -a "Google Chrome" --args --allow-file-access-from-files index.html
```

### Q2：如何更新到最新版本的组件展示？

参考 [第 8 章节 — 更新流程](#82-更新流程)，从源项目重新构建并复制产出即可。

### Q3：可以在无网络环境使用吗？

可以。本项目的所有资源均为静态文件，无任何外部 CDN 或 API 依赖，完全支持离线使用。只需通过本地 HTTP 服务器提供服务即可。

### Q4：如何只查看某个特定组件的文档？

在浏览器地址栏中直接修改 Hash 路由：

```
# 查看按钮组件
http://localhost:8080/#/button

# 查看表格组件
http://localhost:8080/#/table

# 查看表单组件
http://localhost:8080/#/form
```

### Q5：Nginx 部署后刷新页面出现 404？

确保 Nginx 配置了 `try_files` 回退：

```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

虽然 Hash 路由模式下通常不会出现此问题，但作为兜底配置仍然推荐。

### Q6：如何开启 gzip 压缩以减小传输体积？

在 Nginx 中添加：

```nginx
gzip on;
gzip_types text/css application/javascript application/json image/svg+xml;
gzip_min_length 1024;
gzip_comp_level 6;
```

或在 CDN 控制台中开启"智能压缩"功能。

### Q7：首屏加载太慢怎么办？

1. **开启 gzip/brotli 压缩**：首屏传输从 ~2.7 MB 降至 ~600 KB
2. **使用 CDN**：就近分发，减少网络延迟
3. **预加载关键资源**：`index.html` 已配置 `modulepreload`，无需额外操作
4. **HTTP/2**：开启 HTTP/2 多路复用，并行加载分片文件

### Q8：如何在 Docker 中部署？

参考 [7.6 Docker 容器化](#76-docker-容器化可选) 章节，提供了完整的 Dockerfile 和运行命令。

### Q9：这个项目和 Arco Design 是什么关系？

Yuanqi Design（源启设计）是基于 Arco Design 内核的企业级组件库。本项目展示的是 Yuanqi Design 的 Vue 3 版本组件，内核继承自 Arco Design Vue，同时根据企业需求进行了定制扩展。

### Q10：如何贡献或反馈问题？

组件库源码和文档站均在 [yuanqi-design-vue](../yuanqi-design-vue) 仓库中维护。如需修改组件或文档内容，请前往源项目提交 Issue 或 PR。本展示包仅为构建产出，不接受直接修改。

---

## 13. 参考资料

### 13.1 官方文档

- [Vue 3 官方文档](https://vuejs.org/)
- [Vite 官方文档](https://vitejs.dev/)
- [Vue Router 官方文档](https://router.vuejs.org/)
- [Pinia 官方文档](https://pinia.vuejs.org/)

### 13.2 源项目

- **GitHub**: https://github.com/theming028/yuanqi-design-system
- **源项目仓库**: yuanqi-design-vue (Monorepo)

### 13.3 相关技术

- [Arco Design Vue](https://arco.design/vue)
- [TypeScript 官方文档](https://www.typescriptlang.org/)
- [pnpm 官方文档](https://pnpm.io/)

### 13.4 部署相关

- [Nginx 官方文档](https://nginx.org/en/docs/)
- [Docker 官方文档](https://docs.docker.com/)
- [阿里云 OSS 文档](https://help.aliyun.com/product/31815.html)
- [AWS S3 文档](https://docs.aws.amazon.com/s3/)

---

## 附录 A：文件清单

### A.1 核心文件清单

| 文件路径 | 类型 | 大小 | 说明 |
|---------|------|------|------|
| index.html | HTML | <1KB | 应用入口 |
| assets/index.*.js | JS | 1.2MB | 主应用代码 |
| assets/index.*.css | CSS | 1.1MB | 全局样式 |
| assets/vendor-vue.*.js | JS | 166KB | Vue 运行时 |
| assets/vendor-yuanqi.*.js | JS | 136KB | 组件库 |
| assets/vendor-deps.*.js | JS | 66KB | 第三方依赖 |

### A.2 配置清单

| 配置项 | 值 | 位置 |
|-------|-----|------|
| 路由模式 | Hash | Vue Router 配置 |
| 基础路径 | ./ | Vite base 配置 |
| 默认端口 | 8080 | preview.sh |
| 缓存策略 | 1 年 | Nginx location /assets/ |

---

> **文档版本**：v2.0（合并版） · **最后更新**：2026-05-18  
>
> **合并说明**：本文档由原 WIKI.md（v1.0）与 .gientech/PROJECT_KNOWLEDGE.md（v1.0）合并而成，保留了原 WIKI 的用户友好结构，同时融入了工程知识库中的增强内容（组件品类覆盖、运维手册、参考资料、文件清单等）。
>
> 本文档适用于 yuanqi-design-vue-pages 静态展示包，如需了解组件库开发相关内容，请参阅源项目 [yuanqi-design-vue](../yuanqi-design-vue) 仓库。