# Introduction
Monitoring your application is very important, especially if your application is already running on production. You don't want to make user angry when your application getting slower or even stop working. To prevent this, we can implement some observability in our application to make sure our application is running smoothly in production.
# What is Monitoring?
Monitoring is a process to collect data from application on different metrics to define system health. The monitoring process collect data from the system to check if the system is running as expected.

In monitoring process there are several data that be collected eventually while the system is running.
- Metrics: basically show us about the system performance such as CPU usage, memory, and 
# Implement Monitoring
In this experiment, I already created basic Spring Boot project to be the target of our monitoring. You can clone the repository here. We are gonna monitoring the application using tools such as Prometheus and Grafana.

Prometheus is a tools to record our system performance like CPU usage, latency, traffic, etc. To setup prometheus we need to create yml file that target our system application.
```yml
global:

scrape_interval: 15s # By default, scrape targets every 15 seconds.
# A scrape configuration containing exactly one endpoint to scrape:
# Here it's Prometheus itself.

scrape_configs:
# The job name is added as a label `job=<job_name>` to any timeseries scraped from this config.
	- job_name: 'prometheus'
		# Override the global default and scrape targets from this job every 5 seconds.
		scrape_interval: 5s
		static_configs:
		- targets: [ 'localhost:9090' ]
	  
	- job_name: 'rental-app'
	# Spring Boot application metrics
		scrape_interval: 10s
		metrics_path: /actuator/metrics
		static_configs:
		- targets: [ 'rental-app-backend:8080' ]
```
Grafana, is a visualization tools, in Grafana we can create a dashboard that show our current system performance. This visualization can make it easier to understand what is really happening in our application.

In our system application we need to setup a docker-compose file to run the Prometheus and Grafana images.
```yml
services:
	// prometheus image
	prometheus:
		image: prom/prometheus:latest
		container_name: rental-app-prometheus
		volumes:
			- ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro
			- prometheus_data:/prometheus
		ports:
			- "9090:9090"
		networks:
			- rental-network
		restart: unless-stopped
		command:
			- '--config.file=/etc/prometheus/prometheus.yml'
			  
	// grafana image
	grafana:
		image: grafana/grafana:latest
		container_name: rental-app-grafana
		environment:
			GF_SECURITY_ADMIN_USER: admin
			GF_SECURITY_ADMIN_PASSWORD: admin
			GF_INSTALL_PLUGINS: grafana-piechart-panel
			GF_DASHBOARDS_DEFAULT_HOME_DASHBOARD_PATH: /etc/grafana/provisioning/dashboards/postgres-dashboard.json
		volumes:
			- grafana_data:/var/lib/grafana
			- ./grafana/dashboards:/etc/grafana/provisioning/dashboards:ro
		ports:
			- "3000:3000"
		networks:
			- rental-network
		restart: unless-stopped
		depends_on:
			- prometheus
```
After that we can run the image on docker with command.
```bash
docker compose up -d
```

After the container is running we can go to localhost:3000 to create dashboard in Grafana. We need to login to Grafana by using default account.
```yml
username: admin
password: admin
```


