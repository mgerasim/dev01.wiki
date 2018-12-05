1. Проверить существующие IP адреса
* ```ip a | grep 'inet'``
2. Проверить использование Network Manager
* ```grep 'NM_CONTROLLED' /etc/sysconfig/network-scripts/ifcfg-eth0```
3. Настроить дополнительный IP адрес
* ```cd /etc/sysconfig/network-scripts```
* ```cp ifcfg-eth0 ifcfg-eth0:0```
* ```cat ifcfg-eth0:0```
* ```DEVICE=eth0:0```
* ```BOOTPROTO=static```
* ```ONBOOT=yes```
* ```IPADDR=194.58.38.8```
* ```NETMASK=255.255.255.0```
4. Поднять созданный интерфейс
* ```ifup eth0:0```