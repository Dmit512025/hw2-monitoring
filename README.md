# ДЗ к уроку 2 «Подготовка стенда нагрузочного тестирования»

Мониторинг аппаратных метрик хоста на базе:
- **Telegraf + InfluxDB** (интервал сбора 60 s, метрики: mem, swap, disk, diskio, net, cpu, system, kernel)
- **Node Exporter + Prometheus** (scrape_interval 36 s)
- **Grafana** (дашборды Node Exporter Full #1860 и Telegraf System Metrics #20762)

## Запуск

```bash
docker compose up -d
docker compose ps
```

Интерфейсы:
- Grafana: http://localhost:3000 (admin/admin)
- InfluxDB UI: http://localhost:8086
- Prometheus: http://localhost:9090
- Node Exporter: http://localhost:9100/metrics

## Структура

```
telegraf/telegraf.conf                          конфиг Telegraf (interval = 60s)
prometheus/prometheus.yml                       конфиг Prometheus (scrape_interval = 36s)
grafana/provisioning/                           автоподключение источников данных
grafana/dashboards/                             JSON дашбордов (export из Grafana)
screenshots/                                    скриншоты состояния системы в покое (15 мин)
```

## Проверка частоты сбора

- Telegraf: в InfluxDB (Data Explorer) точки в bucket `telegraf` появляются с шагом ~60 s.
- Prometheus: Status → Targets, аптайм таргета node-exporter; шаг точек на графике ~36 s.

## Скриншоты

Серия скриншотов дашбордов в покое за период минимум 15 минут (time range Last 15 minutes)
лежит в папке screenshots/.
