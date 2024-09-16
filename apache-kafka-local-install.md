  6  sudo apt -y install openjdk-11-jre
    7  wget https://dlcdn.apache.org/zookeeper/zookeeper-3.8.4/apache-zookeeper-3.8.4-bin.tar.gz
    8  ls
    9  sudo ls /opt/zookeeper
   10  sudo mkdir /opt/zookeeper
   11  sudo mkdir /opt/zookeeper
   12  sudo tar zxvf apache-zookeeper-3.8.4-bin.tar.gz -C /opt/zookeeper --strip-components=1
   13  sudo mkdir -p /opt/zookeeper/data /var/log/zookeeper
   14  sudo cat /opt/zookeeper/conf/zoo.cfg
   15  sudo vim  /opt/zookeeper/conf/zoo.cfg
tickTime = 2000

maxSessionTimeout = 50000

syncLimit = 5

initLimit = 300

autopurge.purgeInterval = 1

autopurge.snapRetainCount = 5

snapCount = 200000

clientPort = 2181

maxClientCnxns = 100

4lw.commands.whitelist=stat

dataDir = /opt/zookeeper/data

dataLogDir = /var/log/zookeeper

   16  sudo cat /opt/zookeeper/conf/zoo.cfg
   17  sudo  useradd -r -c 'Zookeeper service' zookeeper
   18  sudo   chown -R zookeeper:zookeeper /opt/zookeeper /var/log/zookeeper
   19  sudo vim /etc/systemd/system/zookeeper.service

[Unit]

Description=ZooKeeper Service

Documentation=https://zookeeper.apache.org/

Requires=network.target

After=network.target

 

[Service]

Type=forking

User=zookeeper

Group=zookeeper

WorkingDirectory=/opt/zookeeper

ExecStart=/opt/zookeeper/bin/zkServer.sh start

ExecStop=/opt/zookeeper/bin/zkServer.sh stop

ExecReload=/opt/zookeeperbin/zkServer.sh restart

TimeoutSec=30

Restart=on-failure

 

[Install]

WantedBy=default.target

   20  sudo  ls -la  /etc/systemd/system/zookeeper.service
   21  sudo  systemctl daemon-reload
   22  sudo systemctl enable zookeeper --now
   23  sudo   systemctl status zookeeper
   24  ls
   25  wget https://dlcdn.apache.org/kafka/3.8.0/kafka_2.13-3.8.0.tgz
   26  ls
   27  sudo  tar -xzf kafka_2.13-3.8.0.tgz
   28  ls
   29  cd kafka_2.13-3.8.0/
   30  ls
   31  sudo   bin/zookeeper-server-start.sh config/zookeeper.properties
   32  sudo   systemctl status zookeeper
   33  sudo   systemctl stop  zookeeper
   34  sudo   bin/zookeeper-server-start.sh config/zookeeper.properties
   35  sudo bin/kafka-server-start.sh config/server.properties
   36  cd kafka_2.13-3.8.0/
   37  sudo bin/kafka-server-start.sh config/server.properties
