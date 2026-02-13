# Вопрос по TLS конфигурации в cluster_v1_tls.yaml

## Контекст

Я пишу документацию о том как работает шифрование и как его настроить в Kubernetes. В моей документации есть раздел про включение шифрования на существующем кластере:

### Включение шифрования на существующем кластере

1. **Добавьте настройки TLS в спецификацию существующего кластера:**
   ```yaml
   spec:
     # Установка CA bundle
     caBundle:
       kind: Secret
       name: ytsaurus-ca-secret
       key: tls.crt
     
     # Настройка TLS для внутреннего транспорта
     nativeTransport:
       tlsSecret:
         name: ytsaurus-native-cert
       tlsClientSecret:
         name: ytsaurus-native-cert
       tlsRequired: true
       tlsInsecure: true
       tlsPeerAlternativeHostName: "interconnect.ytsaurus-dev.svc.cluster.local"
   ```

2. **Создайте необходимые сертификаты (если их нет):**
   ```yaml
   # Самоподписанный Issuer
   apiVersion: cert-manager.io/v1
   kind: Issuer
   metadata:
     name: ytsaurus-selfsigned-issuer
   spec:
     selfSigned: {}
   ---
   # CA сертификат
   apiVersion: cert-manager.io/v1
   kind: Certificate
   metadata:
     name: ytsaurus-ca
   spec:
     isCA: true
     commonName: ytsaurus-ca
     subject:
       organizations:
         - ytsaurus CA
     secretName: ytsaurus-ca-secret
     issuerRef:
       kind: Issuer
       name: ytsaurus-selfsigned-issuer
   ---
   # CA Issuer
   apiVersion: cert-manager.io/v1
   kind: Issuer
   metadata:
     name: ytsaurus-ca-issuer
   spec:
     ca:
       secretName: ytsaurus-ca-secret
   ---
   # Сертификат для внутреннего транспорта
   apiVersion: cert-manager.io/v1
   kind: Certificate
   metadata:
     name: ytsaurus-native-cert
   spec:
     dnsNames:
     - "interconnect.ytsaurus-dev.svc.cluster.local"
     usages:
       - client auth
       - server auth
     issuerRef:
       kind: Issuer
       name: ytsaurus-ca-issuer
     secretName: ytsaurus-native-cert
   ```

3. **Примените изменения:**
   ```bash
   kubectl apply -f certificates.yaml
   kubectl apply -f your-ytsaurus-config.yaml
   ```

4. **Проверьте статус:**
   ```bash
   kubectl get ytsaurus
   kubectl logs -l app=ytsaurus-master | grep -i "tls\|ssl"
   ```

## Вопросы разработчику

### Основной вопрос:
Правильно ли я понял, чтобы включить шифрование во всех компонентах кластера нужно прописать настройки только в эти 2 блока:
1. `caBundle` - для установки CA сертификата
2. `nativeTransport` - для настройки TLS для внутреннего транспорта

### Дополнительные вопросы:
1. Какие ещё параметры настройки возможны, кроме тех что в примере `cluster_v1_tls.yaml`?
2. Нужно ли отдельно настраивать TLS для HTTP proxies и RPC proxies, или `nativeTransport` покрывает все компоненты?
3. В чём разница между `tlsSecret` и `tlsClientSecret` в `nativeTransport`?
4. Что именно делает параметр `tlsInsecure: true` и когда его можно безопасно выключить?
5. Как `tlsPeerAlternativeHostName` связан с DNS именами в сертификатах?

## Сравнение с примером

В файле `config/samples/cluster_v1_tls.yaml` я вижу что:
- `caBundle` настроен на `ytsaurus-ca-secret` (строки 64-68)
- `nativeTransport` содержит те же параметры что в моей документации (строки 71-80)
- Дополнительно есть TLS настройки для HTTP proxies (строки 192-195) и RPC proxies (строки 222-225)

Хочу убедиться что моя инструкция полная и корректная.