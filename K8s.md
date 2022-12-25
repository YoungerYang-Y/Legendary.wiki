# Ingress
1. 通过`kubectl get svc -n ingress-nginx`查看端口转发规则
2. 在主机host文件中加入 **WSL的IP 自定义的域名**

# Kuboard_v3可视化工具
```
# 推荐使用docker安装，使用.kube/config文件导入docker desktop集群
docker run -d \
  --restart=unless-stopped \
  --name=kuboard \
  -p 18001:80/tcp \
  -p 10081:10081/tcp \
  -e KUBOARD_ENDPOINT="http://192.168.100.4:18001" \
  -e KUBOARD_AGENT_SERVER_TCP_PORT="10081" \
  -v /root/kuboard-data:/data \
  eipwork/kuboard:v3
```