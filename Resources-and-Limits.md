# Resources and Limits

**Понимание и диагностика проблем с ресурсами**

---

## Основные Понятия

### Requests (Запрос)
Минимум ресурсов которые нужны pod'у для работы.
Kubernetes использует это для scheduling pod'а на node.

### Limits (Лимит)
Максимум ресурсов которые может использовать pod.
Если превысит - pod будет убит.

---

## Проверка Текущих Ресурсов

```bash
# Ресурсы pod'ов
kubectl top pods -n <namespace>
kubectl top pods -n <namespace> --containers

# Ресурсы node'ов
kubectl top nodes
kubectl describe node <node-name>

# Requests и Limits в pod'е
kubectl get pod <pod> -n <namespace> -o yaml | grep -A5 "resources:"
```

---

## Проблема: Pending (Нет Ресурсов)

### Диагностика
```bash
$ kubectl describe pod <pod> -n <ns>

Events:
  0/3 nodes are available: 3 Insufficient memory

$ kubectl top nodes
NAME    CPU(cores)   MEMORY(bytes)   MEMORY%
node-1  1500m        3900Mi          97%
node-2  900m         2100Mi          52%
node-3  1800m        3950Mi          98%
```

### Анализ
Node'ы перегружены. Pod не может быть scheduled.

### Решение
```bash
# ВАРИАНТ 1: Уменьшить requests в deployment
kubectl set resources deployment <name> \
  --requests=memory=256Mi,cpu=100m

# ВАРИАНТ 2: Удалить ненужные pod'ы
kubectl delete deployment <old-app>

# ВАРИАНТ 3: Добавить новый node (облачные провайдеры)
# AWS: aws ec2 run-instances ...
# Azure: az vm create ...
# GKE: gcloud compute instances create ...
```

---

## Проблема: OOMKilled (Нет Памяти)

### Диагностика
```bash
$ kubectl describe pod <pod> -n <ns>

State:          OOMKilled
Reason:         OOMKilled
Exit Code:      137

$ kubectl top pod <pod> --containers
NAME                CPU(cores)   MEMORY(bytes)
<pod>               100m         956Mi

$ kubectl get pod <pod> -o yaml | grep -A3 "resources:"
resources:
  limits:
    memory: "512Mi"
  requests:
    memory: "256Mi"
```

### Анализ
Pod использует 956Mi памяти, лимит только 512Mi.
Kubernetes убил контейнер.

### Решение
```bash
# ВАРИАНТ 1: Увеличить лимит памяти
kubectl set resources deployment <name> --limits memory=1Gi

# ВАРИАНТ 2: Увеличить requests
kubectl set resources deployment <name> --requests memory=512Mi

# ВАРИАНТ 3: Отредактировать deployment
kubectl edit deployment <name>
# Найти resources.limits.memory и увеличить

# ВАРИАНТ 4: Оптимизировать приложение
# Java: -Xmx1g (максимум heap)
# Node.js: --max-memory=1000
# Go: GOGC=50 (более агрессивная сборка мусора)
```

---

## Проблема: High CPU Usage

### Диагностика
```bash
$ kubectl top pods -n <namespace>
NAME                CPU(cores)   MEMORY(bytes)
myapp-pod           1500m        100Mi
# ^^^ ПОТРЕБЛЯЕТ 1500m (1.5 CPU)!

$ kubectl get pod <pod> -o yaml | grep cpu
  limits:
    cpu: 500m
# ^^^ ЛИМИТ ТОЛЬКО 500m!
```

### Анализ
Pod потребляет 1500m, а лимит только 500m.

### Решение
```bash
# Увеличить CPU лимит
kubectl set resources deployment <name> --limits cpu=2000m

# Или оптимизировать приложение (может быть infinite loop)
kubectl logs <pod>
# Поискать ошибки в логах
```

---

## Типичные Values

### Для Микросервиса
```yaml
resources:
  requests:
    memory: "128Mi"
    cpu: "100m"
  limits:
    memory: "512Mi"
    cpu: "500m"
```

### Для Web Server
```yaml
resources:
  requests:
    memory: "256Mi"
    cpu: "250m"
  limits:
    memory: "1Gi"
    cpu: "1000m"
```

### Для Database
```yaml
resources:
  requests:
    memory: "2Gi"
    cpu: "1000m"
  limits:
    memory: "4Gi"
    cpu: "2000m"
```

---

## Установка Resources

### Через kubectl
```bash
kubectl set resources deployment myapp \
  --requests=cpu=100m,memory=128Mi \
  --limits=cpu=500m,memory=512Mi
```

### Через YAML
```bash
kubectl edit deployment <name>

# Добавить секцию:
spec:
  containers:
  - name: app
    resources:
      requests:
        memory: "128Mi"
        cpu: "100m"
      limits:
        memory: "512Mi"
        cpu: "500m"
```

---

## Полезные Commands

```bash
# Все pod'ы отсортированные по памяти
kubectl top pods -n <namespace> --sort-by=memory

# Все pod'ы отсортированные по CPU
kubectl top pods -n <namespace> --sort-by=cpu

# Ресурсы всех pod'ов во всех namespace'ах
kubectl top pods -A

# Requests в namespace (сколько зарезервировано)
kubectl describe nodes

# Свободные ресурсы на node'е
kubectl describe node <node-name> | grep -A5 "Allocated resources"
```

---

## Рекомендации

1. **Всегда устанавливай Requests**
   - Для правильного scheduling

2. **Requests не должны быть равны Limits**
   - Оставляй место для пиков

3. **Мониторь использование**
   - `kubectl top pods` для просмотра

4. **Оптимизируй регулярно**
   - Если много free памяти - уменьшай requests

5. **Тестируй load**
   - Проверяй с реальным трафиком

---

**[[← Home]] • [[Pod States]] • [[Quick Reference]]**