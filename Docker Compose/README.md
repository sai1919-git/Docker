### what is docker compose?
    Docker Compose is used to run multiple containers together using one YAML file.
    Instead of running many docker run commands, you define everything once and run:
    ```bash
    docker compose up
    ```
### What is docker-compose.yml?
   It is a configuration file where you define:
   Containers (services)
   Images
   Ports
   volumes
   envirnment variables

### Common Docker Compose Commands
```bash
   docker compose up
   docker compose up -d
   docker compose down
   docker compose ps
   docker compose logs
   docker compose restart
   ```

### docker-compose structure
```bash
  version: "3.9"
  services:
   service_name:
     image: image_name
     ports:
       - "host:container"
 ```
### docker-compose.yaml
  ```bash
   version: "3.9"

 services:
   web:
     image: nginx
     ports:
       - "8080:80"
      ```
      ```bash
      docker compose up -d
      ```
      Access
      ```bash
      http://localhost:8080

      ```
      

