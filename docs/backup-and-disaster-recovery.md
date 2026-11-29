# Backup e Disaster Recovery

O código de infraestrutura é protegido por duas rotinas complementares: TAR.GZ com SHA256 e Restic com snapshots criptografados, compressão e deduplicação. O destino é um NAS Samba com XFS e transporte SMB 3.1.1 criptografado.

| Operação | Frequência |
|---|---|
| Backup tradicional | Diária |
| Restic | Diária |
| Check | Semanal |
| Prune | Semanal |

A retenção Restic mantém 7 diários, 4 semanais, 6 mensais e 1 anual, com possível sobreposição. O backup tradicional mantém 30 dias.

## Segurança operacional

Montagem temporária, credenciais restritas, lock compartilhado entre operações Restic, verificação antes da limpeza e notificações. A senha de recuperação deve ter cópia independente.

## Resultados

Restauração de arquivos e validação do Git restaurado; verificação completa de integridade; execução da retenção; quatro serviços encerrados com sucesso; reaplicação Ansible sem alterações ou falhas.

## Limitações

As duas rotinas compartilham um disco físico. Ainda não constituem uma estratégia 3-2-1. O escopo não inclui Terraform State, volumes Docker, chaves da CA ou VMs. Testes periódicos de recuperação continuam necessários.
