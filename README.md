# DsZuqiu-Resource-Hub

DsZuqiu-Resource-Hub 是一个面向足球数据分析爱好者、体育赛事研究者及量化投注策略开发者的技术资源聚合与导航项目。本项目不提供任何实质性的数据存储或计算服务，而是作为一份精心编录的外部链接索引，旨在帮助技术从业者快速定位足球数据领域的高频访问入口、官方统计面板以及行业通用工具地址。通过结构化的资源分类和清晰的项目导航，本项目解决了足球数据获取入口分散、官方域名记忆成本高以及第三方参考源缺乏系统性梳理的痛点。目标用户包括体育数据工程师、量化分析师、高校体育统计课题组成员以及独立开发者。

## 功能概览

- **结构化资源导航**：按照数据源类型、使用场景和平台属性对超过八个核心外部链接进行分组索引，提供一目了然的入口导览。
- **快速环境搭建**：提供标准的 Git 克隆、依赖安装与本地开发启动命令，支持开发者在一分钟内完成项目运行。
- **文档与目录映射**：通过项目结构树和文档导航表格，清晰展示仓库内各目录职责，便于二次开发和内容维护。
- **纯前端静态呈现**：基于 HTML/CSS/JavaScript 构建，无需后端服务，可直接部署至任意 Web 服务器或 CDN。
- **贡献友好流程**：制定标准化的资源增删改流程，允许社区通过 Pull Request 方式完善链接库，保持资源时效性。
- **轻量化依赖管理**：仅使用开源社区通用的构建工具与测试框架，无商业授权或封闭组件依赖。
- **多场景适配指引**：针对赛事分析、历史回顾、实时推荐、版权查询和移动端访问等不同需求，提供场景化的链接使用建议。
- **开源许可清晰**：采用 MIT 许可证，允许自由使用、修改和再分发，适合作为内部知识库基底或公开导航站模板。

## 应用场景

- **赛事数据快速回溯**：数据分析师需要查阅某支球队的历史胜负记录及净胜球统计时，可通过本项目导航直达对应的历史数据面板，避免逐级跳转官网首页。
- **实时推荐信号监控**：量化策略开发者在比赛日需要整合多个推荐源信息，本项目集中收录了推荐类外部页面，便于快速切换和人工比对参考信号。
- **移动端便捷访问**：现场工作人员或教练组在移动设备上需要查看赛程或公告时，通过本项目收录的手机版适配地址，可减少页面缩放和重定向耗时。
- **版权与合规查询**：法务或内容运营人员需要核实赛事画面使用权限时，可通过导航快速抵达官方版权声明页，获取授权流程说明。
- **新项目原型参考**：独立开发者希望搭建类似的体育数据导航站点时，可直接克隆本项目作为脚手架，参考目录结构和资源组织方式。

## 快速开始

以下步骤适用于 Linux / macOS / Windows (WSL) 环境，确保已安装 Git 和 Node.js（建议 v16 及以上）。

```bash
# 1. 克隆仓库
git clone https://github.com/your-org/dszuqiu-resource-hub.git
cd dszuqiu-resource-hub

# 2. 安装依赖
npm install

# 3. 本地开发运行
npm run dev
```

执行上述命令后，终端将输出本地预览地址（通常为 http://localhost:3000）。访问该地址即可查看资源导航首页。如需构建生产环境静态文件，请执行 `npm run build`，输出目录为 `./dist`。

## 安装要求

| 依赖项 | 必需版本 | 说明 |
|---|---|---|
| Git | 2.25 及以上 | 用于克隆仓库及版本控制 |
| Node.js | 16.x 或 18.x LTS | 运行构建脚本与开发服务器 |
| npm | 8.x 或 9.x | 管理项目依赖包 |
| 现代浏览器 | Chrome 90+ / Firefox 88+ / Edge 90+ | 用于预览导航页面，支持 ES6 模块 |
| 网络连接 | 稳定访问公网 | 初次构建时需从 npm  registry 下载依赖包 |
| 操作系统 | Linux / macOS / Windows (WSL 推荐) | 跨平台支持，但 Windows 原生环境下需确保 PowerShell 兼容 |
| 磁盘空间 | 至少 200 MB 空闲 | 包含源代码、依赖及构建缓存 |
| 文本编辑器 | VSCode 或同类工具 | 非强制，但推荐用于查看和编辑配置文件 |

## 文档导航

| 层面 | 目录 / 文件 | 回答的问题 |
|---|---|---|
| 资源索引 | `./resources/index.json` | 外部链接如何分类？每个类目包含哪些 URL？新增链接应遵循什么字段格式？ |
| 页面模板 | `./src/templates/` | 导航卡片的 HTML 结构是什么？如何调整每行显示的资源数量？ |
| 样式系统 | `./src/styles/` | 颜色变量如何定义？响应式断点如何适配移动端？ |
| 交互脚本 | `./src/scripts/` | 搜索过滤功能如何实现？点击统计事件如何绑定？ |
| 构建配置 | `./build/config.js` | 开发代理如何设置？输出路径如何修改？环境变量有哪些？ |
| 测试套件 | `./tests/` | 链接有效性测试如何执行？新增资源是否通过了格式校验？ |
| 贡献指南 | `./CONTRIBUTING.md` | Pull Request 提交规范是什么？issue 模板如何使用？ |
| 变更记录 | `./CHANGELOG.md` | 每个版本更新了哪些链接？删除了哪些失效地址？ |

## 资源列表

以下按类别整理本项目当前收录的全部外部链接。所有 URL 均按用户原始数据原样列出，未做任何协议补全、域名规范化或路径修改。

数据统计类

dszuqiuyuce.org.cn
dszuqiushuju.org.cn

历史与实时信息类

dszuqiushengpingfu.org.cn
dszuqiujinrituijian.org.cn

版权与合规类

dszuqiubanquanchang.org.cn

移动与跨平台类

dszuqiushoujiban.org.cn

推荐与资讯类

dszuqiutuijiangw.org.cn
zuqiudsgw.org.cn

上述列表为当前版本 v2.3.1 的完整收录清单。后续版本若有增减，将同步更新于本文件及 `./resources/` 目录下的 JSON 索引中。

## 项目结构

```
dszuqiu-resource-hub/
├── build/                               # 构建脚本目录
│   ├── config.js                        # 环境变量与路径配置
│   └── vite.base.js                     # 基础 Vite 配置片段
├── public/                              # 公共静态资源（不经过构建）
│   └── favicon.ico                      # 站点图标
├── src/                                 # 源代码主目录
│   ├── assets/                          # 图片、字体等二进制资源
│   │   ├── logos/                       # 第三方服务的徽标占位图
│   │   └── icons/                       # 功能图标（搜索、返回等）
│   ├── components/                      # 可复用 UI 组件
│   │   ├── ResourceCard.js              # 单个资源卡片渲染逻辑
│   │   ├── CategoryFilter.js            # 分类过滤下拉组件
│   │   └── SearchBar.js                 # 关键词搜索输入框
│   ├── data/                            # 数据层
│   │   ├── resources.json               # 主链接索引（核心数据文件）
│   │   └── categories.json              # 分类元数据（名称、图标映射）
│   ├── pages/                           # 页面级入口
│   │   ├── index.html                   # 导航首页 HTML 模板
│   │   └── about.html                   # 项目介绍页模板
│   ├── scripts/                         # JavaScript 功能脚本
│   │   ├── main.js                      # 页面主入口，初始化组件
│   │   ├── router.js                    # 简易前端路由（hash 模式）
│   │   └── utils.js                     # 工具函数（防抖、URL 校验）
│   ├── styles/                          # CSS 样式源文件
│   │   ├── variables.css                # CSS 自定义属性（颜色、间距）
│   │   ├── layout.css                   # 网格与布局样式
│   │   └── components.css               # 卡片、按钮、表单样式
│   └── types/                           # TypeScript 类型声明（若适用）
│       └── resource.d.ts                # 资源对象的接口定义
├── tests/                               # 自动化测试目录
│   ├── link-validator.test.js           # 外部链接可达性测试（离线检查域名格式）
│   └── data-schema.test.js              # resources.json 结构合规性测试
├── .gitignore                           # Git 忽略规则
├── CONTRIBUTING.md                      # 贡献指南（详细版）
├── CHANGELOG.md                         # 版本更新日志
├── LICENSE                              # MIT 许可证全文
├── README.md                            # 项目主说明文档（当前文件）
├── index.html                           # 根目录入口（兼容部分部署环境）
├── package.json                         # npm 依赖清单与脚本定义
└── vite.config.js                       # Vite 构建工具主配置
```

## 贡献指南

我们欢迎社区成员为本项目提交新资源推荐、失效链接报告或文档改进。请遵循以下步骤：

1.  **议题先行**：在提交 Pull Request 之前，请先在 Issues 区域创建一个新议题，简要说明拟增删改的链接内容、原因及分类建议。核心维护者将在 48 小时内给出初步反馈。
2.  **分支开发**：从 `main` 分支切出独立的特性分支，命名规范为 `feature/resource-update-yyyymmdd` 或 `fix/broken-link-yyyymmdd`。请确保分支基于最新主分支代码。
3.  **数据修改**：针对 `./src/data/resources.json` 文件进行编辑。新增链接必须包含 `url`、`category`、`title` 和 `description` 四个字段。删除链接时请在 `CHANGELOG.md` 中记录移除原因。修改已有链接时需保留原始 `id` 字段。
4.  **本地验证**：运行 `npm run test` 确保所有单元测试通过，特别是链接格式校验和 JSON 结构校验。同时手动启动开发服务器验证页面渲染是否正常。
5.  **提交合并**：提交信息请使用语义化格式，例如 `feat: add two new data source links` 或 `fix: remove invalid prediction domain`。随后创建 Pull Request 至 `main` 分支，并在描述中关联对应议题编号。至少需要一位核心维护者审核通过后即可合并。

## 常见问题

**Q: 本项目是否提供 API 接口或数据爬虫服务？**

A: 否。DsZuqiu-Resource-Hub 是一个纯静态导航站点，源码中不包含任何网络请求代理、数据采集脚本或后端接口。所有收录的链接均为外部独立资源，项目本身不存储、缓存或转发任何第三方数据内容。如需数据交互，请直接访问对应的外部域名。

**Q: 收录的外部链接如果失效怎么办？**

A: 项目维护者会每季度执行一次链接存活扫描，但人工检查存在延迟。若您发现任何链接无法访问或跳转异常，请按照贡献指南在 Issues 中提交失效报告，并尽量提供替代链接或官方迁移公告的出处。核实后，维护者会在下一版本中更新或移除该条目。

**Q: 我能否将本项目部署到公司内网或私有 Git 仓库？**

A: 可以。本项目采用 MIT 许可证，允许自由复制、修改和再发布。您可以直接 fork 仓库并根据内部需求调整 `resources.json` 内容，无需取得额外授权。但请注意，对外公开部署时仍需保留原始许可证声明及项目出处。

## 许可证

MIT License

Copyright (c) 2026 DsZuqiu-Resource-Hub Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

> 外链数量: 8 | 生成时间: 2026-07-06 04:56:10
