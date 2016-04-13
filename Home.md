Welcome to the redis-cluster-manager wiki!

redis cluster manager util

踩过的坑
1、dba在进行集群3.0.5到3.0.6升级的过程中，使用官方脚本发生数据丢失，集群节点挂掉的情况。

支持的操作
add-master 	:[host:port;host2:port2]add master list
add-slave 	:[maser->slave;master2->slave2;...]master->slave
bakup-node 	:[file path]file path to save
benchmark  	:java -cp redis-cluster-util-jar-with-dependencies.jar com.jumei.util.Benchmark key value offset limit threadCount [all|set|get]
check 	:check cluster status
count 	:[keyPattern] count key count use keyPattern
create 	:[maser->slave;master2->slave2;...] create cluster
del 	:[key] del one key
dels 	:[keyPattern] del use keyPattern
del-node 	:[host:port]
del-node-id 	:[node-id]del node use id
export 	:[keyPattern][outputFilePath] use * to export all
exporth 	:[keyPattern][outputFilePath] export one host data, use * to export all
export-keys 	:[key1,key2][outputFilePath]
export-keys-file 	:[input keys file][outputFilePath]
failover 	:[host:port;host2:port2] slave failover
fix-slot-cover 	:[host:port] use one node to fix uncovered slot 
fix-slot-stable 	:clear any importing / migrating state from hash slot
flush 	:use flushall to clean cluster all data (be careful!)
get 	:[key] get a string type value
import 	:[keyPattern][importFilePath] import if key not contains but list use mrege, use * to import all
info 	:(ops,input,output,ram) query db info 
keys 	:query use keyPattern
keysize :count cluster all key
monitor :[sleep second] monitor cluster status
querys 	:query use pattern
reshard 	:[host:port](master) [1-1024;1025-2048](slot range)
raminfo 	:业务内存使用情况分析
set 	:[key][value] set a string type value
others 	:use redis-cli to execute others command(linux only)