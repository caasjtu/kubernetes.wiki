Install following softwares
Docker 1.8.3
tcptrack
kubernetes(git clone)
heapster(git clone)
kubedash(git clone)
Configurations
~/.bashrc
Append following to it
export http_proxy="http://ipads:ipads123@202.120.40.82:7777"
export https_proxy="https://ipads:ipads123@202.120.40.82:7777"
source ~/.bashrc
~/.profile
Append following to it
export PATH="$HOME/kubernetes/cluster/ubuntu/binaries:$PATH"
source ~/.profile
~/kubernetes/cluster/ubuntu/config-default.sh
Modification according to your environment
leave the "proxy" blank
~/kubernetes/cluster/ubuntu/reconfDocker.sh
Add following two lines before DOCKER_OPTS
echo "export http_proxy=http://ipads:ipads123@202.120.40.82:7777" > /etc/default/docker
echo "export https_proxy=https://ipads:ipads123@202.120.40.82:7777" >> /etc/default/docker
Modify ">" to ">>" in the line started with "DOCKER"
find "etcdctl" in the file, insert " --no-sync" behind them, there are two "etcdctl" in the file
~/kubernetes/cluster/download-release.sh
In line 56, change KUBE_VERSION from "1.0.6" to "1.1.2"
~/kubernetes/cluster/validate-cluster.sh
In line 43, replace "...kubectl.sh" with "kubectl
In line 56, replace "...kubectl.sh" with "kubectl"
~/kubernetes/cluster/ubuntu/deployAddons.sh
"In line 23, replace "...kubectl.sh" with "kubectl"
~/kubernetes/cluster/ubuntu/util.sh
In function create-etcd-opts
Change line starts with "-listen-client-urls" to "-listen-client-urls http://127.0.0.1:4001,http://${1}:4001\"
Change line starts with "-advertise-client-urls" to "-advertise-client-urls http://127.0.0.1:4001,http://${1}:4001"
In function provision-master
Change line starts with "create-etcd-opts" to "create-etcd-opts '${MASTER_IP}' "
In the line that contains substring reconfDocker.sh, remove all characters before "FLANNEL_NET"
In function provision-masterandnode
Change line started with "create-etcd-opts" to "create-etcd-opts '${MASTER_IP}' "
In the line that contains substring reconfDocker.sh, remove all characters before "FLANNEL_NET
Comment the line starts with "load-"
Comment the line starts with "create-kubeconfig"
Modification for download binaries
Comment the line starts with "rm -rf" and add the following codes here
echo "binaries already downloaded"
else
"${KUBE_ROOT}/cluster/ubuntu/download-release.sh"
fi
~/kubernetes/cluster/common.sh
Change local variables "kubectl" in every functions to local kubectl="kubectl"
Start kubernetes
Enter directory ~/kubernetes/cluster
KUBERNETES_PROVIDER=ubuntu ./kube-up.sh
KUBERNETES_PROVIDER=ubuntu ./ubuntu/deployAddons.sh
kubectl create -f addons/cluster-monitor/influxdb/
Enter kubedash directory qa
kubectl create -f deploy/kube-config.yaml
Stop kubernetes
Enter directory ~/kubernetes/cluster
KUBERNETES_PROVIDER=ubuntu ./kube-down.sh