# MySQL DBA 运维实战手册

![MySQL](https://img.shields.io/badge/MySQL-8.0-%234479A1) ![Shell](https://img.shields.io/badge/Shell-Bash-%234EAA25) ![License](https://img.shields.io/badge/License-MIT-blue)

> 专业MySQL数据库管理员工具集，涵盖Linux运维、备份恢复、高可用架构等核心技能

## 📚 目录
- [MySQL DBA 运维实战手册](#mysql-dba-运维实战手册)
  - [📚 目录](#-目录)
  - [🛠 技术能力矩阵](#-技术能力矩阵)
    - [Linux系统管理](#linux系统管理)
    - [MySQL核心技能](#mysql核心技能)
  - [⚡ 项目功能](#-项目功能)
    - [1. 自动化备份系统](#1-自动化备份系统)
    - [2. 多实例管理](#2-多实例管理)
  - [🚀 快速部署](#-快速部署)
  - [✨ 备份恢复示例](#-备份恢复示例)
  - [📊 监控方案](#-监控方案)
  - [🤝 贡献指南](#-贡献指南)
  - [📜 License](#-license)

## 🛠 技术能力矩阵

### Linux系统管理
```bash
# 磁盘空间分析
df -h | grep mysql
# 进程资源监控
top -p $(pgrep mysqld)
```

### MySQL核心技能
| 模块               | 关键能力                               |
|--------------------|----------------------------------------|
| 安装配置           | 源码编译/YUM部署/多实例管理            |
| 备份恢复           | XtraBackup全量+增量/mysqldump逻辑备份  |
| 高可用             | 主从复制(GTID)、MHA、读写分离          |
| 性能优化           | 索引调优/参数优化/慢查询分析           |

## ⚡ 项目功能

### 1. 自动化备份系统
```bash
#!/bin/bash
# 分表备份示例
for table in $(mysql -e "SHOW TABLES LIKE 'user_%'" -N)
do
    mysqldump dbname $table > /backup/${table}_$(date +%F).sql
done
```

### 2. 多实例管理
```ini
# configs/multi_instance.cnf
[mysqld@replica1]
datadir = /var/lib/mysql-replica1
port    = 3307
server-id = 2
```

## 🚀 快速部署
1. 克隆仓库：
```bash
git clone https://github.com/xinru0110/2025mysql
```
2. 初始化环境：
```bash
cd scripts && ./init_env.sh
```

## ✨ 备份恢复示例
**场景**：从XtraBackup全备+binlog恢复
```sql
-- 恢复全量备份
innobackupex --apply-log /backup/full/
innobackupex --copy-back /backup/full/

-- 应用binlog增量
mysqlbinlog --start-datetime="2024-01-01 00:00:00" binlog.000123 | mysql -u root
```

## 📊 监控方案
**关键指标采集**：
```python
# monitor/collect.py
def get_repl_lag():
    lag = mysql.query("SHOW SLAVE STATUS").Seconds_Behind_Master
    return 0 if lag is None else lag
```

## 🤝 贡献指南
1. 提交Issue描述问题
2. Fork仓库并创建特性分支
3. 提交Pull Request时附带：
   - 测试用例
   - 文档更新

## 📜 License
[MIT](LICENSE) © 2024 xinru0110
