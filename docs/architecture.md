# Arquitetura conceitual

O laboratório separa controle de automação, virtualização, execução de aplicações, armazenamento e monitoramento. Proxmox hospeda máquinas Linux; KVM/libvirt hospeda Windows Server. Um controlador executa Terraform e Ansible. MinIO fornece armazenamento S3 compatível, sem dependência da AWS. O NAS recebe backups e o Uptime Kuma monitora serviços. Os diagramas do README omitem endereços e identificadores operacionais.
