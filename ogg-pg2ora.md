查看当前lsn 
select pg_current_wal_lsn();

查看lsn对应wal文件
select pg_walfile_name(pg_current_wal_lsn());

查看所有复制槽
select * from pg_replication_slots

查看某个复制槽是否延迟
select * from pg_stat_replication where pid in (select active_pid from pg_replication_slots where slot_name='slot_name');

字段备注
state 当前 WAL 发送方状态。可能的值包括：
   1) startup：该 WAL 发送程序正在启动。
   2) catchup：此 WAL 发送程序的连接待机正在追赶主服务器。
   3) streaming：此 WAL 发送器在其连接的备用服务器赶上主服务器后，正在流式传输更改。
   4) backup：此 WAL 发送器正在发送备份。
   5) stopping：此 WAL 发送器正在停止。

sent_lsn pg_lsn 在此连接上发送的最后一个预写日志位置

write_lsn pg_lsn 该备用服务器写入磁盘的最后一个预写日志位置

flush_lsn pg_lsn 该备用服务器刷新到磁盘的最后一个预写日志位置

sync_state 此备用服务器的同步状态。可能的值包括：
   1) async：此备用服务器是异步的。
   2) potential：此备用服务器现在是异步的，但如果当前同步服务器之一发生故障，则可能变为同步。
   3) sync：此备用服务器是同步的。
   4) quorum：该备用服务器被视为仲裁备用服务器的候选。