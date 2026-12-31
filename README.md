# Arquitectura de 3 capas en Kubernetes

Laboratorio para practicar Deployments, Services, ConfigMap, Secret y PVC, hecho sobre K3s en Rocky Linux.

```
usuario -> Nginx (NodePort) -> backend-service (ClusterIP) -> API simulada
                                                  PostgreSQL (ClusterIP + PVC)
```

**Alcance:** el foco es la infraestructura. La API está **simulada** con `python -m http.server`: responde un texto fijo y **no consulta la base de datos**. Una API real con Flask y Gunicorn conectada a PostgreSQL está en [enterprise-microservices-template](https://github.com/Doxjork86/enterprise-microservices-template).

## Capas

| Capa | Recursos | Réplicas |
| --- | --- | --- |
| Presentación | Nginx como proxy inverso, configurado con un ConfigMap, expuesto con NodePort | 1 |
| Lógica | API simulada, con Service ClusterIP | 2 |
| Datos | PostgreSQL 15, con Service ClusterIP, Secret y PVC | 1 |

- El tráfico entre capas usa el DNS interno del clúster (nombres de Service).
- Si un Pod muere, su Deployment crea otro.
- El PVC conserva los datos de PostgreSQL aunque se recree el Pod.

## Cómo desplegarlo

```bash
kubectl apply -f postgres-stack.yaml
kubectl apply -f backend-stack.yaml
kubectl apply -f frontend-stack.yaml
kubectl get pods,svc
```

Para probarlo, buscar el puerto asignado a `frontend-service` y pedir la página:

```bash
kubectl get svc frontend-service
curl http://IP_DEL_NODO:PUERTO
```

## Limitaciones y mejoras pendientes

- La contraseña de `postgres-stack.yaml` es **de laboratorio y está en texto plano**. En un entorno real el Secret se crea fuera del repositorio.
- Nginx y PostgreSQL tienen una sola réplica, así que no hay alta disponibilidad completa.
- Faltan sondas (liveness y readiness) y límites de recursos.
- Falta reemplazar la API simulada por la real.
