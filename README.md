# ☸️ Migración Cloud Native: Arquitectura de Microservicios en Kubernetes

![Kubernetes](https://img.shields.io/badge/Kubernetes-K3s-blue?logo=kubernetes)
![OS](https://img.shields.io/badge/OS-Rocky%20Linux%208.10-green)
![Architecture](https://img.shields.io/badge/Architecture-3--Tier-orange)

Este proyecto demuestra la migración completa de una arquitectura de microservicios empresariales (Frontend, Backend, Database) hacia un clúster de Kubernetes, aplicando principios de **Alta Disponibilidad (HA)**, **Self-Healing** y **Seguridad por Aislamiento**.

El laboratorio fue diseñado y ejecutado sobre un entorno **Rocky Linux**, demostrando el dominio de los 4 pilares de Kubernetes: Pods, Controllers (Deployments), Networking (Services) y Storage (ConfigMaps/PVCs).

## 🏛️ Topología del Clúster (Diseño Bottom-Up)

La infraestructura se despliega en 3 capas estrictamente separadas, garantizando que el tráfico fluya de manera segura a través del DNS interno de Kubernetes (`CoreDNS`).

### 1. Capa de Datos (Búnker de PostgreSQL)
* **Aislamiento:** Expuesta únicamente a la red interna mediante un Service `ClusterIP`.
* **Persistencia:** Utiliza un `PersistentVolumeClaim` (PVC) para garantizar que los datos sobrevivan a la muerte de los Pods.
* **Seguridad:** Las credenciales de la base de datos se inyectan en memoria RAM mediante el objeto `Secret`, evitando texto plano en los manifiestos.

### 2. Capa de Lógica (API Python/Flask + Gunicorn)
* **Alta Disponibilidad:** Gestionada por un `Deployment` con múltiples réplicas. Si un nodo o contenedor falla, el *Controller Manager* levanta un reemplazo en milisegundos.
* **Conectividad:** Descubre dinámicamente a la base de datos mediante el nombre del servicio interno, eliminando la dependencia de IPs estáticas.

### 3. Capa de Presentación (Nginx Reverse Proxy)
* **Punto de Entrada:** Único componente expuesto al mundo exterior a través de un Service `NodePort` (simulando un LoadBalancer).
* **Configuración Dinámica:** El enrutamiento (`proxy_pass`) se inyecta en caliente dentro del contenedor Nginx utilizando un `ConfigMap`, desacoplando la configuración de la imagen Docker.

---

## 🚀 Guía de Despliegue

Para garantizar el correcto funcionamiento de las dependencias de red, la arquitectura debe levantarse utilizando una estrategia de "Abajo hacia Arriba" (*Bottom-Up*).

### Prerrequisitos
* Un clúster de Kubernetes funcional (ej. K3s, Minikube, EKS).
* Cliente `kubectl` configurado y con acceso al clúster.

### Paso 1: Levantar los Cimientos (Base de Datos)
Despliega los Secretos, el Volumen Persistente (PVC) y el motor PostgreSQL.
```bash
kubectl apply -f postgres-stack.yaml
