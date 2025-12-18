# Real Examples

**6 реальных примеров решения Kubernetes проблем**

---

## ПРИМЕР 1: CrashLoopBackOff - Приложение Падает

### Ситуация
```
Status: CrashLoopBackOff
Restarts: 5
```

### Диагностика
```bash
$ kubectl logs myapp-pod --previous

Error: Cannot find required configuration file: /etc/config/app.conf
```

### Анализ
Приложение требует конфиг файл, но он не создан в контейнере.

### Решение
```bash
# Создать ConfigMap с конфигом
kubectl create configmap app-config --from-literal=app.conf='
server:
  port: 8080
  host: 0.0.0.0
database:
  url: postgresql://db:5432
'

# Или просто добавить env переменную
kubectl set env deployment myapp CONFIG_PATH=/etc/config
```

### Проверка
```bash
kubectl get pods -w myapp-pod
# Pod должен перезагрузиться и стать Running
```

---

## ПРИМЕР 2: ImagePullBackOff - Image не Скачивается

### Ситуация
```
Status: ImagePullBackOff
Events: Failed to pull image
```

### Диагностика
```bash
$ kubectl describe pod myapp-pod

Failed to pull image "myregistry.azurecr.io/myapp:latest": 
unauthorized: authentication required
```

### Анализ
Registry требует аутентификацию. Credentials не добавлены.

### Решение
```bash
# Создать secret для registry
kubectl create secret docker-registry regcred \
  --docker-server=myregistry.azurecr.io \
  --docker-username=<username> \
  --docker-password=<password>

# Обновить image name
kubectl set image deployment myapp myapp=myregistry.azurecr.io/myapp:1.0
```

---

## ПРИМЕР 3: Pending - Нет Ресурсов

### Ситуация
```
Status: Pending
Стоит несколько часов
```

### Диагностика
```bash
$ kubectl describe pod myapp-pod

0/3 nodes are available: 3 Insufficient memory

$ kubectl top nodes
NAME    CPU(cores)   MEMORY(bytes)   MEMORY%
node-1  1500m        3900Mi          97%
node-2  900m         2100Mi          52%
node-3  1800m        3950Mi          98%
```

### Анализ
Node'ы перегружены. Запрашиваемые ресурсы никуда не влезают.

### Решение
```bash
# Уменьшить requests
kubectl set resources deployment myapp \
  --requests=memory=256Mi,cpu=100m

# Проверить что pod scheduled
kubectl get pods -o wide myapp-pod
```

---

## ПРИМЕР 4: Running но Не Отвечает

### Ситуация
```
Status: Running
Но curl возвращает Connection refused
```

### Диагностика
```bash
$ kubectl exec -it myapp-pod -- /bin/sh

# Внутри контейнера:
$ netstat -tlnp
tcp   127.0.0.1:8080   LISTEN   1/java
```

### Анализ
Приложение слушает на 127.0.0.1 вместо 0.0.0.0.
Снаружи контейнера не может подключиться!

### Решение
```bash
# Изменить конфигурацию
kubectl set env deployment myapp SERVER_HOST=0.0.0.0

# Или через ConfigMap
kubectl create configmap app-config \
  --from-literal=SERVER_HOST=0.0.0.0 \
  --from-literal=SERVER_PORT=8080
```

### Проверка
```bash
kubectl exec myapp-pod -- netstat -tlnp | grep 8080
# Должно быть: tcp   0.0.0.0:8080
```

---

## ПРИМЕР 5: Сетевые Проблемы

### Ситуация
```
frontend pod пытается подключиться к backend
Но получает Connection refused
```

### Диагностика
```bash
# DNS работает?
$ kubectl exec -it frontend-pod -- nslookup backend-service
Name:   backend-service.default.svc.cluster.local
Address: 10.0.10.5

# Connectivity есть?
$ kubectl exec -it frontend-pod -- curl http://backend-service:8080
curl: (7) Failed to connect
```

### Анализ
DNS работает, но подключение не проходит. Может быть:
1. Backend pod не работает
2. Network Policy блокирует
3. Неправильный port в service

### Решение
```bash
# Проверить что backend работает
kubectl get pods -l app=backend

# Проверить endpoint'ы
kubectl get endpoints backend-service

# Если Network Policy блокирует - удалить или обновить
kubectl delete networkpolicy <policy-name>
```

---

## ПРИМЕР 6: OOMKilled - Нет Памяти

### Ситуация
```
Pod периодически переходит в OOMKilled
Затем перезагружается
```

### Диагностика
```bash
$ kubectl describe pod myapp-pod

State: OOMKilled
Exit Code: 137

$ kubectl top pod myapp-pod
MEMORY(bytes): 956Mi  ← ЛИМИТ 512Mi!
```

### Анализ
Приложение использует 956Mi, а лимит только 512Mi.
Kubernetes убил контейнер.

### Решение
```bash
# Увеличить лимит памяти
kubectl set resources deployment myapp --limits memory=1Gi

# Или оптимизировать приложение
# Для Java: -Xmx500m
# Для Node.js: --max-memory=500m
```

---

## 📊 Сводная Таблица

| Проблема | Статус | Решение |
|----------|--------|---------|
| Приложение падает | CrashLoopBackOff | Проверить логи, добавить конфиг |
| Image не скачивается | ImagePullBackOff | Добавить credentials для registry |
| Нет места | Pending | Уменьшить requests или добавить node |
| Не отвечает | Running | Проверить порт и конфиг |
| Сеть не работает | Running | Проверить DNS и Network Policies |
| Нет памяти | OOMKilled | Увеличить лимит или оптимизировать |

---

**[[← Home]] • [[Pod States]] • [[Quick Reference]] • [[Troubleshooting Guide]]**
