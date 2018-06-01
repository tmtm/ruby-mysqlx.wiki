## Packet capture

run mysqlx_relay:
```
% ruby -I ./lib ./bin/mysqlx_relay 33061 127.0.0.1 33060
```
run mysqlsh in other terminal:
```
% mysqlsh --uri test:hogehoge@127.0.0.1:33061 --ssl-mode=DISABLED
```