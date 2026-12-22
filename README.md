# IT610 Project Monitoring Apache with Uptime Kuma
2026 Fall Project 

## About the Project
I created an IT infrastructure monitoring system using Docker, Uptime Kuma, and Apache. The purpose of this project is to provide IT admins with a centralized platform to monitor web server availability, response times, and server interruptions. I used Docker Compose to deploy both Uptime Kuma and a customized Apache web server. The Docker volume keeps the monitoring data when the containers are replaced. 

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

| Service | Open in browser | Port inside Docker |
| --- | --- | --- |
| Uptime Kuma | `http://localhost:8080` | 3001 |
| Apache | `http://localhost:8081` | 80 |

