# DevOps Lab — Infraestrutura, Automação e Disaster Recovery

Portfólio de aprendizado prático em infraestrutura local, DevOps, segurança, observabilidade e AIOps. O objetivo é reproduzir práticas corporativas em um laboratório próprio, com automação reproduzível e testes de recuperação.

**Fase atual:** backup tradicional e Restic implantados e validados. Próxima etapa: proteção dos dados persistentes.

## Arquitetura conceitual

```mermaid
flowchart TD
    Git[GitHub] --> Control[Controlador de automacao]
    Control -->|Terraform| PVE[Proxmox]
    Control -->|Ansible| Linux[Linux]
    Control -->|WinRM| Windows[Windows em KVM]
    Control --> S3[MinIO]
    Linux --> Docker[Docker Compose]
    Docker --> Kuma[Uptime Kuma]
    DNS[DNS interno] --> Proxy[Proxy reverso]
    CA[CA privada] -->|TLS| Proxy
    Control -->|TAR e Restic| NAS[NAS Samba]
    Control -. Resultados .-> Kuma
    Kuma --> Telegram[Telegram]
    AI[Servidor de IA local] --> Ollama[Ollama]
```

## Tecnologias

| Área | Ferramentas |
|---|---|
| Virtualização | Proxmox VE, KVM/libvirt |
| Sistemas | Debian, Fedora, Rocky Linux, Windows Server |
| IaC | Terraform, MinIO |
| Automação | Ansible, Jinja2, PowerShell, WinRM |
| Containers | Docker, Docker Compose |
| Rede e segurança | AdGuard Home, Nginx Proxy Manager, Smallstep CA, ACME |
| Observabilidade | Uptime Kuma, Telegram |
| Backup | Samba, XFS, Restic, SHA256, systemd |
| AIOps experimental | Ollama, Python, FastAPI |
| CI/CD | Git, GitHub Actions |

## Documentação

- [Arquitetura](docs/architecture.md)
- [Infrastructure as Code](docs/infrastructure-as-code.md)
- [Automação](docs/automation.md)
- [Redes e PKI](docs/networking-and-pki.md)
- [Observabilidade](docs/observability.md)
- [Backup e Disaster Recovery](docs/backup-and-disaster-recovery.md)
- [AIOps](docs/aiops.md)
- [Roadmap](docs/roadmap.md)

## Destaque: Restic

Backups criptografados, incrementais e deduplicados, com retenção diária, semanal, mensal e anual. Operações automatizadas por Ansible e systemd, com monitoramento e notificações.

Resultados observados: restauração validada, integridade verificada, retenção executada e reaplicação Ansible com changed=0, failed=0 e unreachable=0.

O escopo atual protege o código de infraestrutura, não todos os dados do laboratório. Os dois métodos de backup compartilham o mesmo disco; a estratégia 3-2-1 permanece em planejamento.

## Segurança

Este portfólio é independente do repositório operacional. Diagramas e documentação são sanitizados; não são distribuídos segredos, inventários reais, endereços internos, certificados, estados Terraform ou workflows operacionais. Consulte [SECURITY.md](SECURITY.md).

Projeto de estudo contínuo, com foco em aprendizado aplicado, confiabilidade e evolução incremental.
