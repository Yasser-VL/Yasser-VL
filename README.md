# Hi, I'm Yasser 👋

**Network and distributed-systems engineer with a full-stack background.**
Master's degree in Networks and Distributed Systems, Université Constantine 2 (Algeria).

I build systems that stay fast and reliable when the network doesn't: adaptive edge-cloud inference, microservice backends and the web applications that sit on top of them.

Open to junior full-stack and distributed-systems roles, remote or in Algeria.

---

## Featured work

### [NeuroEdgeFlow](https://github.com/Yasser-VL/NeuroEdgeFlow): adaptive edge-cloud inference (Master's thesis)

A system that decides at runtime whether to run real-time object detection on an edge device or offload it to the cloud, based on live network and device telemetry.

- **Edge:** NVIDIA Jetson TX2 · **Cloud:** RTX 4090 with Triton Inference Server · linked over a WireGuard VPN
- **Decision module:** rule-based heuristic over seven telemetry signals plus an XGBoost classifier (AUC 0.927), with SHAP for explainability and about 19 ms decision overhead
- **Model and transport:** YOLOv5su, TensorRT, gRPC
- **Observability:** Prometheus, Grafana, Pushgateway, custom Jetson exporters, Docker, and NetEm for network emulation

| Mode | Throughput | Latency |
|---|---|---|
| Always cloud | 4.4 FPS | 195.3 ms |
| **Adaptive** | **11.7 FPS** | **51.4 ms** |
| Always edge | 29.6 FPS | 50 ms |

The adaptive policy delivers **+164.7% throughput over always-cloud** at roughly a quarter of the latency, while sending less data to the cloud.

### Projects on this profile

| Project | What it is | Stack |
|---|---|---|
| [**Ecommerce-Microservices**](https://github.com/Yasser-VL/Ecommerce-Microservices) | E-commerce backend as six microservices behind an Nginx gateway, with JWT auth and Redis pub/sub events | FastAPI, Docker Compose, Redis, Nginx |
| [**Mongodb-Query-Lab**](https://github.com/Yasser-VL/Mongodb-Query-Lab) | Interactive MongoDB training lab: query and aggregation playground, tutorial and quiz over a sample dataset | Node.js, Express, MongoDB |
| [**Attendance-Management**](https://github.com/Yasser-VL/Attendance-Management) | Attendance-management platform with role-based accounts for students, teachers and department heads | Django, DRF, MySQL |

---

## Skills

| Area | Tools |
|---|---|
| **Distributed systems and cloud** | Microservices, API gateways, pub/sub messaging, Docker, Docker Compose, Triton Inference Server, WireGuard |
| **Edge AI and ML** | YOLO, TensorRT, Jetson, XGBoost, SHAP, gRPC |
| **Observability** | Prometheus, Grafana, Pushgateway, custom exporters |
| **Back end** | Python, FastAPI, Django, Django REST Framework, Node.js, Express |
| **Data** | MongoDB (aggregation pipelines, schema validation), MySQL, SQLite, Redis |
| **Front end** | HTML, CSS, JavaScript, EJS templates |
| **Practices** | Git, REST API design, JWT authentication, rate limiting, network emulation and benchmarking |

[![My Skills](https://skillicons.dev/icons?i=aws,c,css,django,docker,dynamodb,eclipse,elasticsearch,fastapi,firebase,gcp,git,grafana,haskell,html,java,js,kafka,kubernetes,linux,mongodb,mysql,nginx,nodejs,postgres,postman,prometheus,pycharm,raspberrypi,redis,yarn)](https://skillicons.dev)
---

## Currently

Growing toward cloud engineering: containers, infrastructure and the tooling around them.
