## Подготовка образа (template) для будущих установок
Для начала подготавливаем образ при помощи hashcorp packer  
https://github.com/mst1711/devops/tree/master/terraform/proxmox  
  
```
make init
make release
```
  
1. В /var/lib/vz/snippets/ кладем файл 
.. настрока конфигов и запуск здесь ..  
  
## Установка Cilium
https://www.talos.dev/v1.4/kubernetes-guides/network/deploying-cilium/