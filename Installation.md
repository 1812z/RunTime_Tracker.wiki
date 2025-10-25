## 环境要求

### Docker Compose 部署

- Docker 和 Docker Compose

### 手动安装
- Node.js 版本 22 或更高
- MongoDB 数据库 版本 8 或更高
 
## 安装说明

### 方法一：Docker Compose 部署（推荐）

1. **下载必要文件**
   ```bash
   wget https://raw.githubusercontent.com/1812z/RunTime_Tracker/master/docker-compose.yml
   wget https://raw.githubusercontent.com/1812z/RunTime_Tracker/master/.example.env -O .env
   chmod 646 .env
   ```

2. **配置参数**

   手动配置：编辑 .env 文件，修改配置：
    - **SECRET**: 设置你的密钥（用于API认证）
    - **MONGODB_URI**: 数据库连接信息（默认已配置好，可修改密码）
    - **其他**: 可以暂时不设置

   网页配置：打开 [在线配置](https://runtime-tracker-admin.pages.dev/admin)，输入服务器URL即可使用（不支持http连接）

3. **启动服务**
   ```bash
   # 启动所有服务
   docker-compose up -d
   
   # 查看服务状态
   docker-compose ps
   
   # 查看日志
   docker-compose logs -f
   ```

4. **访问应用**
    - 访问 `http://localhost:3000` （若在服务器部署，替换localhost为服务器IP，有需要可配合反向代理使用）
    - API 地址为 `http://localhost:3000/api`
    - Admin 地址为 `http://localhost:3000/admin`

### 方法二：手动安装

1. 配置NodeJS环境22 + mongodb数据库8
2. 配置 `.env` 文件，设置好端口，数据库链接等   
3. `npm run pm2-no-daemon` 启动，开放对应端口  
4. 前端配置文件(config.js)填入后端API地址  
5. 对应客户端接入后端API  
6. (可选)进入线上管理后台进一步设置  
