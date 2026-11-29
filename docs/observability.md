# Observabilidade

Uptime Kuma utiliza verificações HTTP, TCP, DNS e Push, com notificações Telegram. Backup, integridade e retenção possuem monitores independentes. Hooks systemd reportam resultados; monitores Push também detectam ausência de execução esperada. Disponibilidade HTTP não comprova isoladamente a saúde completa de uma aplicação.
