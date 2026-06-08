# AWS Lab - VPC, Subnet, Internet Gateway, Route Table, Security Group e EC2

## Objetivo
Criar manualmente um ambiente de testes na AWS utilizando o Console Web.

## Recursos
- VPC (10.0.0.0/16)
- Subnet Pública (10.0.1.0/24)
- Internet Gateway
- Route Table com rota 0.0.0.0/0
- Security Group com SSH liberado apenas para o IP do administrador
- Instância EC2 Amazon Linux

## Evidências
Adicionar na pasta `prints/`:
- vpc.png
- subnet.png
- route-table.png
- security-group.png
- ec2-running.png
- ssh-access.png

## Estrutura do Repositório

```
.
├── README.md
├── relatorio_aws_lab.docx
└── prints/
    ├── vpc.png
    ├── subnet.png
    ├── route-table.png
    ├── security-group.png
    ├── ec2-running.png
    └── ssh-access.png
```

## Comando SSH
```bash
ssh -i ~/AWS/irede-key-pair.pem ec2-user@3.226.251.107
```
