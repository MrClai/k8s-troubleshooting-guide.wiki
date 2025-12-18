# Pod States

**Понимание всех статусов pod'ов**

---

## CrashLoopBackOff

### Проблема
Приложение стартует но тут же падает. Pod постоянно перезагружается.

### Диагностика
```bash
kubectl logs <pod> -n <ns> --previous
kubectl describe pod <pod> -n <ns>
# Смотри: Exit Code
```

### Типичные Причины
- Приложение требует конфиг файл (не найден)
- Missing environment variable
- Application crash (проверь логи!)
- Неправильная команда в Dockerfile

### Решение
```bash
# Вариант 1: Добавить env переменную
kubectl set env deployment <name> DATABASE_URL=postgresql://... -n <ns>

# Вариант 2: Создать ConfigMap
kubectl create configmap app-config --from-literal=KEY=value

# Вариант 3: Посмотреть полную конфигурацию
kubectl get deployment <name> -o yaml
```

### Проверка
```bash
kubectl get pods -w
# Pod должен перейти в Running
```

---

## ImagePullBackOff

### Проблема
Kubernetes не может скачать image контейнера.

### Диагностика
```bash
kubectl describe pod <pod> -n <ns>
# Смотри Events и Pull error
```

### Типичные Причины
- Неправильное имя image
- Image не существует в registry
- Нет credentials для private registry
- Registry недоступна

### Решение
```bash
# Вариант 1: Проверить image name
kubectl set image deployment <name> <container>=docker.io/library/<image>:tag

# Вариант 2: Добавить credentials
kubectl create secret docker-registry regcred \
  --docker-server=registry.example.com \
  --docker-username=user \
  --docker-password=pass

# Вариант 3: Отредактировать deployment
kubectl edit deployment <name>
```

---

## Pending

### Проблема
Pod не может быть scheduled на node. Стоит в очереди.

### Диагностика
```bash
kubectl describe pod <pod> -n <ns>
kubectl top nodes
kubectl top pods -n <ns>
```

### Типичные Причины
- Недостаточно CPU/Memory на node'ах
- Node'ы не готовы
- PVC не создана
- Node selector не подходит

### Решение
```bash
# Проверить ресурсы node'ов
kubectl top nodes

# Уменьшить requests
kubectl set resources deployment <name> \
  --requests=memory=256Mi,cpu=100m

# Или добавить новый node (облачные провайдеры)
```

---

## Running

### Проблема
Pod работает, но не отвечает на запросы или не работает как надо.

### Диагностика
```bash
# Зайти в контейнер
kubectl exec -it <pod> -n <ns> -- /bin/sh

# Проверить порт
netstat -tlnp | grep 8080

# Проверить подключение
curl localhost:8080
```

### Типичные Причины
- Неправильный порт
- Приложение слушает только localhost (127.0.0.1)
- Health check не проходит
- Network policy блокирует

### Решение
```bash
# Изменить конфигурацию
kubectl set env deployment <name> SERVER_HOST=0.0.0.0

# Или форвард порта для тестирования
kubectl port-forward <pod> 8080:8080
```

---

## Failed

### Проблема
Pod завершил работу с ошибкой.

### Диагностика
```bash
kubectl describe pod <pod>
kubectl logs <pod>
```

### Решение
Проверить логи, найти причину, исправить конфигурацию.

---

## OOMKilled

### Проблема
Pod использует больше памяти чем лимит. K8s убил контейнер.

### Диагностика
```bash
kubectl describe pod <pod>
kubectl top pod <pod> --containers
```

### Решение
```bash
# Увеличить лимит
kubectl set resources deployment <name> --limits memory=1Gi

# Или оптимизировать приложение
```

---

**[[← Home]] • [[Real Examples]] • [[Resources and Limits]]**