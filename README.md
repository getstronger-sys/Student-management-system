# 学生管理系统

一个基于 Flask 和 PyQt6 的学生管理系统，支持管理员、学生和教师三种角色，提供完整的教学管理功能。

## 项目简介

本系统是一个功能完善的学生管理系统，采用前后端分离架构：
- **后端**：Flask RESTful API
- **前端**：PyQt6 桌面应用
- **数据库**：MySQL

系统支持多角色权限管理，提供学生信息管理、课程管理、成绩管理、统计分析、数据可视化等功能。

## 功能特性

### 管理员功能
- 👥 **用户管理**：学生、教师账号管理
- 📚 **课程管理**：课程信息增删改查
- 📝 **成绩管理**：成绩录入与修改
- 🏫 **教室管理**：教室信息管理
- 📅 **课程表管理**：课程安排与调度
- 📊 **综合统计**：全校数据统计分析
- 🤖 **AI 助手**：大模型智能问答

### 学生功能
- 🧍 **个人信息**：查看和修改个人信息
- 📖 **课程浏览**：查看所有可选课程
- 📚 **选课管理**：选课与退课
- 📅 **课程表**：查看个人课程安排
- 📝 **成绩查询**：查看个人成绩
- 📊 **成绩分析**：个人成绩统计分析（图表展示）
- 🤖 **AI 助手**：学习问题咨询

### 教师功能
- 👨‍🏫 **个人信息**：查看和修改个人信息
- 📘 **我的课程**：查看所教授的课程
- 📅 **课程表**：查看个人授课安排
- 📝 **成绩录入**：录入和修改学生成绩
- 📊 **课程统计**：所授课程的数据统计
- 🤖 **AI 助手**：教学问题咨询

### 其他功能
- 🕷️ **数据爬取**：支持从网络爬取学生/教师数据
- 📈 **数据可视化**：多种图表展示（柱状图、饼图、折线图等）
- 🔐 **权限控制**：基于角色的访问控制
- 🔄 **数据同步**：前后端实时数据同步

## 技术栈

### 后端
- **Flask 3.0.0** - Web 框架
- **pymysql 1.1.0** - MySQL 数据库连接
- **pandas 2.2.2** - 数据处理
- **matplotlib 3.9.0** - 图表生成
- **beautifulsoup4 4.12.3** - 网页爬虫
- **Werkzeug 3.0.3** - 密码加密

### 前端
- **PyQt6 6.7.0** - GUI 框架
- **requests 2.32.3** - HTTP 请求

### 数据库
- **MySQL** - 关系型数据库

## 项目结构

```
py_project/
├── student_mgmt/
│   ├── client/                 # 客户端代码
│   │   ├── pages/              # 各功能页面
│   │   ├── resources/          # 资源文件（样式、图标）
│   │   ├── utils/              # 工具类
│   │   ├── main.py             # 客户端入口
│   │   └── config.py           # 客户端配置
│   ├── server/                 # 服务器端代码
│   │   ├── app.py              # Flask 应用主文件
│   │   ├── models.py           # 数据库模型
│   │   ├── analysis.py         # 数据分析模块
│   │   ├── charts.py           # 图表生成模块
│   │   ├── crawler.py          # 数据爬取模块
│   │   ├── llm_api.py          # LLM API 接口
│   │   └── config.py           # 服务器配置
│   ├── sql/                    # SQL 脚本
│   │   ├── create_table.sql    # 建表脚本
│   │   └── insert_data_helper.py
│   └── requirements.txt        # Python 依赖
└── README.md
```

## 安装与配置

### 环境要求
- Python 3.8+
- MySQL 5.7+ 或 MySQL 8.0+
- pip

### 1. 克隆项目

```bash
git clone <repository-url>
cd py_project
```

### 2. 安装依赖

```bash
cd student_mgmt
pip install -r requirements.txt
```

### 3. 配置数据库

#### 3.1 创建数据库

使用 MySQL 客户端执行：

```bash
mysql -u root -p
```

然后执行：

```sql
CREATE DATABASE IF NOT EXISTS student_mgmt CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

#### 3.2 初始化数据库表

```bash
mysql -u root -p student_mgmt < student_mgmt/sql/create_table.sql
```

#### 3.3 配置数据库连接

编辑 `student_mgmt/server/config.py`：

```python
MYSQL_HOST = "localhost"
MYSQL_PORT = 3306
MYSQL_USER = "root"
MYSQL_PASSWORD = "your_password"  # 修改为你的 MySQL 密码
MYSQL_DATABASE = "student_mgmt"
```

### 4. 配置服务器地址

编辑 `student_mgmt/client/config.py`：

```python
SERVER_URL = "http://127.0.0.1:5000"  # 本地开发
# 或远程服务器：SERVER_URL = "http://your_server_ip:5000"
```

### 5. （可选）配置 LLM API

编辑 `student_mgmt/server/config.py`，配置 OpenAI 或 DeepSeek API：

```python
OPENAI_API_KEY = "your_openai_key"
# 或
DEEPSEEK_API_KEY = "your_deepseek_key"
```

如果不配置，系统将使用内置的规则模型。

## 运行项目

### 启动服务器

```bash
cd student_mgmt/server
python app.py
```

服务器默认运行在 `http://127.0.0.1:5000`

### 启动客户端

```bash
cd student_mgmt/client
python main.py
```

## 使用说明

### 登录系统

系统默认提供三种角色的测试账号（需要先导入测试数据）：

- **管理员**：用户名和密码请查看数据库或联系管理员
- **学生**：使用学生账号登录
- **教师**：使用教师账号登录

### 导入测试数据

如果需要导入测试数据，可以执行 SQL 脚本：

```bash
# 按顺序执行 SQL 脚本
mysql -u root -p student_mgmt < student_mgmt/sql/01_insert_into_users.sql
mysql -u root -p student_mgmt < student_mgmt/sql/02_insert_into_students.sql
# ... 依次执行其他 SQL 文件
```

或使用 Python 脚本：

```bash
cd student_mgmt/sql
python insert_data_helper.py
```

## 主要功能模块

### 数据爬取

系统支持从网络爬取学生和教师数据，可用于快速填充测试数据。

### 统计分析

- 成绩分布统计
- 专业对比分析
- 年级趋势分析
- 课程平均分对比
- 学生排名统计

### 数据可视化

系统自动生成多种图表：
- 成绩直方图
- 专业分布饼图
- 专业平均分柱状图
- 成绩趋势折线图
- 成绩分布饼图

### AI 助手

集成大模型 API，支持：
- 学习问题咨询
- 教学问题解答
- 数据分析建议

## 开发说明

### 数据库连接池

系统使用自定义连接池管理数据库连接，提高性能：
- 最小连接数：2
- 最大连接数：20
- 空闲超时：300 秒

### API 接口

服务器提供 RESTful API，主要接口包括：
- `/api/login` - 用户登录
- `/api/students` - 学生管理
- `/api/teachers` - 教师管理
- `/api/courses` - 课程管理
- `/api/scores` - 成绩管理
- `/api/stats` - 统计分析
- `/api/charts` - 图表生成
- `/api/llm` - LLM 问答

详细 API 文档请查看 `server/app.py` 中的路由定义。

## 注意事项

1. **数据库密码**：首次使用前，请务必修改 `server/config.py` 中的数据库密码
2. **防火墙**：如果客户端和服务器不在同一台机器，请确保服务器防火墙允许 5000 端口访问
3. **字符编码**：数据库使用 `utf8mb4` 编码，支持中文和 emoji
4. **依赖版本**：建议使用 `requirements.txt` 中指定的版本，避免兼容性问题

## 常见问题

### Q: 无法连接到数据库？
A: 检查 `server/config.py` 中的数据库配置是否正确，确保 MySQL 服务已启动。

### Q: 客户端无法连接服务器？
A: 检查 `client/config.py` 中的 `SERVER_URL` 是否正确，确保服务器已启动。

### Q: 图表无法显示？
A: 确保 `server/static/charts/` 目录存在且有写入权限。

### Q: LLM 功能无法使用？
A: 检查 API Key 配置，或使用系统内置的规则模型。

## 许可证

本项目仅供学习和研究使用。

## 贡献

欢迎提交 Issue 和 Pull Request！

## 联系方式

如有问题或建议，请通过 Issue 反馈。

