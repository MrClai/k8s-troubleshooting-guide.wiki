# Quick Start

**Начни диагностировать за 5 минут!**

---

## ⚡ Первые 5 Минут

```bash
# 1️⃣ Есть ли pod?
kubectl get pods -n <namespace>

# 2️⃣ Какой статус?
kubectl get pods -n <namespace> -o wide

# 3️⃣ В чем проблема?
kubectl describe pod <pod-name> -n <namespace>
# 👈 Смотри Events внизу!

# 4️⃣ Что в логах?
kubectl logs <pod-name> -n <namespace>

# 5️⃣ Если перезагружался - старые логи
kubectl logs <pod-name> -n <namespace> --previous
```

---

## 📊 Таблица Действий

| Статус | Что Значит | Первое Действие |
|--------|-----------|-----------------|
| **Pending** | Ждет ресурсы | `kubectl describe pod` → Events |
| **CrashLoopBackOff** | Приложение падает | `kubectl logs --previous` |
| **ImagePullBackOff** | Image не скачивается | `kubectl describe pod` → Events |
| **Running** | Работает | Если не отвечает → `kubectl exec` |
| **Failed** | Завершилось с ошибкой | `kubectl describe pod` + `kubectl logs` |

---

## 🔍 Если Статус Running но Не Отвечает

```bash
# Зайти в контейнер
kubectl exec -it <pod> -n <namespace> -- /bin/sh

# Внутри проверить:
ps aux           # Процессы запущены?
netstat -tlnp    # Слушает нужный порт?
curl localhost:8080  # Отвечает ли?
```

---

## 🆘 Если Нужна Полная Диагностика

```bash
# Скопировать в terminal:
kubectl describe pod <pod> -n <namespace>
kubectl logs <pod> -n <namespace> --tail=100
kubectl logs <pod> -n <namespace> --previous
kubectl get pod <pod> -n <namespace> -o yaml
```

---

## 📚 Дальше Читать

- [[Pod States]] - Понять каждый статус
- [[Real Examples]] - 6 реальных примеров
- [[Quick Reference]] - Все команды
- [[Troubleshooting Guide]] - Полное руководство

**[[https://github.com/MrClai/k8s-troubleshooting-guide.wiki.git]]**