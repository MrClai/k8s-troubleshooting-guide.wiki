# Network Troubleshooting

**Диагностика и решение сетевых проблем Kubernetes**

---

## Основные Проверки

```bash
# 1️⃣ Service существует?
kubectl get svc -n <namespace>
kubectl describe svc <service> -n <namespace>

# 2️⃣ Endpoints есть?
kubectl get endpoints <service> -n <namespace>
# Должен быть IP адрес pod'а

# 3️⃣ Pod может дошить до service?
kubectl exec -it <pod> -n <ns> -- curl http://<service>:8080

# 4️⃣ DNS работает?
kubectl exec -it <pod> -n <ns> -- nslookup <service>
kubectl exec -it <pod> -n <ns> -- nslookup <service>.default.svc.cluster.local

# 5️⃣ Pod слушает нужный порт?
kubectl exec -it <pod> -n <ns> -- netstat -tlnp
```

---

## Проблема: Service и Endpoint не Совпадают

### Диагностика
```bash
$ kubectl get endpoints <service>
NAME              ENDPOINTS              AGE
<service>         10.0.0.5:8080         5m

# Но pod с таким IP не видно
$ kubectl get pods -o wide
# Нет pod'а с IP 10.0.0.5!
```

### Решение
```bash
# Проверить label selector в service
kubectl get svc <service> -o yaml | grep selector

# Проверить label у pod'а
kubectl get pods --show-labels

# Если label не совпадает - либо обновить pod label
# Либо обновить service selector
kubectl label pod <pod> app=myapp
```

---

## Проблема: Network Policy Блокирует

### Диагностика
```bash
# Есть ли network policies?
kubectl get networkpolicies -n <namespace>

# Их конфигурация
kubectl describe networkpolicy <policy>
```

### Решение
```bash
# Если блокирует - либо удалить
kubectl delete networkpolicy <policy>

# Либо обновить правила
kubectl edit networkpolicy <policy>
```

---

## Проблема: DNS не Работает

### Диагностика
```bash
# Зайти в pod
kubectl exec -it <pod> -- /bin/sh

# Проверить DNS сервер
cat /etc/resolv.conf
# Должен быть IP CoreDNS сервера (обычно 10.0.0.10)

# Проверить nslookup
nslookup kubernetes.default
nslookup google.com

# Проверить dig
dig kubernetes.default
```

### Решение
```bash
# Если CoreDNS pod'ы не работают
kubectl get pods -n kube-system | grep coredns

# Перезагрузить CoreDNS
kubectl rollout restart -n kube-system deployment coredns
```

---

## Проблема: Pod не Видит Другой Pod

### Диагностика
```bash
# 1. Оба pod'а запущены?
kubectl get pods -o wide

# 2. На одной сети?
kubectl exec pod1 -- ping pod2-ip

# 3. Firewall блокирует?
kubectl get networkpolicies -A

# 4. Service endpoint правильный?
kubectl get endpoints <service>
```

### Решение
```bash
# Если Network Policy блокирует
kubectl delete networkpolicy <policy>

# Если IP'ы не совпадают
kubectl get pods -o wide
# Перезагрузить pod'ы
kubectl delete pod -l app=myapp
```

---

## Полезные Commands

```bash
# Прямое подключение к pod
kubectl port-forward <pod> 8080:8080
# Потом: localhost:8080

# Зайти в pod и зажать сеть
kubectl exec -it <pod> -- /bin/sh
# Внутри: ping, curl, netstat, dig, nslookup

# Посмотреть все network policies
kubectl get networkpolicies -A

# Посмотреть service endpoints
kubectl get endpoints -A

# Посмотреть все сервисы
kubectl get svc -A

# DNS debug pod
kubectl run -it --image=nicolaka/netshoot debug --restart=Never
# Внутри: nslookup, dig, curl, ping
```

---

**[[← Home]] • [[Pod States]] • [[Quick Reference]]**