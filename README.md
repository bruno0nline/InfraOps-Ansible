# Ansible Infrastructure Project

Projeto de automação de infraestrutura com Ansible, focado na padronização, provisionamento e gerenciamento centralizado de ambientes Linux e recursos de rede.

## 📋 Descrição

Este repositório contém playbooks, roles e configurações do Ansible para automação de infraestrutura, incluindo:

- Provisionamento de instâncias EC2 na AWS
- Configuração de servidores Linux (Debian, RedHat, Rocky)
- Gerenciamento de servidores Windows via WinRM
- Deployment de aplicações (Nginx, etc)
- Configurações de segurança e hardening

## 🚀 Estrutura do Projeto

```
.
├── ansible/
│   ├── inventory/          # Inventários de hosts
│   │   ├── hosts          # Inventário estático
│   │   └── aws/           # Inventário dinâmico AWS
│   ├── playbooks/         # Playbooks Ansible
│   ├── roles/             # Roles reutilizáveis
│   │   ├── nginx/         # Role para Nginx
│   │   ├── aws_ec2/       # Role para EC2
│   │   └── temp/          # Role temporária/exemplo
│   ├── group_vars/        # Variáveis por grupo
│   └── host_vars/         # Variáveis por host
├── .aws/                  # Configurações AWS CLI
└── docs/                  # Documentação do projeto
```

## 📦 Pré-requisitos

- Ansible 2.9+
- Python 3.8+
- AWS CLI configurado (para provisionamento AWS)
- Acesso SSH aos hosts gerenciados

### Dependências Python

```bash
pip install boto3 botocore
```

## ⚙️ Configuração

### 1. Configurar credenciais AWS

```bash
aws configure
# ou edite manualmente .aws/credentials
```

### 2. Configurar inventário

Edite `ansible/inventory/hosts` com seus hosts ou configure o inventário dinâmico AWS em `ansible/inventory/aws/aws_ec2.yml`.

### 3. Configurar variáveis

Ajuste as variáveis em:
- `ansible/group_vars/` - variáveis por grupo de hosts
- `ansible/host_vars/` - variáveis específicas por host

## 🎯 Uso

### Executar playbooks

```bash
# Atualizar servidores Linux
ansible-playbook -i ansible/inventory/hosts ansible/playbooks/1_UpdateLinux.yml

# Instalar Nginx
ansible-playbook -i ansible/inventory/hosts ansible/playbooks/install_nginx.yml

# Usar tags específicas
ansible-playbook -i ansible/inventory/hosts ansible/playbooks/2_Tags.yml --tags "tag_name"
```

### Testar conectividade

```bash
ansible all -i ansible/inventory/hosts -m ping
```

### Usar roles

```bash
ansible-playbook -i ansible/inventory/hosts playbook.yml --extra-vars "role=nginx"
```

## 🔐 Segurança

- Credenciais sensíveis devem ser armazenadas usando Ansible Vault
- Chaves SSH privadas não devem ser commitadas
- Use variáveis de ambiente para secrets quando possível

### Usar Ansible Vault

```bash
# Criar arquivo criptografado
ansible-vault create ansible/group_vars/secrets.yml

# Editar arquivo criptografado
ansible-vault edit ansible/group_vars/secrets.yml

# Executar playbook com vault
ansible-playbook playbook.yml --ask-vault-pass
```

## 📚 Documentação

Consulte a pasta de PDFs para documentação detalhada sobre:
- Conceitos do Ansible
- Configuração de targets Windows
- Autenticação Kerberos
- Playbooks e Roles

## 🤝 Contribuindo

1. Faça fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/nova-feature`)
3. Commit suas mudanças (`git commit -m 'Adiciona nova feature'`)
4. Push para a branch (`git push origin feature/nova-feature`)
5. Abra um Pull Request

## 📝 Licença

MIT License

## 👥 Autores

- Seu Nome - Trabalho Inicial

## 🔗 Links Úteis

- [Documentação Ansible](https://docs.ansible.com/)
- [Ansible Galaxy](https://galaxy.ansible.com/)
- [AWS Ansible Modules](https://docs.ansible.com/ansible/latest/collections/amazon/aws/)
