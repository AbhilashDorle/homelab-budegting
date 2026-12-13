# Actual Budget on K3s

Actual Budget runs on K3s with a 2 GiB persistent volume and private HTTPS at `https://budget.apps.home.arpa`.

This setup uses the default StorageClass, the `homelab-private` HAProxy IngressClass with Service port 443, and private DNS for `budget.apps.home.arpa`.

```sh
kubectl apply -f storage.yaml -f actual.yaml
kubectl -n actual-budget create secret tls budget-tls --cert=budget.crt --key=budget.key
kubectl apply -f ingress.yaml
```

Supply a certificate for the hostname that your devices trust. Keep the certificate key outside the repository.
