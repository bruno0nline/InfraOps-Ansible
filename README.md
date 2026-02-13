# 🚀 InfraOps-Ansible

![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat&logo=ansible&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Windows](https://img.shields.io/badge/Windows-0078D6?style=flat&logo=windows&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat&logo=amazonaws&logoColor=white)

Projeto de automação de infraestrutura com **Ansible**, focado na padronização, provisionamento e gerenciamento centralizado de ambientes Linux, Windows e recursos de rede.

> 📚 Projeto desenvolvido durante curso de Ansible para automação de infraestrutura

---

## 📋 Sobre o Projeto

Este repositório contém playbooks e roles Ansible para automatizar tarefas comuns de infraestrutura, incluindo:

- ✅ Provisionamento de instâncias EC2 na AWS
- ✅ Configuração de servidores Linux (Debian, RedHat, Rocky, Amazon Linux)
- ✅ Gerenciamento de servidores Windows via WinRM
- ✅ Instalação e configuração de Nginx
- ✅ Aplicação de atualizações de sistema (Linux e Windows)
- ✅ Gerenciamento de usuários e permissões
- ✅ Backup e restore de bancos MySQL
- ✅ Configuração de inventários dinâmicos AWS

**Objetivo:** Garantir agilidade, consistência e segurança nas operações de infraestrutura.

---

## 📁 Estrutura do Projeto

```
InfraOps-Ansible/
├── README.md                      # Documentação principal
├── LICENSE                        # Licença MIT
├── CONTRIBUTING.md                # Guia de contribuição
├── SECURITY-AUDIT.md              # Auditoria de segurança
├── .gitignore                     # Arquivos ignorados pelo Git
├── ansible.cfg.example            # Configuração do Ansible
│
├── ansible/
│   ├── inventory/
│   │   ├── localhost              # Inventário local
│   │   └── aws/
│   │       └── aws_ec2.yml        # Inventário dinâmico AWS
│   │
│   ├── playbooks/                 # Playbooks Ansible
│   │   ├── 1_UpdateLinux.yml      # Atualização de sistemas Linux
│   │   ├── 2_Tags.yml             # Exemplo de uso de tags
│   │   ├── 3_Vars.yml             # Trabalho com variáveis
│   │   ├── 10_AnsibleConditionals.yml
│   │   ├── 12_Blocks.yml          # Uso de blocks
│   │   ├── 14_Loop.yml            # Loops e iterações
│   │   ├── 20_Handlers.yml        # Uso de handlers
│   │   ├── 21_AnsibleVault.yml    # Ansible Vault
│   │   └── install_nginx.yml      # Instalação Nginx
│   │
│   └── roles/                     # Roles reutilizáveis
│       ├── nginx/                 # Role para Nginx
│       ├── aws_ec2/               # Role para provisionamento EC2
│       ├── linux-update/          # Role para atualização Linux
│       ├── windows-update/        # Role para atualização Windows
│       ├── mysql-restoredb/       # Role para restore MySQL
│       └── temp/                  # Role de exemplo
│
├── templates/                     # Templates de configuração
│   ├── aws/
│   │   ├── credentials.example    # Template credenciais AWS
│   │   └── config.example         # Template config AWS
│   ├── group_vars/
│   │   └── windows.example        # Template variáveis Windows
│   └── inventory/
│       └── hosts.example          # Template inventário
│
└── docs/                          # Documentação
    ├── pdfs/                      # Material do curso
    └── notes/                     # Guias e anotações
```

---

## 🔧 Pré-requisitos

- **Ansible** 2.9+ instalado
- **Python** 3.8+ nos hosts gerenciados
- Acesso SSH aos hosts Linux
- WinRM configurado para hosts Windows
- AWS CLI configurado (para provisionamento AWS)

### Instalação do Ansible

```bash
# Debian/Ubuntu
sudo apt update
sudo apt install ansible

# RedHat/CentOS
sudo yum install ansible

# Via pip
pip install ansible
```

### Dependências Python

```bash
pip install boto3 botocore
```

---

## 🎯 Como Usar

### 1. Teste de Conectividade

```bash
ansible all -i ansible/inventory/localhost -m ping
```

### 2. Atualização de Sistemas Linux

```bash
ansible-playbook -i ansible/inventory/localhost ansible/playbooks/1_UpdateLinux.yml
```

### 3. Instalação do Nginx

```bash
ansible-playbook -i ansible/inventory/localhost ansible/playbooks/install_nginx.yml
```

### 4. Uso de Variáveis

```bash
# Variáveis em runtime
ansible-playbook ansible/playbooks/6_VarsRunTime.yml -e "var_name=value"

# Variáveis com prompt
ansible-playbook ansible/playbooks/7_VarsPrompt.yml
```

### 5. Provisionamento AWS EC2

```bash
ansible-playbook -i ansible/inventory/localhost playbook.yml --extra-vars "role=aws_ec2"
```

### 6. Gerenciamento Windows

```bash
ansible-playbook -i ansible/inventory/hosts ansible/playbooks/windows_updates.yml
```

---

## 🏷️ Uso de Tags

O playbook `2_Tags.yml` demonstra o uso de tags para execução seletiva:

```bash
# Executar apenas tarefas com tag específica
ansible-playbook ansible/playbooks/2_Tags.yml --tags "install"

# Pular tarefas com tag específica
ansible-playbook ansible/playbooks/2_Tags.yml --skip-tags "config"

# Listar todas as tags disponíveis
ansible-playbook ansible/playbooks/2_Tags.yml --list-tags
```

---

## 🔐 Segurança

⚠️ **Importante:** Nunca commite credenciais no repositório!

**Recomendações:**
- Use **Ansible Vault** para variáveis sensíveis
- Configure credenciais usando variáveis de ambiente
- Use templates `.example` para configurações

### Usar Ansible Vault

```bash
# Criar arquivo criptografado
ansible-vault create ansible/group_vars/secrets.yml

# Editar arquivo criptografado
ansible-vault edit ansible/group_vars/secrets.yml

# Executar playbook com vault
ansible-playbook playbook.yml --ask-vault-pass

# Usar arquivo de senha
ansible-playbook playbook.yml --vault-password-file ~/.vault_pass
```

---

## 📚 Playbooks Detalhados

### `1_UpdateLinux.yml`
Atualiza pacotes do sistema (apt/yum/dnf) de forma idempotente.

### `install_nginx.yml`
Instala e configura Nginx em servidores Linux.

### `12_Blocks.yml`
Demonstra uso de blocks para agrupamento de tarefas e tratamento de erros.

### `14_Loop.yml`
Exemplos de loops e iterações sobre listas e dicionários.

### `20_Handlers.yml`
Uso de handlers para reiniciar serviços apenas quando necessário.

### `21_AnsibleVault.yml`
Demonstra uso de Ansible Vault para proteger dados sensíveis.

---

## 🌐 Inventário Dinâmico AWS

Configure o inventário dinâmico para descobrir automaticamente instâncias EC2:

```bash
# Usar inventário dinâmico
ansible-playbook -i ansible/inventory/aws/aws_ec2.yml playbook.yml

# Listar hosts descobertos
ansible-inventory -i ansible/inventory/aws/aws_ec2.yml --list
```

**Requer:** Credenciais AWS configuradas e plugin `amazon.aws.aws_ec2`.

---

## 🤝 Contribuindo

Contribuições são bem-vindas! Sinta-se à vontade para:

1. Fazer fork do projeto
2. Criar uma branch para sua feature (`git checkout -b feature/MinhaFeature`)
3. Commit suas mudanças (`git commit -m 'Adiciona MinhaFeature'`)
4. Push para a branch (`git push origin feature/MinhaFeature`)
5. Abrir um Pull Request

Consulte [CONTRIBUTING.md](CONTRIBUTING.md) para mais detalhes.

---

## 📝 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

## 👤 Autor

**Bruno Mendes Augusto** - [@bruno0nline](https://github.com/bruno0nline)

---

## 🎓 Sobre o Curso

Este projeto foi desenvolvido como parte de um curso de Ansible focado em automação de infraestrutura, cobrindo:

- Fundamentos de Ansible e YAML
- Automação de tarefas de infraestrutura
- Gerenciamento de servidores Linux e Windows
- Integração com AWS
- Uso de roles e collections
- Ansible Vault para segurança
- Inventários dinâmicos
- Boas práticas de IaC (Infrastructure as Code)

---

## 🔗 Links Úteis

- [Documentação Ansible](https://docs.ansible.com/)
- [Ansible Galaxy](https://galaxy.ansible.com/)
- [AWS Ansible Modules](https://docs.ansible.com/ansible/latest/collections/amazon/aws/)
- [Ansible Best Practices](https://docs.ansible.com/ansible/latest/user_guide/playbooks_best_practices.html)

---

## 📞 Suporte

Para dúvidas ou sugestões, abra uma [issue](https://github.com/bruno0nline/InfraOps-Ansible/issues) no repositório.
