# Arquitectura del sistema

El sistema recoge datos del servidor, los guarda y los muestra en gráficas.

## Diagrama de arquitectura
```mermaid
graph LR
    A[Servidor con Node Exporter] -->|Recoge datos :9100| B(Prometheus :9090)
    B -->|Consulta PromQL| C[Grafana :3000]
    D[Administrador] -->|Ve las gráficas| C
