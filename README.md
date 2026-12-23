# IT610 Project Monitoring Apache with Uptime Kuma
2026 Fall Project 

## About the Project
I created an IT infrastructure monitoring system using Docker, Uptime Kuma, and Apache. The purpose of this project is to provide IT admins with a centralized platform to monitor web server availability, response times, and server interruptions. I used Docker Compose to deploy both Uptime Kuma and a Apache web server. The Docker volume keeps the monitoring data when the containers are replaced. For this project I have one webpage that serves as an example for the project. 

## Building the Apache Image
I put the webpage in web/index.html and added a file called web/health.txt. health.txt contains the word 200_OK. Uptime Kuma looks for the word each time it check the site. Then in web/Dockerfile copies both files into Apache. 

```dockerfile
  FROM httpd:2.4-alpine
  COPY index.html /usr/local/apache2/htdocs/index.html
  COPY health.txt /usr/local/apache2/htdocs/health.txt
```

## Connecting the containers
I added Apache and Uptime Kuma using docker compose. I named the volume Kuma-Data. The following is in the compose.yaml file. Stores the kuma account that you will be creating and the monitoring settings that will be configured later. Also restarts a service if theres an unexpected exit

```yaml
name: Monitor
services:
  kuma:
    image: louislam/uptime-kuma:2
    restart: unless-stopped
    ports:
      - "127.0.0.1:8080:3001"
    volumes:
      - data:/app/data

  apache:
    build: ./web
    image: apache:project
    restart: unless-stopped
    ports:
      - "127.0.0.1:8081:80"

volumes:
  data:
    external: true
    name: Kuma-data
```
The address 127.0.0.1 limits access to the local computer


| Service | Open in browser | Port inside Docker |
| --- | --- | --- |
| Uptime Kuma | `http://localhost:8080` | 3001 |
| Apache | `http://localhost:8081` | 80 |

# Running the Project
## Prepare the storage
```bash
  docker volume create Kuma-data
  docker volume inspect Kuma-data
```
The first line creates the volume. 
The second line shows its details. 

## Building and starting both containers
```bash
  docker compose up -d --build
  docker compose ps
```
Line 1 builds the Apache image. Also leaves it up running in the background

Line 2 Lists the running services and their port mappings. 

## Setting up the monitors
Open Uptime Kuma from `http://localhost:8080`. Choose SQLite and create an admin account. Then please follow the following to configure the monitors.

| Monitor Name | Type | Settings |
| --- | --- | --- |
| Apache Webpage | HTTP(s) - keyword | URL - `http://apache/health.txt`, keyword - `200_OK`, Interval - `15` |
| Apache listener | TCP Port | Hostname - `apache`, port - `80` Interval - `15` |

Kuma reaches the Apache by its service name on the network. Inside the Kuma container, localhost points back to Kuma itself.  

## Testing the monitors
Start with both monitors showing UP on the dashboard. Please run each test separately and wait for the next check before restoring the service. 

### Test 1 - Changing the website response
```bash
  docker compose exec -T apache sh -c 'echo MAINTENANCE > /usr/local/apache2/htdocs/health.txt'
  curl -i http://localhost:8081/health.txt
```
Apache should return with 200 ok but the keyword will be MAINTENANCE now. So Apache webpage should go `DOWN` and Apache listener will remain `UP`. 

| Command | What is does |
| --- | --- | 
| `exec` | Runs the command inside the running Apache container |
| `-T ` | Skips the terminal |
| `>` | Replaces the contents of the container health.txt file |

Now you can restore the file from your computer.
```bash
  docker compose cp web/health.txt apache:/usr/local/apache2/htdocs/health.txt
```

### Test 2 - Stopping the web server
```bash
  docker compose start apache
  docker compose ps -a
```
The first line stops the web server. The second line will show containers listed, even those containers that are not active. Both Apache monitors will show down on the dashboard. 

```bash
  docker compose start apache
  curl -i http://localhost:8081/health.txt
```
This will start the container again and the Apache will respond with `200_OK`. The dashboard for both monitors should recover. 

## Maintenance
```bash
  docker compose logs --tail 30 apache
  docker compose logs --tail 30 kuma
``` 
In a full blown administrative setting an admin would be reviewing the dashboard on the daily and backing up the monitoring volume before updates. In case there is an issue backing up or if there's an issue connecting to the webpage, an admin will have to review logs in order to see what's going on. 

To end the project just enter the code below. 
```bash
  docker compose down
  docker compose up -d
```

# References
- Uptime Kuma https://github.com/louislam/uptime-kuma
- Apache image https://hub.docker.com/_/httpd
