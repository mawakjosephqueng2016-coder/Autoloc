# Monitoring Notes — AutoLoc API

## 1. Monitoring Configuration
- Integrated Spring Boot Actuator.
- Added Micrometer Prometheus registry.
- Exposed the `/actuator/prometheus` endpoint.
- Configured application metrics with the name `autoloc-api`.

## 2. Prometheus
- Configured Prometheus to scrape metrics from the AutoLoc API.
- Target: `host.docker.internal:8081`
- Verified the AutoLoc API target status as UP.

## 3. Docker Compose
- Configured Prometheus and Grafana services.
- Prometheus runs on port 9090.
- Grafana runs on port 3000.

## 4. Grafana Dashboard
Created monitoring visualizations for:
- JVM Memory Usage (`jvm_memory_used_bytes`)
- Process CPU Usage (`process_cpu_usage`)

## 5. Verification
- Confirmed that the AutoLoc API metrics endpoint is accessible.
- Confirmed Prometheus successfully collects application metrics.
- Confirmed Grafana displays the monitoring graphs.

## 6. Conclusion
Prometheus and Grafana are integrated with the AutoLoc API to provide application monitoring and visualization.
