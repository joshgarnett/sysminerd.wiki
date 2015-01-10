## 0.1 Release

Below is the list of collectors targeted for the 0.1 release.

| Name | Type | Description | Linux | Windows |
| ---- | ---- | ----------- | :---: | :-----: |
| cpu | input | percentage of cpu usage by core | X | X |
| diskspace | input | used, free, and other diskspace values in bytes | X | X |
| diskusage | input | read/writes per second | X | |
| load | input | cpu load | | |
| memory | input | memory stats | X | X |
| network | input | tx/rx bytes per second | X | |
| processes | input | process counts by type | | |
| graphite | output | https://github.com/graphite-project/carbon output plugin | X | X |
| influxdb | output | http://influxdb.com/ support | | |
| redis | input | http://redis.io/ stats | | |
| memcached | input | http://memcached.org/ stats | | |
| mysql | input | http://www.mysql.com/ stats | | |
| elasticsearch | input | http://www.elasticsearch.org/ cluster stats | | |
| nginx | input | http://nginx.org/ stats | | |
| unicorn | input | https://github.com/defunkt/unicorn rails stats | | |

## 0.2 Release

| Name | Type | Description | Linux | Windows |
| ---- | ---- | ----------- | :---: | :-----: |
| statsd | input | support for https://github.com/etsy/statsd/ protocol | | |

## 0.3 Release

Add OSX Support for various collectors

## 0.4 Release

TBD