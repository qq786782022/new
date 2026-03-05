# AI Novel Studio Pro - 快速启动指南

## 🚀 5分钟快速启动

### 方式1：Docker部署（推荐新手）

```bash
# 1. 克隆项目
git clone https://github.com/your-repo/ai-novel-studio-pro.git
cd ai-novel-studio-pro

# 2. 配置环境变量
cp .env.example .env
# 简单编辑 .env，填入 OpenAI API Key

# 3. 启动服务
docker-compose up -d

# 4. 访问应用
# 打开浏览器访问: http://localhost:8000
# 默认账号: admin
# 默认密码: admin123
```

**就这么简单！** 🎉

---

### 方式2：本地开发

#### 后端启动

```bash
cd backend

# 1. 安装依赖
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# 2. 配置环境
cp .env.example .env
# 编辑 .env 文件，填入必要配置

# 3. 启动服务
python -m uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

#### 前端启动

```bash
cd frontend

# 1. 安装依赖
npm install

# 2. 配置环境
cp .env.example .env
# 编辑 .env 文件

# 3. 启动开发服务器
npm run dev
```

---

## 🔧 配置说明

### 必需配置

```bash
# .env 文件关键配置
OPENAI_API_KEY=sk-xxxxxxxxxxxxxxxxxxxxxx  # 必需！
DATABASE_URL=postgresql+asyncpg://user:password@localhost:5432/ai_novel_studio
REDIS_URL=redis://localhost:6379/0
SECRET_KEY=your_random_secret_key_here
```

### 可选配置

```bash
# AI服务配置
GEMINI_API_KEY=your_gemini_key  # 可选
ANTHROPIC_API_KEY=your_anthropic_key  # 可选
DEFAULT_AI_PROVIDER=openai  # 默认AI提供商

# 应用配置
DEBUG=true  # 开发模式
APP_PORT=8000  # 应用端口

# 数据库配置
POSTGRES_PASSWORD=your_secure_password  # 数据库密码
DATABASE_POOL_SIZE=30  # 连接池大小

# OAuth配置
LINUXDO_CLIENT_ID=your_client_id  # LinuxDO OAuth
LINUXDO_CLIENT_SECRET=your_client_secret
```

---

## 📊 功能演示

### 1. 创建新项目

1. 注册/登录系统
2. 点击"新建项目"
3. 输入小说标题、类型、简介
4. AI自动生成大纲和角色

### 2. 编辑章节

1. 选择项目
2. 点击"新建章节"
3. AI自动续写内容
4. 手动编辑和润色
5. 保存自动保存（10秒）

### 3. 实时协作

1. 分享项目给其他用户
2. 同时编辑章节
3. 实时看到对方编辑
4. 评论和批注

### 4. 数据分析

1. 进入"仪表板"页面
2. 查看写作统计
3. 角色发展分析
4. 成本分析报告

---

## 🎯 核心功能体验

### ✨ 智能推荐

AI根据你的写作习惯，自动推荐：
- 章节续写建议
- 角色行动建议
- 伏笔检测提醒

### ✨ 成本控制

- Token预算管理
- AI模型自动选择
- 实时成本监控
- 节省30% Token成本

### ✨ 实时预览

- 所见即所得编辑
- Markdown快捷键
- 实时格式预览

### ✨ 数据分析

- 章节完成度统计
- 角色出场频率
- 每日写作量
- AI使用成本

---

## 🔐 安全建议

### 生产环境

1. **修改默认密码**
   ```bash
   # 修改本地账户密码
   LOCAL_AUTH_PASSWORD=your_strong_password
   ```

2. **使用HTTPS**
   ```bash
   # Nginx配置HTTPS
   ssl_certificate /path/to/cert.pem;
   ssl_certificate_key /path/to/key.pem;
   ```

3. **数据库加密**
   ```bash
   # PostgreSQL加密配置
   POSTGRES_ENCRYPTION=enabled
   ```

4. **API密钥保护**
   ```bash
   # 使用环境变量，不要硬编码
   OPENAI_API_KEY=sk-xxx
   ```

---

## 🐛 故障排除

### 问题1：Docker容器启动失败

```bash
# 查看日志
docker-compose logs

# 检查端口占用
lsof -i :8000
lsof -i :5432

# 重启服务
docker-compose restart
```

### 问题2：数据库连接失败

```bash
# 检查PostgreSQL是否运行
docker ps | grep postgres

# 查看数据库日志
docker logs postgres

# 重新初始化数据库
docker-compose down -v
docker-compose up -d
```

### 问题3：AI生成失败

```bash
# 检查API Key配置
cat .env | grep API_KEY

# 测试API连接
curl https://api.openai.com/v1/models \
  -H "Authorization: Bearer $OPENAI_API_KEY"

# 检查网络连接
ping api.openai.com
```

### 问题4：前端页面加载慢

```bash
# 清理缓存
rm -rf node_modules/.cache
npm run build
npm start

# 使用CDN
# 配置 .env
NEXT_PUBLIC_CDN=https://cdn.your-domain.com
```

---

## 📈 性能优化

### Docker优化

```yaml
# docker-compose.yml 优化
services:
  postgres:
    deploy:
      resources:
        limits:
          cpus: '2'
          memory: 4G
        reservations:
          cpus: '1'
          memory: 2G

  app:
    deploy:
      resources:
        limits:
          cpus: '4'
          memory: 8G
```

### 数据库优化

```sql
-- PostgreSQL优化配置
ALTER SYSTEM SET shared_buffers = 512MB;
ALTER SYSTEM SET effective_cache_size = 2GB;
ALTER SYSTEM SET max_connections = 200;
ALTER SYSTEM SET work_mem = 16MB;
```

### Redis优化

```bash
# Redis配置优化
maxmemory 512mb
maxmemory-policy allkeys-lru
tcp-keepalive 300
```

---

## 📞 获取帮助

### 文档

- [完整文档](https://docs.ai-novel-studio.pro)
- [API文档](http://localhost:8000/docs)
- [故障排除](https://docs.ai-novel-studio.pro/troubleshooting)

### 社区

- [GitHub Issues](https://github.com/your-repo/issues)
- [Discord社区](https://discord.gg/your-discord)
- [QQ交流群](https://jq.qq.com/xxxxx)

### 赞助支持

- [支持项目开发](https://donate.ai-novel-studio.pro)

---

## 🎉 开始你的创作之旅！

现在你已经准备好了，开始创作你的小说吧！

```bash
docker-compose up -d
# 访问 http://localhost:8000
# 开始创作！✨
```

---

<div align="center">

**AI Novel Studio Pro - 让创作更智能，更高效！**

Made with ❤️

</div>
