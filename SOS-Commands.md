# SOS COMMANDS - КОГДА ВСЁ УПАЛО

**Первые команды которые нужно запустить в экстренной ситуации**

---

## 🆘 ПОД НЕ РАБОТАЕТ - ЧТО ДЕЛАТЬ?

### Первые 30 Секунд

```bash
# 1. Есть ли pod?
kubectl get pods -n production

# 2. Его статус?
kubectl get pods -n production -o wide

# 3. В чем проблема?
kubectl describe pod <pod-name> -n production
# СМОТРИ Events - там ответ!

# 4. Логи
kubectl logs <pod-name> -n production --tail=50
```

---

## 🔥 POD ПОСТОЯННО ПЕРЕЗАГРУЖАЕТСЯ

### CrashLoopBackOff

```bash
# Смотри старые логи (до краша)
kubectl logs <pod> --previous -n production

# Полная диагностика
kubectl describe pod <pod> -n production
# Events секция

# Если ошибка в логах - она там
# Её название может быть:
# - Exit code 1
# - Cannot find file
# - Connection refused
# - Out of memory
```

### Быстрое Решение

```bash
# Перезагрузить pod (новый создаст Deployment)
kubectl delete pod <pod> -n production

# Смотреть как он стартует
kubectl get pods -n production -w
```

---

## 🖼️ IMAGE НЕ СКАЧИВАЕТСЯ

### ImagePullBackOff

```bash
# Проверить событие
kubectl describe pod <pod> -n production
# Events: Failed to pull image

# Возможные причины:
# 1. Неправильное имя image
# 2. Нет credentials
# 3. Registry недоступна

# Быстрое решение:
kubectl set image deployment <name> <container>=docker.io/image:tag -n production

# Если нужны credentials:
kubectl create secret docker-registry regcred \
  --docker-server=registry.example.com \
  --docker-username=user \
  --docker-password=pass
```

---

## ⏳ POD ВИСИТ В PENDING

### Нет Ресурсов

```bash
# Проверить на каких node'ах есть место
kubectl top nodes
kubectl describe nodes

# Если нет места - удалить ненужные pod'ы
kubectl delete deployment old-app -n production

# Или уменьшить requests
kubectl set resources deployment <name> \
  --requests=memory=256Mi,cpu=100m \
  -n production
```

---

## 🌐 POD РАБОТАЕТ НО НЕ ОТВЕЧАЕТ

### Running но Connection Refused

```bash
# Зайти в контейнер
kubectl exec -it <pod> -n production -- /bin/sh

# Проверить что работает
ps aux                  # процессы?
netstat -tlnp          # слушает порт?
curl localhost:8080    # отвечает?

# Выход
exit
```

### Типичная Проблема

Приложение слушает на `127.0.0.1:8080` вместо `0.0.0.0:8080`

```bash
# Решение:
kubectl set env deployment <name> SERVER_HOST=0.0.0.0 -n production

# Проверка
kubectl exec <pod> -n production -- netstat -tlnp | grep 8080
```

---

## 🚀 БЫСТРО ПЕРЕЗАГРУЗИТЬ

```bash
# Вариант 1: Удалить pod (Deployment создаст новый)
kubectl delete pod <pod> -n production

# Вариант 2: Рестарт deployment
kubectl rollout restart deployment/<name> -n production

# Вариант 3: Смотреть статус
kubectl get pods -n production -w
```

---

## 💾 НЕ ХВАТАЕТ ПАМЯТИ

### OOMKilled

```bash
# Проверить использование
kubectl top pod <pod> -n production --containers

# Если больше чем лимит:
kubectl get pod <pod> -n production -o yaml | grep memory

# Увеличить лимит
kubectl set resources deployment <name> --limits memory=1Gi -n production

# Рестарт
kubectl rollout restart deployment/<name> -n production
```

---

## 🔍 ПОЛНАЯ ДИАГНОСТИКА ОДНОЙ КОМАНДОЙ

```bash
# Всё сразу
POD=<pod-name>
NS=production
echo "=== STATUS ===" && \
kubectl get pod $POD -n $NS && \
echo "=== DESCRIBE ===" && \
kubectl describe pod $POD -n $NS && \
echo "=== LOGS ===" && \
kubectl logs $POD -n $NS --tail=20 && \
echo "=== RESOURCES ===" && \
kubectl top pod $POD -n $NS --containers
```

---

## 📊 РЕСУРСЫ CLUSTER'а

```bash
# Все node'ы и их ресурсы
kubectl top nodes

# Детали по node'у
kubectl describe node <node-name>

# Все pod'ы отсортированные по памяти
kubectl top pods -A --sort-by=memory

# Все pod'ы отсортированные по CPU
kubectl top pods -A --sort-by=cpu
```

---

## 🌍 СЕТЕВЫЕ ПРОБЛЕМЫ

```bash
# DNS работает?
kubectl exec -it <pod> -n production -- nslookup kubernetes.default

# Может ли подключиться к другому pod'у?
kubectl exec -it <pod> -n production -- curl http://other-service:8080

# Service существует?
kubectl get svc -n production

# Endpoints есть?
kubectl get endpoints -n production
```

---

## 📝 ФОРВАРД ПОРТА ДЛЯ ТЕСТИРОВАНИЯ

```bash
# Открыть доступ к pod'у локально
kubectl port-forward <pod> 8080:8080 -n production

# Потом в другом терминале:
curl localhost:8080

# Или для service:
kubectl port-forward svc/<service> 8080:8080 -n production
```

---

## 🆘 СОВСЕМ ВСЁ УПАЛО

```bash
# 1. Проверить что есть
kubectl get all -n production

# 2. Статус всех pod'ов
kubectl get pods -A

# 3. События в кластере
kubectl get events -A --sort-by='.lastTimestamp'

# 4. Ресурсы node'ов
kubectl top nodes

# 5. Если node не готов
kubectl get nodes
kubectl describe node <node>
```

---

## ⚡ САМЫЕ ПОЛЕЗНЫЕ FLAGS

```bash
# -w = watch (смотреть в реальном времени)
kubectl get pods -w -n production

# --tail=N = последние N строк логов
kubectl logs <pod> --tail=100 -n production

# -f = follow (live логи)
kubectl logs <pod> -f -n production

# -o wide = больше информации в выводе
kubectl get pods -o wide -n production

# -A = все namespaces
kubectl get pods -A

# --sort-by=field = сортировка
kubectl top pods --sort-by=memory
```

---

## 📚 Полная Документация

- [[Home]] - главная Wiki
- [[Quick-Start]] - начни за 5 минут
- [[Pod-States]] - понять статусы
- [[Real-Examples]] - 6 примеров
- [[Quick-Reference]] - все команды

---

**Запомни: 90% проблем можно решить за 5 минут если знаешь эти команды!**

✅ **[[← Home]]**