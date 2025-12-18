# Quick Reference

**Все нужные команды на одной странице**

---

## ⚡ Базовые Команды

```bash
# Посмотреть pods
kubectl get pods -n <namespace>
kubectl get pods -n <namespace> -o wide

# Описание pod'а (Events + конфиг)
kubectl describe pod <pod> -n <namespace>

# Логи
kubectl logs <pod> -n <namespace>
kubectl logs <pod> -n <namespace> --tail=50
kubectl logs <pod> -n <namespace> --previous
kubectl logs <pod> -n <namespace> -f  # follow (live)

# Зайти в контейнер
kubectl exec -it <pod> -n <namespace> -- /bin/sh
kubectl exec -it <pod> -n <namespace> -- bash

# YAML конфигурация
kubectl get pod <pod> -n <namespace> -o yaml
```

---

## 🔍 Диагностика

```bash
# События в кластере
kubectl get events -n <namespace>
kubectl get events -A --sort-by='.lastTimestamp'

# Ресурсы node'ов
kubectl top nodes
kubectl describe node <node-name>

# Ресурсы pod'ов
kubectl top pods -n <namespace>
kubectl top pods -n <namespace> --containers

# Все pod'ы со статусом
kubectl get pods -A --no-headers | awk '{print $3}' | sort | uniq -c
```

---

## 🛠 Редактирование

```bash
# Отредактировать deployment
kubectl edit deployment <name> -n <namespace>
kubectl patch deployment <name> -n <namespace> -p '{"spec":{"replicas":3}}'

# Установить env переменную
kubectl set env deployment <name> KEY=value -n <namespace>

# Обновить image
kubectl set image deployment/<name> <container>=new/image:tag -n <namespace>

# Установить ресурсы
kubectl set resources deployment <name> \
  --requests=cpu=100m,memory=128Mi \
  --limits=cpu=500m,memory=512Mi
```

---

## 📋 Информация

```bash
# Все ресурсы в namespace
kubectl get all -n <namespace>

# Services и endpoints
kubectl get svc -n <namespace>
kubectl get endpoints -n <namespace>

# ConfigMaps и Secrets
kubectl get configmap -n <namespace>
kubectl get secrets -n <namespace>

# PersistentVolumeClaims
kubectl get pvc -n <namespace>

# Network Policies
kubectl get networkpolicies -n <namespace>
```

---

## 🔄 Обновление и Рестарт

```bash
# Перезагрузить pod (удалить, создастся новый)
kubectl delete pod <pod> -n <namespace>

# Рестарт всего deployment
kubectl rollout restart deployment/<name> -n <namespace>

# Посмотреть статус rollout
kubectl rollout status deployment/<name> -n <namespace>

# История deployments
kubectl rollout history deployment/<name> -n <namespace>

# Откатиться на предыдущую версию
kubectl rollout undo deployment/<name> -n <namespace>
```

---

## 🌐 Сеть и Подключение

```bash
# Форвард порта
kubectl port-forward <pod> 8080:8080 -n <namespace>
kubectl port-forward svc/<service> 8080:8080 -n <namespace>

# Скопировать файл из pod'а
kubectl cp <namespace>/<pod>:/path/to/file ./local/path

# Скопировать файл в pod
kubectl cp ./local/file <namespace>/<pod>:/path/to/

# DNS проверка
kubectl exec -it <pod> -n <namespace> -- nslookup kubernetes.default
```

---

## 🆘 SOS Команды

```bash
# Полная диагностика pod'а
kubectl describe pod <pod> -n <namespace>
kubectl logs <pod> -n <namespace>
kubectl logs <pod> -n <namespace> --previous
kubectl get pod <pod> -n <namespace> -o yaml
kubectl top pod <pod> -n <namespace> --containers

# События последнего часа
kubectl get events -n <namespace> --sort-by='.lastTimestamp' | tail -20

# Pod'ы с проблемами
kubectl get pods -n <namespace> --field-selector=status.phase!=Running

# Все pod'ы на node'е
kubectl get pods -n <namespace> --field-selector=spec.nodeName=<node-name>
```

---

## 📚 Дальше Читать

- [[Quick Start]] - Первые 5 минут
- [[Pod States]] - Понять статусы
- [[Real Examples]] - Примеры из жизни
- [[Troubleshooting Guide]] - Полное руководство

**[[← Home]]**