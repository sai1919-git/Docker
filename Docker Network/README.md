## what is docker networking?
 Docker networking allows containers to communicate with Other containers,The Docker host,External networks.
 Docker creates virtual networks to isolate and control traffic between containers.

## Types of Docker Networks
Bridge (default):
   Default network for containers
   Containers get private IPs
   Containers can talk to each other using IP or container name
   NAT is used to access external networks
   ```bash
   docker network ls
   docker network inspect bridge
   docker run -d --name app1 nginx
   docker run -d --name app2 nginx
   ```
 Host:
 Container shares host’s network stack
 No separate IP for container
 Very fast (no NAT)
   ```bash
   docker run --network host nginx
  ```
user-defined network:
   it enables us to creatw our own netwok
   ```bash
   docker network create my-bridge
   docker run -d --name web --network my-bridge nginx
   docker run -d --name api --network my-bridge nginx
   ```
None: 
  Container has no network access
  Completely isolated
  ```bash
  docker run --network none nginx
  ```
