# DevOps exam — Абалаев Никита

Контрольная работа №4: Terraform → GitHub → Argo CD → Kubernetes → Prometheus/Grafana.

Репозиторий создан Terraform. HCL и защищённый state хранятся отдельно.
Application exam-web читает main/k8s и управляет demo-web в namespace devops16.
Auto-sync и self-heal включены, prune отключён.
После подключения Application изменения приложения выполняются через Git.

Первая версия: APP_VERSION=1.0.0, replicas=1. Затем только эти два параметра
изменяются на APP_VERSION=1.2.0-abalaev и replicas=2.

Метрики kubelet /metrics/resource собираются через Kubernetes API с проверкой TLS.
CPU: 100 * sum by (pod) (rate(container_cpu_usage_seconds_total{job="kubelet",namespace="devops16",container="web"}[1m])).
RAM: sum by (pod) (container_memory_working_set_bytes{job="kubelet",namespace="devops16",container="web"}) / 1024 / 1024.

Пароли, токены, kubeconfig, HCL, state и планы в этот репозиторий не добавляются.
