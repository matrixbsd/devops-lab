# Automação

Ansible organiza a configuração em roles, variáveis, templates Jinja2 e handlers. O escopo inclui Linux, Docker, Windows via WinRM, confiança na CA interna, backups e preparação de IA local.

Práticas: Check Mode, revisão de alterações, validação de scripts e unidades systemd, proteção de segredos com Vault e testes de idempotência. A reaplicação da role Restic apresentou changed=0, failed=0 e unreachable=0. Check Mode não substitui testes reais de restauração.
