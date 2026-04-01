# root-server-0

| servers        | IP          |
|----------------|-------------|
| mail-server    | 10.10.10.3  | 
| web-server-0   | 10.10.10.4  |
| pg-db-server-0 | 10.10.10.11 |

#### Netplan
In order to setup network with netplan
```sh
vim /etc/network/50-init-cloud.yaml
sudo netplan generate
sudo netplan apply
```

#### Client
###### OAG
