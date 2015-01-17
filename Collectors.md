## 0.1 Release

Below is the list of collectors targeted for the 0.1 release.

| Name | Type | Description | Linux | Windows |
| ---- | ---- | ----------- | :---: | :-----: |
| cpu | input | percentage of cpu usage by core | X | X |
| diskspace | input | used, free, and other diskspace values in bytes | X | X |
| diskusage | input | read/writes per second | X | |
| loadavg | input | cpu load | X | |
| memory | input | memory stats | X | X |
| network | input | tx/rx bytes per second | X | |
| processes | input | process counts by type | X | |
| internal | input | stats on the sysminerd process itself | X | X |
| graphite | output | https://github.com/graphite-project/carbon output plugin | X | X |
| http_api | output | http endpoint for querying stats on sysminerd and the collectd metrics | | |
| redis | input | http://redis.io/ stats | X | X |
| memcached | input | http://memcached.org/ stats | | |
| mysql | input | http://www.mysql.com/ stats | | |
| elasticsearch | input | http://www.elasticsearch.org/ cluster stats | | |
| nginx | input | http://nginx.org/ stats | | |
| unicorn | input | https://github.com/defunkt/unicorn rails stats | | |

## 0.2 Release

| Name | Type | Description | Linux | Windows |
| ---- | ---- | ----------- | :---: | :-----: |
| statsd | input | support for https://github.com/etsy/statsd/ protocol | | |
| mongodb | input | support for http://www.mongodb.org/ stats | | |
| PostgreSQL | input | support for http://www.postgresql.org/ stats | | |
| apache | input | support for http://httpd.apache.org/ stats | | |
| haproxy | input | support for http://www.haproxy.org/ stats | | |
| influxdb | output | http://influxdb.com/ support | | |

## 0.3 Release

Add OSX Support for various collectors

## 0.4 Release

TBD