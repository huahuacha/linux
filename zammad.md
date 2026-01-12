# 通过Docker部署Zammad，并使其接入ldap

## 准备条件及其用户组

- 操作系统：Linux
- Zammad：Docker Compose 部署
- LDAP：OpenLDAP（Docker，osixia/openldap）
- 数据库：PostgreSQL（Zammad 自带）
Dockerd的管理用户：dockermgr
用户：wxxue

## 1. 给wxxue分配Docker权限

规范规则：可追溯操作，避免使用dockermgr管理员不可溯源   
即可用wxxue进行操作 
```bash
#将wxxue加入Docker组
sudo usermod -aG docker wxxue
#权限生效，重新登录&临时生效
exit & newgrp docker
#权限认证
docker ps
```

## 2. 进入dockermgr账户
>默认用dockermgr进行部署
```bash
su - dockermgr
```
## 3. 部署Zammad具体操作
### 3.1环境的准备
```bash
# 1.在 dockermgr 下建目录并拉官方仓库
## docker-compose.yml 多容器系统的声明式拓扑文件；
mkdir -p ~/zammad && cd ~/zammad
git clone https://github.com/zammad/zammad-docker-compose.git
cd zammad-docker-compose
# 2.按官方 compose 起服务
docker-compose pull
docker-compose up -d
docker-compose ps
```

```bash
#镜像源出问题无法访问
#解决办法之一******配置 Docker镜像加速器
# 1.编辑 Docker daemon 配置
mkdir -p /etc/docker
vim /etc/docker/daemon.json
## 写入
{
  "registry-mirrors": [
    "https://docker.m.daocloud.io",
    "https://mirror.baidubce.com",
    "https://dockerproxy.com"
  ]
}
# 2.重启 Docker
sudo systemctl restart docker
# 3.拉群镜像
docker-compose pull
docker-compose up -d
```
```bash
# Docker 镜像加速器方案不可用
#方法二本地部署docker-image.tar

```
### 3.2 拉取镜像，启动zammad
>有镜像包docker-images.tar操作方式
```bash
#导入镜像
docker load -i zammad-images.tar
#验证
docker images | grep -E "zammad|elastic|postgres|redis|memcached"
#启动 Zammad
cd ~/zammad/zammad-docker-compose
docker-compose up -d
docker-compose ps
```
>启动zammad成功，显示up，等待一会数据库等的初始化
```bash
#等待期间查看日志是否出错
docker-compose logs -f --tail=200
```
# 3.3 访问Zammad
```bash
#服务端口只开22，浏览器不能直接访问
#通过自己电脑连接ssh用户再访问
#powershell
ssh -L 18080:127.0.0.1:8080 wxxue@10.26.14.55
出现[wxxue@mgmt ~]$
http://127.0.0.1:18080
```
# 4.LDAP的接入

## 4.1 创建LDAP的服务器，部署 OpenLDAP


```bash
#在自己本地电脑上预先打包所需要的镜像
docker pull osixia/openldap:1.5.0
docker save -o openldap_1.5.0.tar osixia/openldap:1.5.0

#拷贝到服务器：
scp openldap_1.5.0.tar dockermgr@<server_ip>:~

#在服务器上导入镜像：
docker load -i openldap_1.5.0.tar
```
## 4.2 启动 OpenLDAP 容器
```bash
docker run -d --name openldap \
  -p 1389:389 \
  -p 1636:636 \
  -e LDAP_ORGANISATION="Lab" \
  -e LDAP_DOMAIN="lab.local" \
  -e LDAP_ADMIN_PASSWORD="Admin123!" \
  osixia/openldap:1.5.0
```
## 4.3 验证 LDAP 是否正常
```bash
docker exec -it openldap \
ldapsearch -x -H ldap://localhost:389 -b "" -s base namingContexts
```
期望输出包含：
namingContexts: dc=lab,dc=local

## 4.4 创建 LDAP 测试用户（示例）
管理员 → 集成 → LDAP
```bash
dn: uid=testuser,dc=lab,dc=local
objectClass: inetOrgPerson
objectClass: posixAccount
uid: testuser
cn: testuser
sn: test
givenName: Test
mail: testuser@lab.local
userPassword: test123
uidNumber: 10000
gidNumber: 10000
homeDirectory: /home/testuser
```

## 4.5 Zammad 接入 LDAP

http://<zammad_ip>:<zammad_port>
并按照需求完成配置  
需注意：uid->Login

# 问题及解决
## 问题 1：浏览器无法访问 10.26.14.55:8080
原因：  
- 集群节点不开放 Web 端口  
- 防火墙只允许 SSH (22)
**解决**  
ssh -L 18080:127.0.0.1:8080 wxxue@10.26.14.55

## 问题2：Base DN 下拉没有 dc=lab,dc=local
原因：  
- LDAP 端口填写错误（389 / 1389 混淆）  
解决：  
- Zammad 使用 宿主机端口 1389  
- 使用 ldapsearch 验证 namingContexts

## 问题 3：管理员也无法登录
原因：  
- 管理员账号未 verified  
- 邮箱验证未关闭  
解决：  
- 数据库中将管理员 active=true, verified=true  
- 后台关闭邮箱验证