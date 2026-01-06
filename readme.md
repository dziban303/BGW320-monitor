# BGW320 monitor

Might get around to writing this.

`fetch.py` looks for the router at 192.168.1.254. If you have yours set to a different IP, you can change it in `config.ini`.

Seems you need to run `fetch.py`, which gets the stats from the router and writes them to the sql database. Then run `chart.sh` which will create the html pages with the graphs using the sql database.

## Things to add

1. Dockerize this
1. run fetch.py and chart.sh with cron?
1. Prometheus integration 
1. MQTT integration to ingest into home assistant