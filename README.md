# kbot-monitoring

Моніторинговий стек для телеграм-бота [kbot](https://github.com/ArtemKuliniak/kbot) у Kubernetes (dev), розгорнутий через Flux: метрики, логи та трейси з наскрізним TraceID.

## Демо

![Дашборд Grafana](docs/dashboard.png)

Перехід із рядка логу в трейс за `trace_id`:

![Трейс у Grafana](docs/trace.png)

## Архітектура

```mermaid
flowchart LR
    kbot -- "OTLP: метрики, трейси" --> collector[OTel Collector]
    collector -- трейси --> tempo[Tempo]
    prometheus[Prometheus] -- scrape :8889 --> collector
    logs["stdout контейнерів<br/>та journald усіх нод"] --> fluentbit["Fluent Bit (DaemonSet)"]
    fluentbit --> loki[Loki]
    grafana[Grafana] --> prometheus
    grafana --> loki
    grafana --> tempo
```

| Компонент | Версія чарта | Роль |
|---|---|---|
| OpenTelemetry Operator | 0.132.0 | керує Collector (ресурс `OpenTelemetryCollector`) |
| Prometheus | 31.3.4 | метрики |
| Fluent Bit | 0.59.1 | логи контейнерів і нод |
| Loki | 22.8.1 | сховище логів |
| Tempo | 3.2.2 | сховище трейсів |
| Grafana | 15.7.1 | дашборд і перегляд |

## Структура

```
clusters/dev/            Flux: bootstrap і порядок розгортання
infrastructure/controllers/  HelmRelease: оператор, Prometheus, Loki, Tempo, Grafana, Fluent Bit
infrastructure/configs/      OpenTelemetryCollector і дашборд Grafana
apps/                    kbot
```

Flux застосовує рівні по черзі: `controllers` → `configs` → `apps`.

## Розгортання

Потрібні Docker, kind, kubectl, flux CLI 2.10+, gh і токен окремого телеграм-бота (@BotFather). Перевірено у WSL2 (8 CPU, 12 ГБ).

Зробіть fork цього репозиторію: Flux bootstrap пише в нього.

**1. Кластер (1 control-plane, 2 worker):**

```bash
kind create cluster --name monitoring \
  --image kindest/node:v1.36.4@sha256:099e049362a1526b2db71494e1947aae99bd16290d7c895f2b7ea312e3cbfaed \
  --config - <<'EOF'
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
EOF
```

**2. Секрет із токеном** (у Git не зберігається):

```bash
read -rs TELE_TOKEN   # вставте токен і натисніть Enter
kubectl create namespace kbot
kubectl create secret generic kbot -n kbot --from-literal=token="$TELE_TOKEN"
unset TELE_TOKEN
```

**3. Flux:**

```bash
export GITHUB_TOKEN=$(gh auth token)
flux bootstrap github --owner=<owner> --repository=kbot-monitoring \
  --path=clusters/dev --personal
```

**4. Перевірка** (перше завантаження образів триває кілька хвилин):

```bash
flux get kustomizations
flux get helmreleases -A
```

## Grafana

```bash
kubectl get secret -n monitoring grafana -o jsonpath='{.data.admin-password}' | base64 -d; echo
kubectl port-forward -n monitoring svc/grafana 3000:80
```

Дашборд: http://localhost:3000/d/kbot (користувач `admin`). Напишіть боту `/start hello`, `/start bye` або будь-який текст.

## Інструментація kbot

Код у гілці `develop` репозиторію [kbot](https://github.com/ArtemKuliniak/kbot/tree/develop): [telemetry.go](https://github.com/ArtemKuliniak/kbot/blob/develop/cmd/telemetry.go) і [kbot.go](https://github.com/ArtemKuliniak/kbot/blob/develop/cmd/kbot.go).

| Сигнал | Що передається |
|---|---|
| Трейси | `telegram.message` → `telegram.send` |
| Метрики | `kbot_messages_total`, `kbot_errors_total`, `kbot_message_duration_seconds` (мітка `command`) |
| Логи | JSON у stdout з `trace_id` і `span_id` |

**Наскрізний TraceID:** один `trace_id` є в усіх рядках логу про повідомлення та в трейсі в Tempo. У Grafana розкрийте рядок логу й натисніть **TraceID**.

Текст повідомлень не логується, токен бота вирізається з помилок.

## Корисні запити

```
sum by (command) (kbot_messages_total)                                  # Prometheus
{namespace="kbot"} |= "reply sent"                                      # Loki
sum by (node, job) (count_over_time({job=~"containers|node"}[5m]))      # Loki: логи всіх нод
```

## Пауза та видалення

```bash
docker stop $(kind get nodes --name monitoring)    # пауза
docker start $(kind get nodes --name monitoring)   # продовжити
kind delete cluster --name monitoring              # видалити
```

## Обмеження dev-середовища

- Loki працює в одному екземплярі з тестовою схемою (`useTestSchema`), Tempo без постійного тому.
- Fluent Bit читає journald із `/run/log/journal` (так у kind). На звичайних нодах це зазвичай `/var/log/journal`.
