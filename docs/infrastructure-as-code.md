# Infrastructure as Code

Terraform utiliza o provider bpg/proxmox e backend S3 compatível no MinIO, com state locking. O fluxo inclui formatação, validação, planejamento e aplicação manual controlada via GitHub Actions. O estado pode conter dados sensíveis e não é publicado. Seu backup dedicado e restauração isolada são prioridades futuras.
