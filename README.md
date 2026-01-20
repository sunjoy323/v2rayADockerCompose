# v2rayA Docker Compose 多实例部署

使用 Docker Compose 快速部署多个 v2rayA 实例，实现多代理需求。

## 目录结构

```
v2rayA/
├── docker-compose.yml         # Linux 全局透明代理模式
├── docker-compose-bridge.yml  # 非透明代理模式（推荐）
├── README.md                  # 本说明文档
└── data/                      # 配置数据目录（自动创建）
    ├── 01/ ~ 10/              # 各实例的配置目录
```

## 文件说明

| 文件 | 说明 | 适用系统 |
|------|------|---------|
| `docker-compose.yml` | 全局透明代理模式（host网络） | 仅 Linux |
| `docker-compose-bridge.yml` | 非透明代理模式（bridge网络） | Linux / macOS / Windows |

---

## 实例分组说明

配置文件预置了 **10个实例**，通过 `profiles` 分成3组，按需启动：

| Profile | 包含实例 | 数量 | 说明 |
|---------|---------|------|------|
| `basic` | 01-03 | 3个 | 基础组，日常够用 |
| `extra` | 04-05 | 2个 | 扩展组 |
| `more` | 06-10 | 5个 | 更多实例 |
| `all` | 01-10 | 10个 | 全部实例 |

---

## 快速开始（5分钟上手）

### 前置条件

确保已安装 Docker 和 Docker Compose：

```bash
# 检查 Docker 是否安装
docker --version

# 检查 Docker Compose 是否安装
docker compose version
```

### 第一步：启动实例

**方式1：启动指定数量的实例（推荐）**

```bash
# 只启动3个实例（basic组：01-03）
docker compose -f docker-compose-bridge.yml --profile basic up -d

# 启动5个实例（basic + extra组：01-05）
docker compose -f docker-compose-bridge.yml --profile basic --profile extra up -d

# 启动全部10个实例
docker compose -f docker-compose-bridge.yml --profile all up -d
```

**方式2：只启动指定的某几个实例**

```bash
# 只启动实例01和实例05
docker compose -f docker-compose-bridge.yml up -d v2raya-01 v2raya-05
```

**Linux用户（需要全局透明代理）：**

```bash
# 去掉 -f docker-compose-bridge.yml 即可
docker compose --profile basic up -d
```

### 第二步：访问管理面板

启动成功后，打开浏览器访问对应端口：

| 实例 | 管理面板 | SOCKS5代理 | HTTP代理 |
|------|---------|-----------|---------|
| 01 | http://localhost:2017 | 20170 | 20171 |
| 02 | http://localhost:2018 | 20173 | 20174 |
| 03 | http://localhost:2019 | 20176 | 20177 |
| 04 | http://localhost:2020 | 20179 | 20180 |
| 05 | http://localhost:2021 | 20182 | 20183 |
| 06 | http://localhost:2022 | 20185 | 20186 |
| 07 | http://localhost:2023 | 20188 | 20189 |
| 08 | http://localhost:2024 | 20191 | 20192 |
| 09 | http://localhost:2025 | 20194 | 20195 |
| 10 | http://localhost:2026 | 20197 | 20198 |

### 第三步：首次配置

1. 首次访问会提示创建管理员账号，设置用户名和密码
2. 登录后点击「导入」添加订阅链接或节点
3. 选择节点后点击左上角「启动」按钮

---

## 常用操作命令速查

### 启动实例

```bash
# 启动 basic 组（3个实例）
docker compose -f docker-compose-bridge.yml --profile basic up -d

# 启动 basic + extra 组（5个实例）
docker compose -f docker-compose-bridge.yml --profile basic --profile extra up -d

# 启动全部（10个实例）
docker compose -f docker-compose-bridge.yml --profile all up -d

# 只启动某个具体实例
docker compose -f docker-compose-bridge.yml up -d v2raya-01
```

### 停止实例

```bash
# 停止所有已启动的实例
docker compose -f docker-compose-bridge.yml --profile all down

# 停止某个具体实例
docker compose -f docker-compose-bridge.yml stop v2raya-03
```

### 查看状态

```bash
# 查看所有容器状态
docker compose -f docker-compose-bridge.yml ps -a

# 查看容器资源占用
docker stats

# 查看某个实例的日志
docker compose -f docker-compose-bridge.yml logs v2raya-01

# 实时查看日志（按 Ctrl+C 退出）
docker compose -f docker-compose-bridge.yml logs -f v2raya-01
```

### 重启和更新

```bash
# 重启某个实例
docker compose -f docker-compose-bridge.yml restart v2raya-01

# 更新镜像并重启
docker compose -f docker-compose-bridge.yml pull
docker compose -f docker-compose-bridge.yml --profile basic up -d

# 删除旧的无用镜像（释放磁盘空间）
docker image prune
```

---

## 多实例使用指南

### 什么是多实例？

多实例就是在一台机器上运行多个独立的 v2rayA，每个实例：
- 有独立的管理面板（不同端口）
- 有独立的代理端口
- 有独立的配置和订阅
- 可连接不同的节点

**使用场景举例：**
- 实例01：连接香港节点，用于看视频
- 实例02：连接日本节点，用于打游戏
- 实例03：连接美国节点，用于访问特定网站

### 如何使用多个代理？

#### 方法1：浏览器代理切换（推荐）

1. 安装浏览器扩展（推荐 [SwitchyOmega](https://github.com/nicealx/niceal-SwitchyOmega)）
2. 添加多个代理配置：
   - 香港线路：SOCKS5 `127.0.0.1:20170`
   - 日本线路：SOCKS5 `127.0.0.1:20173`
   - 美国线路：SOCKS5 `127.0.0.1:20176`
3. 根据需要一键切换不同的代理

#### 方法2：不同应用使用不同代理

- Chrome 使用 `127.0.0.1:20171`（HTTP代理）
- Telegram 使用 `127.0.0.1:20173`（SOCKS5代理）
- 终端使用：
  ```bash
  export https_proxy=http://127.0.0.1:20174
  export http_proxy=http://127.0.0.1:20174
  ```

---

## 数据持久化

各实例配置数据存储在 `./data/` 目录下：

```
data/
├── 01/    # 实例01配置
├── 02/    # 实例02配置
├── ...
└── 10/    # 实例10配置
```

### 备份配置

```bash
cp -r data/ data_backup_$(date +%Y%m%d)/
```

### 恢复配置

```bash
cp -r data_backup_20240101/ data/
docker compose -f docker-compose-bridge.yml --profile basic restart
```

---

## 常见问题

### Q: 启动失败，提示端口被占用？

检查端口占用：

```bash
# Linux/macOS
netstat -tlnp | grep 2017

# Windows PowerShell
netstat -ano | findstr 2017
```

解决：修改 docker-compose 文件中冲突的端口号

### Q: 容器启动了但无法访问管理面板？

1. 检查容器状态：`docker compose -f docker-compose-bridge.yml ps`
2. 检查防火墙是否放行端口
3. 确认访问地址正确

### Q: 代理不生效？

1. 确认面板中已启动（显示绿色「正在运行」）
2. 确认选择了可用的节点
3. 测试代理：
   ```bash
   curl -x socks5://127.0.0.1:20170 https://www.google.com
   ```

### Q: 如何只用2个实例？

直接指定启动即可：

```bash
docker compose -f docker-compose-bridge.yml up -d v2raya-01 v2raya-02
```

---

## 注意事项

1. **首次使用**：每个实例首次访问都需要单独设置管理员账号
2. **端口规划**：已预分配好端口，无需手动修改
3. **资源占用**：每个实例约占用 50-100MB 内存
4. **数据隔离**：各实例的配置完全独立，订阅和节点不共享
5. **安全提醒**：公网服务器建议设置防火墙仅允许信任IP访问管理面板
