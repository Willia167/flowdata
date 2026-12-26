<div align="center">

# FlowData · 个人数据工作台

**连接你自己的 Supabase 项目，在浏览器里管理个人数据**

[在线演示](https://flowdata-delta.vercel.app) ·
[下载源码](https://github.com/Willia167/flowdata/archive/refs/heads/main.zip) ·
[问题反馈](https://github.com/Willia167/flowdata/issues)

[![在线演示](https://img.shields.io/badge/在线演示-Vercel-000000?style=flat&logo=vercel)](https://flowdata-delta.vercel.app)
[![单文件应用](https://img.shields.io/badge/单文件-HTML-E34F26?style=flat&logo=html5&logoColor=white)](index.html)
[![数据库](https://img.shields.io/badge/数据库-Supabase-3FCF8E?style=flat&logo=supabase&logoColor=white)](https://supabase.com)
[![部署](https://img.shields.io/badge/部署-Vercel-000000?style=flat&logo=vercel)](https://flowdata-delta.vercel.app)
[![最近提交](https://img.shields.io/github/last-commit/Willia167/flowdata?style=flat)](https://github.com/Willia167/flowdata/commits/main)
[![Issues](https://img.shields.io/github/issues/Willia167/flowdata?style=flat)](https://github.com/Willia167/flowdata/issues)
[![Star](https://img.shields.io/github/stars/Willia167/flowdata?style=flat)](https://github.com/Willia167/flowdata)

</div>

## 关于 FlowData

FlowData 是一个个人数据工作台，整个应用就是一个 `index.html` 文件。
它不内置后端：打开页面后填入你自己的 Supabase 项目地址和 Anon Key 即可连接使用，
连接信息只保存在本机浏览器，不会上传到任何服务器。

## 界面预览

<div align="center">

<img src="docs/screenshots/flowdata-dashboard.png" width="720" alt="FlowData 个人总览" />

<em>个人总览：指标卡片与人体成分趋势图</em>

<img src="docs/screenshots/flowdata-connect.png" width="640" alt="FlowData 连接页" />

<em>连接页：填入自己的 Supabase Project URL 与 Publishable Key 即可开始使用</em>

</div>

## 功能模块

| 图标 | 模块 | 说明 |
| --- | --- | --- |
| 🏠 | 总览 | 指标卡片、趋势图与费用构成一览 |
| 📊 | 数据分析 | 按数据集与日期范围分析指标变化 |
| 🗂️ | 数据记录 | 查看与管理已录入的记录 |
| ➕ | 录入数据 | 新增一条数据记录 |
| 🧱 | 数据集管理 | 创建与切换不同主题的数据集 |
| 🔧 | 字段设置 | 自定义数据集的字段 |

## 特点一览

| 图标 | 特点 | 说明 |
| --- | --- | --- |
| 📄 | 单文件应用 | 全部代码在一个 `index.html` 里，下载后双击即可在浏览器打开 |
| 🗄️ | 自带数据库 | 数据存放在你自己的 Supabase 项目，不依赖作者的服务器 |
| 🔐 | 本机保存连接信息 | Supabase 地址与 Anon Key 只存在本机浏览器，不上传 |
| 🌐 | 在线即用 | Vercel 部署的在线版打开就能连接使用，无需安装 |
| 🧩 | 零构建 | 无依赖安装、无打包步骤，改完文件刷新即生效 |

## 工作方式

```mermaid
flowchart LR
    A[浏览器打开 FlowData] --> B[填入 Supabase 地址与 Anon Key]
    B --> C[连接信息保存在本机浏览器]
    B --> D[直连你自己的 Supabase 项目]
    D --> E[数据读写与展示]
```

## 徽章说明

| 徽章 | 含义 | 点击去向 |
| --- | --- | --- |
| 在线演示 | Vercel 上的正式在线版 | flowdata-delta.vercel.app |
| 单文件 HTML | 应用形态为单个 HTML 文件 | 仓库内 index.html |
| Supabase | 使用的数据库服务 | supabase.com |
| 最近提交 / Issues / Star | 仓库活跃度与反馈入口（实时数据） | GitHub 对应页面 |

## 快速开始

**在线使用**　打开[在线演示](https://flowdata-delta.vercel.app)，按页面提示连接你的 Supabase 项目。

**本地使用**　下载本仓库的 `index.html`，用浏览器直接打开即可，无需安装依赖、无需构建。

## 仓库结构

```text
index.html    应用全部代码（单文件）
```

## 隐私

- 数据存放在你自己的 Supabase 项目中，本项目不收集、不中转你的数据。
- Supabase 连接信息仅保存在本机浏览器；清除浏览器站点数据后需重新连接。
- 请勿把 service_role 等高权限密钥填入网页端，只使用 Anon Key 并配合行级安全策略（RLS）。

## 问题反馈

使用问题或建议请到 [Issues](https://github.com/Willia167/flowdata/issues) 反馈。
