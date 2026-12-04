# highload-telemetry-final
Итоговый проект по высоконагруженным системам. Потоковая аналитика на Go в Kubernetes.

Работу выполнил Ярцев Владислав.

## Архитектура

### Как проходит запрос

Все реплики `telemetry` используют один Redis. Параметр `stream` позволяет вести отдельную историю для каждого источника замеров.

```mermaid
flowchart LR
    client["Устройства или Locust"]
    subgraph cluster["Minikube"]
        ingress["NGINX Ingress"] --> service["Kubernetes Service"]
        service --> telemetry["Реплики Go-сервиса telemetry"]
        telemetry -->|"Читает и пишет"| redis[("Redis")]
    end
    client -->|"HTTP"| ingress
```

### Запись замера и чтение анализа

`POST /metrics` принимает замер CPU и RPS. В каждой реплике очередь записей обрабатывают четыре горутины. Сервис ищет аномалии, когда есть 50 предыдущих замеров. Результат `GET /analyze` хранится в кэше 30 секунд.

```mermaid
sequenceDiagram
    participant Client as Клиент
    participant API as Go HTTP
    participant Workers as Воркеры Go
    participant Redis

    Client->>API: POST /metrics
    API->>Workers: Поставить замер в очередь
    Workers->>Redis: Записать замер и сбросить кэш
    Redis-->>Workers: Предыдущие замеры
    Workers-->>API: Среднее и результат проверки
    API-->>Client: 201 Created

    Client->>API: GET /analyze
    API->>Redis: Проверить кэш
    alt Результат есть в кэше
        Redis-->>API: Готовый анализ
    else Кэш пуст
        API->>Redis: Прочитать историю потока
        Redis-->>API: История замеров
        API->>Redis: Записать результат в кэш
    end
    API-->>Client: 200 OK и X-Cache
```

### Мониторинг и масштабирование

Prometheus опрашивает готовые реплики каждые пять секунд. В Grafana видны частота запросов, задержка, аномалии и число реплик. HPA поддерживает от двух до пяти реплик с целевой загрузкой в 70% от запрошенного CPU.

```mermaid
flowchart LR
    grafana["Grafana"] -->|"Запрашивает метрики"| prometheus["Prometheus"]
    prometheus -->|"GET /metrics"| pods["Поды telemetry"]
    prometheus -->|"Состояние реплик"| kubeStateMetrics["kube-state-metrics"]
    prometheus -->|"Оповещения"| alertmanager["Alertmanager"]
    hpa["HPA"] -->|"Запрашивает загрузку CPU"| metricsServer["Metrics Server"]
    hpa -->|"Задаёт число реплик"| deployment["Deployment telemetry"]
    deployment --> pods
```
