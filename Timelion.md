# Kibana Timeloin(时间序列)
.es(index=metricbeat-*, timefield='@timestamp', metric='max:system.memory.actual.used.bytes').color(orange),
.es(index=metricbeat-*,timefield='@timestamp',metric='max:system.memory.actual.free').color(purple)