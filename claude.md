# Claude Code 使用指南：AI 绘图项目

本项目是一个 AI 驱动的 draw.io 绘图工具，可以通过自然语言创建和编辑专业图表。

## 快速开始

```bash
# 安装依赖
pnpm install

# 启动开发服务器
pnpm dev
```

访问 http://localhost:3000 即可使用。

## 配置 AI Provider

在界面右上角设置中配置 API Key：
- **Claude (Anthropic)**: 推荐使用 Claude Sonnet 4 或 Opus 4.5
- **OpenAI**: 支持 GPT-4o
- **AWS Bedrock**: 支持多种模型
- 其他: Azure OpenAI, Google Gemini, DeepSeek 等

## 绘图方式

### 1. 自然语言描述

直接在聊天框中描述你想要的图表：

```
创建一个用户登录流程图，包含：登录页面 -> 验证 -> MFA认证 -> 成功/失败
```

```
画一个 AWS 架构图，用户通过 CloudFront 访问 ALB，后端是 ECS 集群连接 RDS
```

### 2. 上传图片复刻

点击聊天框的附件按钮，上传现有图表截图，AI 会自动复刻为可编辑的 draw.io 格式。

### 3. 迭代修改

在已有图表基础上继续对话：

```
把数据库改成 DynamoDB
添加一个缓存层 Redis
连接线改成虚线
```

## 支持的图表类型

| 类型 | 示例提示词 |
|------|-----------|
| 流程图 | "创建一个订单处理流程图" |
| 架构图 | "画一个微服务架构，包含 API Gateway, 3个服务, 消息队列" |
| AWS | "用 AWS 图标画一个 serverless 架构" |
| Azure | "创建 Azure 云架构图" |
| GCP | "GCP 数据处理流水线" |
| Kubernetes | "K8s 部署架构图" |
| 序列图 | "用户登录的序列图" |
| ER图 | "电商系统的数据库 ER 图" |

## 图标库

AI 可以使用以下图标库（在提示词中指定）：

- `aws4` - AWS 架构图标
- `azure2` - Azure 云图标
- `gcp2` - Google Cloud 图标
- `kubernetes` - K8s 图标
- `network` - 网络设备图标
- `infographic` - 信息图图标

示例：
```
使用 aws4 图标库，画一个包含 EC2, S3, Lambda 的架构图
```

## 导出图表

在左侧 draw.io 编辑器中：
- **File → Export** 可导出为 PNG, SVG, PDF
- **File → Save** 保存为 .drawio 文件

## 常用技巧

1. **简洁风格**: 添加 "使用简洁风格" 会生成黑白线条图
2. **动画连接线**: 添加 "连接线带动画效果"
3. **指定布局**: "从左到右排列" 或 "从上到下排列"
4. **修改特定元素**: "把第三个方框的颜色改成蓝色"

## 项目结构

```
app/
  api/chat/       # AI 聊天 API
  [lang]/         # 多语言页面
components/       # React 组件
lib/
  system-prompts.ts  # AI 系统提示词
  utils.ts           # XML 处理工具
  ai-providers.ts    # 多 AI 提供商配置
```

## 环境变量

复制 `env.example` 为 `.env.local` 并配置：

```bash
# 选择一个 AI Provider
ANTHROPIC_API_KEY=your_key
# 或
OPENAI_API_KEY=your_key
# 或
AWS_ACCESS_KEY_ID=your_key
AWS_SECRET_ACCESS_KEY=your_secret
```
