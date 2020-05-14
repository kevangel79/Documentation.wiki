## Purpose
The health check python script [docker-check.py](https://github.com/SeaDataCloud/vre-config/tree/master/utils/healthcheck/docker-check.py) is a wrapper of the `docker ps` command.
This script will gather periodically (every 5 minutes) for each container it's health status and it will generate a status report in json format.

## Web server configuration
We serve this file via nginx webserver at https://host/healthcheck.json
[sdc-test](https://sdc-test.argo.grnet.gr/healthcheck.json)
[jellyfish](https://jellyfish.argo.grnet.gr/healthcheck.json)

`    
location = /healthcheck.json {
  alias /srv/vre/vre_health.json;
}
`