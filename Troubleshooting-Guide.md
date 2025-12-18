# Troubleshooting Guide

**Полное руководство по диагностике Kubernetes проблем**

---

## 6 Фаз Диагностики

### ФАЗА 1: Экстренная Диагностика (3-5 минут)

**Первые команды:**

```bash
# 1. Pod существует?
kubectl get pods -n <namespace>

# 2. Какой статус?
kubectl get pods -n <namespace> -o wide

# 3. Описание pod'а
kubectl describe pod <pod> -n <namespace>
# 👈 СМОТРИ EVENTS ВНИЗУ!

# 4. Логи приложения
kubectl logs <pod> -n <namespace>

# 5. Если перезагружался
kubectl logs <pod> -n <namespace> --previous
```

**На что смотреть:**
- Status: какой статус?
- Ready: 0/1 или 1/1?
- Restarts: > 0?
- Events: что произошло?

---

### ФАЗА 2: Классификация по Статусам

**Читай:** [[Pod States]]

---

### ФАЗА 3: На Что Смотреть Первым

#### События в Describe
```bash
kubectl describe pod <pod> -n <ns>
# Events обычно содержат точный ответ почему не работает
```

#### Логи Приложения
```bash
kubectl logs <pod> -n <ns>
kubectl logs <pod> -n <ns> --tail=100 -f
```

#### Конфигурация Pod'а
```bash
kubectl get pod <pod> -n <ns> -o yaml
# Смотри: volume'ы, env vars, лимиты
```

---

### ФАЗА 4: Восстановление Конфигурации

Как экспортировать конфигурацию без доступа к файлам:

```bash
# Экспортировать deployment
kubectl get deployment <name> -n <ns> -o yaml > deployment.yaml

# Экспортировать service
kubectl get svc <name> -n <ns> -o yaml > service.yaml

# Экспортировать configmap
kubectl get configmap <name> -n <ns> -o yaml > configmap.yaml

# Потом можешь отредактировать и применить
kubectl apply -f deployment.yaml
```

---

### ФАЗА 5: Специфические Диагностики

#### Нет Ресурсов?
```bash
kubectl top nodes
kubectl top pods -n <ns>
kubectl describe node <node>
```

#### Сетевые Проблемы?
```bash
kubectl exec -it <pod> -n <ns> -- nslookup kubernetes.default
kubectl exec -it <pod> -n <ns> -- curl http://other-service:8080
kubectl get networkpolicies -n <ns>
```

#### Volume Проблемы?
```bash
kubectl get pvc -n <ns>
kubectl describe pvc <pvc> -n <ns>
```

#### Проблемы с Security?
```bash
kubectl get secrets -n <ns>
kubectl get serviceaccounts -n <ns>
```

---

### ФАЗА 6: Документирование

После того как нашел проблему - документируй:

```
ПРОБЛЕМА: Pod в CrashLoopBackOff
НАЙДЕНО: kubectl logs myapp-pod --previous
ПРИЧИНА: Exit code 1, application requires DATABASE_URL env var
РЕШЕНИЕ: kubectl set env deployment myapp DATABASE_URL=postgresql://...
ПРОВЕРКА: kubectl get pods -w (ждал до Running)
РЕЗУЛЬТАТ: ✅ Pod запущен и работает
```

---

## Алгоритм Диагностики

```
1. kubectl get pods
   ↓
   Есть ли pod?
   ├─ НЕТ → создать или проверить деплой
   └─ ДА ↓
   
2. Какой статус?
   ├─ Pending → проверить ресурсы (ФАЗА 5)
   ├─ CrashLoopBackOff → смотреть логи (ФАЗА 3)
   ├─ ImagePullBackOff → проверить image (ФАЗА 3)
   ├─ Running → проверить отвечает ли (ФАЗА 3)
   └─ Failed → смотреть события (ФАЗА 3)
   
3. kubectl describe pod
   ↓
   Events есть?
   ├─ ДА → там обычно ответ
   └─ НЕТ ↓
   
4. kubectl logs
   ↓
   Есть ли ошибка в логах?
   ├─ ДА → это она!
   └─ НЕТ ↓
   
5. kubectl exec → /bin/sh
   ↓
   Проверить:
   ├─ Процесс запущен? (ps aux)
   ├─ Порт слушает? (netstat -tlnp)
   ├─ Может подключиться? (curl localhost:8080)
   └─ Конфиг есть? (cat /path/to/config)
   
6. Документировать решение
```

---

## Полезные Трюки

### Зайти в контейнер и Проверить

```bash
kubectl exec -it <pod> -- /bin/sh

# Внутри:
ps aux                    # Процессы
ls -la /                  # Файлы
env                       # Env переменные
cat /etc/resolv.conf      # DNS
netstat -tlnp             # Listening ports
curl localhost:8080       # Проверить connectivity
```

### Посмотреть Complete YAML

```bash
kubectl get pod <pod> -o yaml > pod.yaml
# Потом редактировать и применить
```

### Скопировать Файл из Pod'а

```bash
kubectl cp <namespace>/<pod>:/path/to/file ./local/path
```

### Форвард Порта для Тестирования

```bash
kubectl port-forward <pod> 8080:8080
# Потом: localhost:8080
```

---

## SOS Команды

```bash
# Если совсем всё упало
kubectl delete pod <pod> -n <ns>
# Kubernetes создаст новый (если есть deployment)

# Полная диагностика
kubectl describe pod <pod> -n <ns>
kubectl logs <pod> -n <ns>
kubectl logs <pod> -n <ns> --previous
kubectl get pod <pod> -n <ns> -o yaml
kubectl top pod <pod> -n <ns> --containers

# Самый быстрый способ
# Удалить pod и смотреть как он стартует
kubectl delete pod <pod> -n <ns>
kubectl get pods -w -n <ns>  # смотреть в реальном времени
```

---

## Документация

- [[Quick Start]] - Первые 5 минут
- [[Pod States]] - Понять каждый статус
- [[Real Examples]] - 6 реальных примеров
- [[Quick Reference]] - Все команды
- [[Network Troubleshooting]] - Сетевые проблемы
- [[Resources and Limits]] - Ресурсы

---

**[[← Home]]**