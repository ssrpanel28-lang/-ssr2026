# Changelog

## v1.1.0 - 2026-12-13
- 安全：随机用户名/16位强密码/随机端口，默认 aes-256-ctr + auth_aes128_md5 + tls1.2_ticket_auth
- 移除二维码第三方泄露，全部下载启用 HTTPS 证书校验
- 修复算术注入、iptables 幂等、cron 脚本名不一致及多个 exit 1 bug
- CentOS 7 兼容：yum -y、firewalld 同步、libsodium 固定 1.0.18
- LotServer 死链禁用，提示改用 BBR；自更新改从本仓库拉取并备份校验
- 配置文件权限 600；mudb.json 用户数据兼容

## v1.0.27
- 上游原版（ComeBey/more-user-ssr hasan.sh）
