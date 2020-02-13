# Visualization setup on Jellyfish

***

## Intro

VIZ has been set up on the jellyfish.argo.grnet.gr server under the `/root/viz/` directory with the following files.
### files
* `docker-compose.yml` Spawning the specified containers with `docker-compose up -d` 
* `nginx/nginx.conf` This conf is mounted to the default.conf file inside the nxing server of the viz service.

**!** Find files at  [sdc-visualization repo](https://github.com/openearth/sdc-visualization/)

### mounts
On path `/home/vre/nextcloud_data/` we have the user data and we also have the service data under `/var/visualization_data` both as a bind mount to the rest container.

### Network
The command `docker-compose up -d` will also create a docker network named `viz_deltares` that it will be used by this service's containers.

**Note** To setup an nginx reverse proxy we added the network to the proxy_nginx container.
`docker run -v  /root/cert:/root/cert -v /root/nginx/proxy.conf:/etc/nginx/conf.d/default.conf -p 80:80 -p 443:443 --network="viz_deltares" --name "proxy_nginx"  -d nginx:latest` 

or if the proxy_nginx container is already running execute 

`docker network viz_deltares proxy_nginx`

## Starting Up

`$ cd /root/viz`

`$ docker-compose up -d`
 
## Update Service

`$ cd /root/viz`

`$ docker-compose pull`

`$ docker-compose down && docker-compose up -d`

## Stop Service

`$ cd /root/viz`

`$ docker-compose down`