Grafana Dashboard Anzeige level="ERROR", component="backend"
Erklärung in log Zeile steht level=ERROR component=backend
Umwandlung über promtail.config siehe letzte 10 Zeilen ab level:
scrape_configs:
  - job_name: windowslogs
    static_configs:
    - targets:
        - localhost
      labels:
        job: varlogs
        __path__: /var/log/*.log
        team: "DevOps"
        env: "PROD"
        level:
        component:
    pipeline_stages:
      - logfmt:
          mapping:
            component:
            level:
      - labels:
        component:
        level:

Im Dashboard kann Grafik gemacht werden zum Beispiel:
rate({level="ERROR", component="backend"} |= `` [1m]}