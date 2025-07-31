.\windows_exporter-0.31.1-amd64.exe --web.listen-address=":9182"

In der Praxis als Dienst mit .msi -> startet automatisch oder
# 1. Lade nssm: https://nssm.cc/download
# 2. Richte den Dienst ein:
nssm install windows_exporter