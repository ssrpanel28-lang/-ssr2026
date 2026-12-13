# SSR 多用户一键脚本

## 安装（CentOS）
```bash
sudo -i
yum update -y && yum install curl wget -y
wget -N --no-check-certificate https://raw.githubusercontent.com/ssrpanel28-lang/-ssr2026/main/hasan.sh && chmod +x hasan.sh && bash hasan.sh
```
私有仓库拉取需带 GitHub 令牌（不要把令牌提交到仓库）。

## BBR 加速
```bash
wget -N --no-check-certificate https://raw.githubusercontent.com/chiakge/Linux-NetSpeed/master/tcp.sh && chmod +x tcp.sh && ./tcp.sh
```

脚本来源：ComeBey/more-user-ssr（hasan.sh），执行前请先做服务器快照。
