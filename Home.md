welcome
使用kubeadm安装kubernetes1.7

guoshz | 2017-10-14 0 Comment
环境
下载kubernetes和安装
1 方案1使用阿里云yum镜像
2 使用国外服务器下载安装包
下载kubernetes镜像
配置kubelet
启动相关组件
创建集群
配置kubectl的kubeconfig
安装flannel
master节点安装验证
node节点安装和加入集群
node节点安装验证
参考
自动化脚本已经上传到github:
https://github.com/zhuchuangang/k8s-install-scripts/tree/master/kubeadm

0 环境

环境：

主机名	IP
k8s-master	172.16.230.199 
k8s-node01	172.16.230.200

关闭防火墙和selinux
systemctl disable firewalld
systemctl stop firewalld
sed -i 's/SELINUX=enforcing/SELINUX=disabled/g' /etc/selinux/config

修改网络配置，这主要是开启桥接相关支持，这个是 flannel 需要的配置，具体是否需要，看自己的网络组件选择的是什么
修改/usr/lib/sysctl.d/00-system.conf,将net.bridge.bridge-nf-call-iptables和net.bridge.bridge-nf-call-ip6tables都改成1
之后修改当前内核状态
echo 1 > /proc/sys/net/bridge/bridge-nf-call-iptables
echo 1 > /proc/sys/net/bridge/bridge-nf-call-ip6tables

1 下载kubernetes和安装

1.1 方案1:使用阿里云yum镜像
配置yum源，由于google被墙，可以使用阿里云搭建的yum源
#docker yum源
cat >> /etc/yum.repos.d/docker.repo <<EOF
[docker-repo]
name=Docker Repository
baseurl=http://mirrors.aliyun.com/docker-engine/yum/repo/main/centos/7
enabled=1
gpgcheck=0
EOF

#kubernetes yum源
cat >> /etc/yum.repos.d/kubernetes.repo <<EOF
[kubernetes]
name=Kubernetes
baseurl=https://mirrors.aliyun.com/kubernetes/yum/repos/kubernetes-el7-x86_64/
enabled=1
gpgcheck=0
EOF

docker安装：
Kubernetes 1.6还没有针对docker 1.13和最新的docker 17.03上做测试和验证，所以这里安装Kubernetes官方推荐的Docker 1.12版本。
#查看docker版本
yum list docker-engine –showduplicates
#安装docker
yum install -y docker-engine-1.12.6-1.el7.centos.x86_64

kubernetes安装：
#查看版本
yum list kubeadm –showduplicates
yum list kubernetes-cni –showduplicates
yum list kubelet –showduplicates
yum list kubectl –showduplicates
#安装软件
yum install -y kubernetes-cni-0.5.1-0.x86_64 kubelet-1.7.2-0.x86_64 kubectl-1.7.2-0.x86_64 kubeadm-1.7.2-0.x86_64

1.2 使用国外服务器下载安装包
使用阿里云美西服务器，配置yum源，使用yumdownloader下载rpm包
配置kubernetes yum源：
cat <<EOF > /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=http://yum.kubernetes.io/repos/kubernetes-el7-x86_64
enabled=1
gpgcheck=0
EOF

下载kubelet kubeadm kubectl kubernetes-cni四个rpm包
yum downgrade kubelet kubeadm kubectl kubernetes-cni

将下载的rpm包上传到指定服务器安装，rpm包安装命令如下：
yum install -y socat
rpm -ivh *.rpm

2 下载kubernetes镜像
通过下面的网址查看依赖镜像的版本号：
https://kubernetes.io/docs/admin/kubeadm/
由于google被墙，将google的官方镜像上传到aliyun，可以直接使用我的阿里云镜像库下载。
registry.cn-hangzhou.aliyuncs.com/guoshz/kubernetes-dashboard-amd64        v1.6.3              691a82db1ecd          139 MB
registry.cn-hangzhou.aliyuncs.com/guoshz/kube-apiserver-amd64              v1.7.2              4935105a20b1          186.1 MB
registry.cn-hangzhou.aliyuncs.com/guoshz/kube-proxy-amd64                  v1.7.2              13a7af96c7e8          114.7 MB
registry.cn-hangzhou.aliyuncs.com/guoshz/kube-controller-manager-amd64     v1.7.2              2790e95830f6          138 MB
registry.cn-hangzhou.aliyuncs.com/guoshz/kube-scheduler-amd64              v1.7.2              5db1f9874ae0          77.18 MB
registry.cn-hangzhou.aliyuncs.com/guoshz/heapster-grafana-amd64            latest              e332ac0969e2          131.5 MB
registry.cn-hangzhou.aliyuncs.com/guoshz/flannel                           v0.8.0-amd64        9db3bab8c19e          50.73 MB
registry.cn-hangzhou.aliyuncs.com/guoshz/k8s-dns-sidecar-amd64             1.14.4              38bac66034a6          41.81 MB
registry.cn-hangzhou.aliyuncs.com/guoshz/k8s-dns-dnsmasq-nanny-amd64       1.14.4              f7f45b9cb733          41.41 MB
registry.cn-hangzhou.aliyuncs.com/guoshz/k8s-dns-kube-dns-amd64            1.14.4              f8363dbf447b          52.36 MB
registry.cn-hangzhou.aliyuncs.com/guoshz/etcd-amd64                        3.0.17              243830dae7dd          168.9 MB
registry.cn-hangzhou.aliyuncs.com/guoshz/heapster-influxdb-amd64           latest              d3fccbedd180          11.59 MB
registry.cn-hangzhou.aliyuncs.com/guoshz/pause-amd64                       3.0                 99e59f495ffa          746.9 kB
registry.cn-hangzhou.aliyuncs.com/guoshz/heapster                          latest              d2d2bfdfb48f          34.49 MB

下面是下载和上传镜像脚本：

#!/bin/bash
set -o errexit
set -o nounset
set -o pipefail

KUBE_VERSION=v1.7.2
KUBE_PAUSE_VERSION=3.0
ETCD_VERSION=3.0.17
DNS_VERSION=1.14.4
HEAPSTER_VERSION=latest
FLANNEL_VERSION=v0.8.0-amd64
DASHBOARD_VERSION=V1.6.3

GCR_URL=gcr.io/google_containers
ALIYUN_URL=registry.cn-hangzhou.aliyuncs.com/guoshz

images=(kube-proxy-amd64:${KUBE_VERSION}
kube-scheduler-amd64:${KUBE_VERSION}
kube-controller-manager-amd64:${KUBE_VERSION}
kube-apiserver-amd64:${KUBE_VERSION}
pause-amd64:${KUBE_PAUSE_VERSION}
etcd-amd64:${ETCD_VERSION}
k8s-dns-sidecar-amd64:${DNS_VERSION}
k8s-dns-kube-dns-amd64:${DNS_VERSION}
k8s-dns-dnsmasq-nanny-amd64:${DNS_VERSION}
heapster:${HEAPSTER_VERSION}
heapster-influxdb-amd64:${HEAPSTER_VERSION}
heapster-grafana-amd64:${HEAPSTER_VERSION}
kubernetes-dashboard-amd64:${DASHBOARD_VERSION}
flannel:${FLANNEL_VERSION})

for imageName in ${images[@]} ; do
  docker pull $GCR_URL/$imageName
  docker tag $GCR_URL/$imageName $ALIYUN_URL/$imageName
  docker push $ALIYUN_URL/$imageName
  docker rmi $GCR_URL/$imageName
done


3 配置kubelet
配置pod的基础镜像
cat > /etc/systemd/system/kubelet.service.d/10-kubeadm.conf <<EOF
[Service]
Environment="KUBELET_KUBECONFIG_ARGS=--kubeconfig=/etc/kubernetes/kubelet.conf --require-kubeconfig=true"
Environment="KUBELET_SYSTEM_PODS_ARGS=--pod-manifest-path=/etc/kubernetes/manifests --allow-privileged=true"
Environment="KUBELET_NETWORK_ARGS=--network-plugin=cni --cni-conf-dir=/etc/cni/net.d --cni-bin-dir=/opt/cni/bin"
Environment="KUBELET_DNS_ARGS=--cluster-dns=10.96.0.10 --cluster-domain=cluster.local"
Environment="KUBELET_AUTHZ_ARGS=--authorization-mode=Webhook --client-ca-file=/etc/kubernetes/pki/ca.crt"
Environment="KUBELET_ALIYUN_ARGS=--pod-infra-container-image=registry.cn-hangzhou.aliyuncs.com/guoshz/pause-amd64:3.0"
ExecStart=
ExecStart=/usr/bin/kubelet $KUBELET_KUBECONFIG_ARGS $KUBELET_SYSTEM_PODS_ARGS $KUBELET_NETWORK_ARGS $KUBELET_DNS_ARGS $KUBELET_AUTHZ_ARGS $KUBELET_EXTRA_ARGS $KUBELET_ALIYUN_ARGS
EOF

4 配置docker镜像加速器
主要是配置一些加速器，避免自己下载镜像速度太慢。
阿里的镜像库地址：https://dev.aliyun.com  登录用户名：guoshz@126.com 密码：******.**
sudo tee /etc/docker/daemon.json <<-'EOF'
{
  "registry-mirrors": ["https://r99wb6iu.mirror.aliyuncs.com"]
}
EOF
sudo systemctl daemon-reload


5 启动相关组件
systemctl enable docker
systemctl enable kubelet
systemctl start docker
systemctl start kubelet

这样就完成了主机环境的初始化，如果是使用虚拟机，拷贝3份就可以了。如果是实体机，3台都按照这个步骤来一遍就好了。然后为每一台主机根据类型设置好 HostName，K8S会把 HostName 当做主机标识。
配置完主机后，我们就可以启动我们的 Master 节点了，通常 Master 节点推荐2-3个，本地测试我们就简单一些，一个节点就可以了。

6 创建集群
首先在master上执行init操作,api-advertise-addresses为master ip，pod-network-cidr指定IP段需要和kube-flannel.yml文件中配置的一致（kube-flannel.yaml在下面flannel的安装中会用到）
export KUBE_REPO_PREFIX="registry.cn-hangzhou.aliyuncs.com/guoshz"
export KUBE_ETCD_IMAGE="registry.cn-hangzhou.aliyuncs.com/guoshz/etcd-amd64:3.0.17"
kubeadm init --apiserver-advertise-address=172.16.230.199 --kubernetes-version=v1.7.2 --pod-network-cidr=10.96.0.0/12
执行结果：
[kubeadm] WARNING: kubeadm is in beta, please do not use it for production clusters.
[init] Using Kubernetes version: v1.7.2
[init] Using Authorization modes: [Node RBAC]
[preflight] Running pre-flight checks
[preflight] Starting the kubelet service
[kubeadm] WARNING: starting in 1.8, tokens expire after 24 hours by default (if you require a non-expiring token use --token-ttl 0)
[certificates] Generated CA certificate and key.
[certificates] Generated API server certificate and key.
[certificates] API Server serving cert is signed for DNS names [k8s-node01 kubernetes kubernetes.default kubernetes.default.svc kubernetes.default.svc.cluster.local] and IPs [10.96.0.1 172.16.230.199]
[certificates] Generated API server kubelet client certificate and key.
[certificates] Generated service account token signing key and public key.
[certificates] Generated front-proxy CA certificate and key.
[certificates] Generated front-proxy client certificate and key.
[certificates] Valid certificates and keys now exist in "/etc/kubernetes/pki"
[kubeconfig] Wrote KubeConfig file to disk: "/etc/kubernetes/kubelet.conf"
[kubeconfig] Wrote KubeConfig file to disk: "/etc/kubernetes/controller-manager.conf"
[kubeconfig] Wrote KubeConfig file to disk: "/etc/kubernetes/scheduler.conf"
[kubeconfig] Wrote KubeConfig file to disk: "/etc/kubernetes/admin.conf"
[apiclient] Created API client, waiting for the control plane to become ready
[apiclient] All control plane components are healthy after 140.504534 seconds
[token] Using token: 242b80.86d585ebd6358b08
[apiconfig] Created RBAC rules
[addons] Applied essential addon: kube-proxy
[addons] Applied essential addon: kube-dns

Your Kubernetes master has initialized successfully!

To start using your cluster, you need to run (as a regular user):

  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config

You should now deploy a pod network to the cluster.
Run "kubectl apply -f [podnetwork].yaml" with one of the options listed at:
  http://kubernetes.io/docs/admin/addons/

You can now join any number of machines by running the following on each node
as root:

  kubeadm join --token 242b80.86d585ebd6358b08 172.16.230.199:6443
  记得这行一遍上面的join命令。


7 配置kubectl的kubeconfig
mkdir -p $HOME/.kube
cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
chown $(id -u):$(id -g) $HOME/.kube/config
scp /etc/kubernetes/admin.conf 172.16.230.200:/root/.kube/config


8 安装flannel(master节点)
cd /etc/kubernetes/manifests/flannel
wget https://raw.githubusercontent.com/coreos/flannel/v0.8.0/Documentation/kube-flannel-rbac.yml
wget https://raw.githubusercontent.com/coreos/flannel/v0.8.0/Documentation/kube-flannel.yml
sed -i 's/quay.io\/coreos\/flannel:v0.8.0-amd64/registry.cn-hangzhou.aliyuncs.com\/guoshz\/flannel:v0.8.0-amd64/g' ./kube-flannel.yml
kubectl create -f ./


9 master节点安装验证
通过命令验证：
$kubectl get cs
NAME                 STATUS    MESSAGE              ERROR
scheduler            Healthy   ok                   
controller-manager   Healthy   ok                   
etcd-0               Healthy   {"health": "true"}   


10 node节点安装和加入集群
node的节点需要执行1~5的安装步骤，安装完后执行下面的命令将node的节点加入集群：
export KUBE_REPO_PREFIX="registry.cn-hangzhou.aliyuncs.com/guoshz"
export KUBE_ETCD_IMAGE="registry.cn-hangzhou.aliyuncs.com/guoshz/etcd-amd64:3.0.17"
kubeadm join --token 242b80.86d585ebd6358b08 172.16.230.199:6443 --skip-preflight-checks


11 node节点安装验证
scp /etc/kubernetes/admin.conf 172.16.230.200:/root/.kube/config
通过命令验证：
$kubectl get nodes
NAME         STATUS    AGE       VERSION
k8s-node01   Ready     9h        v1.7.2
k8s-node02   Ready     9h        v1.7.2 

12 安装kubernetes-dashaboard(master节点)
cd /etc/kubernetes/manifests/dashboard/
cat > /etc/kubernetes/manifests/dashboard/kubernetes-dashboard.yaml <<EOF
# Copyright 2015 Google Inc. All Rights Reserved.
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

# Configuration to deploy release version of the Dashboard UI compatible with
# Kubernetes 1.6 (RBAC enabled).
#
# Example usage: kubectl create -f <this_file>

apiVersion: v1
kind: ServiceAccount
metadata:
  labels:
    app: kubernetes-dashboard
  name: kubernetes-dashboard
  namespace: kube-system
---
apiVersion: rbac.authorization.k8s.io/v1beta1
kind: ClusterRoleBinding
metadata:
  name: kubernetes-dashboard
  labels:
    app: kubernetes-dashboard
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
- kind: ServiceAccount
  name: kubernetes-dashboard
  namespace: kube-system
---
kind: Deployment
apiVersion: extensions/v1beta1
metadata:
  labels:
    app: kubernetes-dashboard
  name: kubernetes-dashboard
  namespace: kube-system
spec:
  replicas: 1
  revisionHistoryLimit: 10
  selector:
    matchLabels:
      app: kubernetes-dashboard
  template:
    metadata:
      labels:
        app: kubernetes-dashboard
    spec:
      containers:
      - name: kubernetes-dashboard
        image: registry.cn-hangzhou.aliyuncs.com/guoshz/kubernetes-dashboard-amd64:v1.6.3
        imagePullPolicy: IfNotPresent
        ports:
        - containerPort: 9090
          protocol: TCP
        args:
          # Uncomment the following line to manually specify Kubernetes API server Host
          # If not specified, Dashboard will attempt to auto discover the API server and connect
          # to it. Uncomment only if the default does not work.
          # - --apiserver-host=http://172.16.230.199:8080
        livenessProbe:
          httpGet:
            path: /
            port: 9090
          initialDelaySeconds: 30
          timeoutSeconds: 30
      serviceAccountName: kubernetes-dashboard
      # Comment the following tolerations if Dashboard must not be deployed on master
      tolerations:
      - key: node-role.kubernetes.io/master
        effect: NoSchedule
---
kind: Service
apiVersion: v1
metadata:
  labels:
    app: kubernetes-dashboard
  name: kubernetes-dashboard
  namespace: kube-system
spec:
  type: NodePort
  ports:
  - port: 80
    targetPort: 9090
  selector:
    app: kubernetes-dashboard
EOF

cat > /etc/kubernetes/manifests/dashboard/kubernetes-dashboard-rbac.yaml <<EOF
kind: ClusterRoleBinding
apiVersion: rbac.authorization.k8s.io/v1beta1
metadata:
  name: dashboard-admin
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin 
subjects:
- kind: ServiceAccount
  name: default
  namespace: kube-system
EOF

kubectl create -f ./

12 用下面的命令，获取到对应端口号。主要是看 NodePort: <unset> 31867/TCP这样的内容。然后使用http://NodeIp:NodePort访问就可以了，其中 NodeIp 为 Master 或者 Node 的 IP，NodePort为NodePort的端口。
kubectl describe --namespace kube-system service kubernetes-dashboard

13 安装heapster插件(master节点)
cd /etc/kubernetes/manifests/heapster
wget https://raw.githubusercontent.com/kubernetes/heapster/master/deploy/kube-config/influxdb/grafana.yaml
wget https://raw.githubusercontent.com/kubernetes/heapster/master/deploy/kube-config/rbac/heapster-rbac.yaml
wget https://raw.githubusercontent.com/kubernetes/heapster/master/deploy/kube-config/influxdb/heapster.yaml
wget https://raw.githubusercontent.com/kubernetes/heapster/master/deploy/kube-config/influxdb/influxdb.yaml
修改这四个文件对应的image项为我们自己的image目录registry.cn-hangzhou.aliyuncs.com/guoshz/flannel等
kubectl create -f ./

14 最后查看安装结果
[root@node2 heapster]# kubectl get all --all-namespaces
NAMESPACE     NAME                                      READY     STATUS    RESTARTS   AGE
default       po/curl-2716574283-n5bck                  1/1       Running   3          1d
kube-system   po/etcd-node1                             1/1       Running   8          2d
kube-system   po/heapster-244529377-lgnp6               1/1       Running   41         1d
kube-system   po/kube-apiserver-node1                   1/1       Running   8          2d
kube-system   po/kube-controller-manager-node1          1/1       Running   8          2d
kube-system   po/kube-dns-2779746388-9l5hf              3/3       Running   27         2d
kube-system   po/kube-flannel-ds-8zh3j                  2/2       Running   14         1d
kube-system   po/kube-flannel-ds-l6q7z                  2/2       Running   7          1d
kube-system   po/kube-proxy-0ltm8                       1/1       Running   8          2d
kube-system   po/kube-proxy-m20ks                       1/1       Running   3          2d
kube-system   po/kube-scheduler-node1                   1/1       Running   8          2d
kube-system   po/kubernetes-dashboard-61411708-t474h    1/1       Running   1          1d
kube-system   po/monitoring-grafana-973853950-hm91t     1/1       Running   1          1d
kube-system   po/monitoring-influxdb-2535395525-48qg1   1/1       Running   1          1d

NAMESPACE     NAME                       CLUSTER-IP      EXTERNAL-IP   PORT(S)         AGE
default       svc/kubernetes             10.96.0.1       <none>        443/TCP         2d
kube-system   svc/heapster               10.100.38.248   <none>        80/TCP          1d
kube-system   svc/kube-dns               10.96.0.10      <none>        53/UDP,53/TCP   2d
kube-system   svc/kubernetes-dashboard   10.101.172.82   <nodes>       80:30225/TCP    1d
kube-system   svc/monitoring-grafana     10.96.182.114   <none>        80/TCP          1d
kube-system   svc/monitoring-influxdb    10.111.237.56   <none>        8086/TCP        1d

NAMESPACE     NAME                          DESIRED   CURRENT   UP-TO-DATE   AVAILABLE   AGE
default       deploy/curl                   1         1         1            1           1d
kube-system   deploy/heapster               1         1         1            1           1d
kube-system   deploy/kube-dns               1         1         1            1           2d
kube-system   deploy/kubernetes-dashboard   1         1         1            1           1d
kube-system   deploy/monitoring-grafana     1         1         1            1           1d
kube-system   deploy/monitoring-influxdb    1         1         1            1           1d

NAMESPACE     NAME                                DESIRED   CURRENT   READY     AGE
default       rs/curl-2716574283                  1         1         1         1d
kube-system   rs/heapster-244529377               1         1         1         1d
kube-system   rs/kube-dns-2779746388              1         1         1         2d
kube-system   rs/kubernetes-dashboard-61411708    1         1         1         1d
kube-system   rs/monitoring-grafana-973853950     1         1         1         1d
kube-system   rs/monitoring-influxdb-2535395525   1         1         1         1d
[root@node2 heapster]# 







