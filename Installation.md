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

1.  **准备环境**
    *   安装 **Node.js v22+** 和 **MongoDB v8+**。
    *   创建一个空的数据库供应用使用。

2.  **获取项目代码**
    ```bash
    # 克隆项目仓库
    git clone https://github.com/1812z/RunTime_Tracker.git
    cd RunTime_Tracker

    # 安装项目依赖
    npm install
    ```


3.  **配置环境变量**
    ```bash
    # 复制环境变量示例文件
    cp .example.env .env
    # 编辑 .env 文件，配置以下关键参数：
    vi .env
    ```
    *   `PORT`: 应用运行的端口号（默认 `3000`）。
    *   `MONGODB_URI`: 你的 MongoDB 连接字符串（格式如：`mongodb://admin:password@mongodb:27017/deviceStats?authSource=admin`）。
4.  **启动应用**
    项目提供了多种启动方式，**推荐使用 PM2** 以守护进程运行：
    ```bash
    # 使用 PM2 启动应用（进程守护）
    npm run pm2

    # 使用 PM2 启动但不作为守护进程（当前终端关闭则应用停止）
    npm run pm2-no-daemon

    # 直接使用 Node.js 启动（用于开发或测试）
    npm run test
    # 或直接运行
    node index.js
    ```
    确保你的防火墙或安全组已开放 `PORT` 中设置的端口。

5. (可选)进入线上管理后台进一步设置  
