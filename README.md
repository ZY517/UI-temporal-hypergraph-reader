# T·HyperGraph — 时序超图论文研究平台

一个面向**复杂网络 / 时序超图**领域研究生的论文阅读与管理 UI 工具。集成 **Zotero + AI 助手** 工作流，帮助高效管理文献、阅读论文、探索知识关联。

## 功能

| 模块 | 说明 |
|------|------|
| 📊 **仪表盘** | 阅读统计、最近动态、快速入口 |
| 📚 **论文库** | 论文搜索、标签筛选、Zotero 同步导入、手动添加 |
| 📖 **阅读模式** | 论文详情、标签管理、笔记系统、AI 问答快捷入口 |
| 🔗 **知识图谱** | 基于共享标签的论文关联网络可视化 |
| ⚙️ **设置** | Zotero / Claude / Deepseek API 配置 |
| 🤖 **AI 侧栏** | 集成 Claude 和 Deepseek 双模型，支持论文问答 |

## 使用

1. 直接打开 `index.html` 即可（**无需任何后端服务**）
2. 数据保存在浏览器 `localStorage` 中
3. 在设置页配置 API Key 启用在线功能

### 配置 API

#### Zotero
1. 前往 [https://www.zotero.org/settings/keys](https://www.zotero.org/settings/keys) 创建 API Key
2. 在设置页填入 API Key 和 User ID（在 Zotero 账户页查看）
3. 点击"测试连接并同步"拉取论文

#### Claude / Deepseek
- 填入对应 API Key 即可启用 AI 问答功能

## 技术栈

- 纯前端单页应用，零依赖
- 浏览器 Canvas 知识图谱渲染
- 离线可用（AI 离线模式提供本地回复）

## 本地开发

```
git clone https://github.com/YOUR_USERNAME/temporal-hypergraph-reader.git
cd temporal-hypergraph-reader
# 直接打开 index.html
```

## License

MIT
