### Update containerd to 1.7.0 (debian)
```
apt install psmisc -y && \
wget https://github.com/containerd/containerd/releases/download/v1.7.0/containerd-1.7.0-linux-amd64.tar.gz && \
tar xvf containerd-1.7.0-linux-amd64.tar.gz && \
systemctl stop kubelet && \
systemctl stop containerd && \
killall -9 containerd-shim-runc-v1 && \
cp ./bin/* /usr/bin/
```
/etc/containerd/config.toml
```
version = 2

[plugins]
  [plugins."io.containerd.grpc.v1.cri"]

    [plugins."io.containerd.grpc.v1.cri".containerd]
      [plugins."io.containerd.grpc.v1.cri".containerd.runtimes]
        [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc]
          runtime_type = "io.containerd.runc.v2"
          #[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
            #SystemdCgroup = true

    [plugins."io.containerd.grpc.v1.cri".cni]
      bin_dir = "/opt/cni/bin"
      conf_dir = "/etc/cni/net.d"

    [plugins."io.containerd.grpc.v1.cri".registry]
      #config_path = "/etc/containerd/conf.d"
      [plugins."io.containerd.grpc.v1.cri".registry.configs]
        [plugins."io.containerd.grpc.v1.cri".registry.configs."reg.betmaster.co".tls]
          cert_file = "/etc/containerd/conf.d/reg.betmaster.co/client.cert"
          key_file = "/etc/containerd/conf.d/reg.betmaster.co/client.key"

  [plugins."io.containerd.internal.v1.opt"]
    path = "/var/lib/containerd/opt"
```
Starting up containerd
```
systemctl start containerd && \
ps ax | grep containerd
```

### Update kubelet
```
wget https://dl.k8s.io/v1.26.2/kubernetes-server-linux-amd64.tar.gz && \
tar -zxvf kubernetes-server-linux-amd64.tar.gz && \
cp ./kubernetes/server/bin/kubelet /usr/bin/kubelet && \
systemctl start kubelet && \
ps ax | grep kubelet
```

### Cleaning up
```
rm -rf ./kubernetes && \
rm -rf ./bin && \
rm kubernetes-server-linux-amd64.tar.gz && \
rm containerd-1.7.0-linux-amd64.tar.gz
```
