# Laboratório Windows Server

Montei este laboratório para praticar administração de domínio, virtualização e suporte a usuários em um ambiente Windows.

## Ambiente

```mermaid
flowchart LR
  S["SRVWIN · Windows Server · Active Directory"] ---|Rede virtual Hyper-V| C["CLTWIN · Estação Windows cliente"]
  S --- R["Volume de dados R: · RAID 5 · NTFS"]
  C --- F["Conta de teste Financeiro"]
  C --- H["Conta de teste RH"]
```

Usei duas máquinas virtuais no Hyper-V. No servidor, configurei o domínio e preparei o volume de dados. Na estação cliente, validei o acesso de contas de teste de dois departamentos.

## Testes realizados

| Verificação | Resultado observado |
| --- | --- |
| Logon na CLTWIN com a conta de teste do Financeiro | Concluído com sucesso |
| Logon na CLTWIN com a conta de teste do RH | Concluído com sucesso |

Os resultados acima são meu registro dos testes no laboratório.
