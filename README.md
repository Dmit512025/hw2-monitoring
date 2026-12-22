# ДЗ к уроку 2 «Подготовка стенда нагрузочного тестирования»

Мониторинг аппаратных метрик хоста на базе:
- **Telegraf + InfluxDB** (интервал сбора 60 s, метрики: mem, swap, disk, diskio, net, cpu, system, kernel)
- **Node Exporter + Prometheus** (scrape_interval 36 s)
- **Grafana** (дашборды Node Exporter Full (ID 1860) и Telegraf System Metrics (ID 20762))

## Запуск

    docker compose up -d
    docker compose ps

Интерфейсы:
- Grafana: http://localhost:3000 (admin/admin)
- InfluxDB UI: http://localhost:8086
- Prometheus: http://localhost:9090
- Node Exporter: http://localhost:9100/metrics

## Структура

    telegraf/telegraf.conf          конфиг Telegraf (interval = 60s)
    prometheus/prometheus.yml       конфиг Prometheus (scrape_interval = 36s)
    grafana/provisioning/           автоподключение источников данных и дашбордов
    grafana/dashboards/             JSON дашбордов (экспорт из Grafana)
    screenshots/                    скриншоты состояния системы в покое (15 мин)

## Проверка частоты сбора

- Telegraf: в InfluxDB (Data Explorer) точки в bucket `telegraf` появляются с шагом ~60 s.
- Prometheus: Status → Targets, аптайм таргета node-exporter; шаг точек на графике ~36 s.

## Скриншоты

Серия скриншотов состояния системы в покое за период не менее 15 минут (time range Last 15 minutes) лежит в папке `screenshots/`:

- `02-idle-mem-15min.png` — память (InfluxDB Data Explorer);
- `03-idle-swap-15min.png` — swap (InfluxDB Data Explorer);
- `04-idle-disk-15min.png` — диск (InfluxDB Data Explorer);
- `05-idle-cpu-15min.png` — CPU (InfluxDB Data Explorer);
- `06-idle-net-15min.png` — сеть (InfluxDB Data Explorer);
- `07-grafana-prometheus-overview.png` — дашборд Node Exporter Full (1860), общая панель;
- `08-grafana-prometheus-cpu.png` — дашборд 1860, CPU;
- `09-grafana-prometheus-mem.png` — дашборд 1860, память;
- `10-grafana-influxdb-overview.png` — дашборд Telegraf System Metrics (20762).

## Примечания

- Панели LA (Medium), Processes, Threads на дашборде 20762 показывают N/A: соответствующие плагины Telegraf отключены в конфигурации.
- Имена источников данных (Prometheus, InfluxDB) создаются при первом запуске Grafana; дашборды импортируются из `grafana/dashboards/` или по ID 1860 и 20762.
