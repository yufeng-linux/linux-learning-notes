CentOS 7 PHP网站部署项目总结
📋 项目概述
作者: wyf.linux@foxmail.com
仓库: linux-learning-notes
项目: 在CentOS 7服务器上部署完整的PHP网站环境

本项目成功在CentOS 7服务器上部署了完整的PHP网站环境，解决了从系统配置到应用部署的全流程技术问题。

🎯 技术成果
✅ 已完成的配置
SSH服务配置

配置SSH服务使用2222端口

解决SELinux权限问题

配置防火墙规则

Web服务器环境

安装并配置Nginx 1.20.1

安装PHP 5.4.16和PHP-FPM

配置Nginx与PHP-FPM集成

PHP网站部署

部署完整的PHP网站

配置虚拟主机

确保所有PHP功能正常运行

网络与安全

配置防火墙开放必要端口

解决网络连接问题

配置服务权限和访问控制

🔧 技术栈
操作系统: CentOS 7

Web服务器: Nginx 1.20.1

PHP环境: PHP 5.4.16 + PHP-FPM

数据库: MySQL扩展支持

安全: SELinux + firewalld

🚀 解决的问题
主要技术挑战
SSH连接问题

text
问题: 默认SSH端口连接失败
原因: SSH配置使用非标准端口2222
解决: 配置客户端使用正确端口，设置SELinux权限
Nginx配置冲突

text
问题: PHP文件返回404错误
原因: 多个server块配置冲突
解决: 统一默认server配置，修复语法错误
PHP集成问题

text
问题: PHP脚本无法执行
原因: Nginx与PHP-FPM配置不匹配
解决: 正确配置fastcgi参数和文件路径
权限和网络问题

text
问题: 服务启动失败或连接被拒绝
原因: SELinux限制和防火墙配置
解决: 配置正确的安全策略和端口开放
📁 项目结构
text
/etc/nginx/
├── nginx.conf                 # 主配置文件
└── conf.d/
    └── default.conf           # 网站配置

/usr/share/nginx/php-site/
├── index.php                  # 网站主页
├── db-test.php               # 数据库测试页面
└── guestbook.php             # 留言板功能
🛠️ 关键配置片段
Nginx PHP配置
nginx
location ~ \.php$ {
    try_files $uri =404;
    fastcgi_split_path_info ^(.+\.php)(/.+)$;
    fastcgi_pass 127.0.0.1:9000;
    fastcgi_index index.php;
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    include fastcgi_params;
}
SSH配置
bash
Port 2222
PermitRootLogin no
AllowUsers wyf
📈 学习收获
系统管理技能
Linux服务管理（systemctl）

防火墙配置（firewalld）

SELinux策略管理

用户和权限管理

Web服务技能
Nginx虚拟主机配置

PHP-FPM进程管理

负载均衡和反向代理基础

网站部署和调试

故障排除技能
日志分析和问题定位

网络连接诊断

配置文件语法检查

服务状态监控

🔍 测试验证
所有功能均已测试通过：

✅ SSH远程连接 (端口2222)

✅ PHP网站访问 (http://192.168.200.155)

✅ 动态PHP页面执行

✅ 数据库连接支持

✅ 多用户访问支持

📝 运维命令备忘
服务管理
bash
# 服务状态检查
systemctl status nginx php-fpm sshd

# 服务重启
sudo systemctl restart nginx

# 配置重载
sudo systemctl reload nginx
日志监控
bash
# 实时日志监控
sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/nginx/error.log
sudo journalctl -u php-fpm -f
故障诊断
bash
# 配置语法检查
sudo nginx -t

# 端口监听检查
sudo netstat -tlnp

# 进程状态检查
ps aux | grep nginx
🌟 项目亮点
完整的LEMP栈部署 - 从零开始构建生产级Web环境

安全问题解决 - 成功处理SELinux和防火墙配置

配置优化 - 多轮调试达到最优配置

文档完整 - 详细的故障排除记录和解决方案

🔮 后续扩展建议
性能优化 - 配置Nginx缓存和PHP OPcache

安全加固 - 添加HTTPS支持和安全头配置

监控部署 - 添加日志分析和性能监控

自动化部署 - 使用脚本自动化部署流程

📚 学习资源
项目代码仓库

Nginx官方文档

PHP官方文档

CentOS官方文档

🤝 贡献
欢迎通过以下方式贡献和改进本项目：

Fork 本仓库

创建 Feature 分支

提交更改

推送到分支

创建 Pull Request

项目完成时间: 2025年10月
技术环境: CentOS 7 + Nginx + PHP-FPM
项目状态: ✅ 已完成并稳定运行
作者: wyf.linux@foxmail.com
仓库: linux-learning-notes
