# Home

## 🚀 Kubernetes Troubleshooting Wiki

**Полный справочник по диагностике и решению проблем Kubernetes**

---

## 📚 Основные Разделы

- **[[Quick Start]]** - Начни отсюда за 5 минут
- **[[Troubleshooting Guide]]** - Полное руководство
- **[[Real Examples]]** - 6 реальных примеров
- **[[Quick Reference]]** - Шпаргалка

---

## 🎯 По Типам Проблем

| Проблема | Статус | Решение |
|----------|--------|---------|
| Приложение падает | CrashLoopBackOff | [[Pod States#CrashLoopBackOff]] |
| Image не скачивается | ImagePullBackOff | [[Pod States#ImagePullBackOff]] |
| Нет ресурсов | Pending | [[Resources and Limits]] |
| Не отвечает | Running | [[Network Troubleshooting]] |
| Нет памяти | OOMKilled | [[Resources and Limits#OOMKilled]] |
| Сеть не работает | Неизвестно | [[Network Troubleshooting]] |

---

## ⚡ Быстрые Команды

```bash
# Статус pod'ов
kubectl get pods -n <namespace> -o wide

# События
kubectl describe pod <pod> -n <namespace>

# Логи
kubectl logs <pod> -n <namespace>

# Логи предыдущего запуска
kubectl logs <pod> -n <namespace> --previous

# Зайти в контейнер
kubectl exec -it <pod> -n <namespace> -- /bin/sh
```

---

## 📖 Что Читать?

**Новичок?** → [[Quick Reference]]

**Опытный?** → [[Real Examples]]

**Хочешь всё знать?** → [[Troubleshooting Guide]]

**На production экстренная ситуация?** → [[SOS Commands]]

---

## 🔧 Инструменты

- **[[Scripts]]** - Полезные скрипты для диагностики

---

## 📝 Навигация

[[Quick Start]] • [[Troubleshooting Guide]] • [[Real Examples]] • [[Quick Reference]] • [[Pod States]] • [[Network Troubleshooting]] • [[Resources and Limits]] • [[SOS Commands]]