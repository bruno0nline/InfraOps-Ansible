# Auditoria de Segurança - Arquivos Sensíveis

## ⚠️ ARQUIVOS COM DADOS SENSÍVEIS - NÃO COMMITAR

### Credenciais AWS (CRÍTICO)
- ❌ `.aws/credentials` - Access Key: AKIAU6GDW7GH7ETFVRXM
- ❌ `Ansible_accessKeys.csv` - Access Key: AKIAU6GDW7GHT5SIZHM4
- ❌ `Bruno_credentials.csv` - Senha do console AWS
- ❌ `Bruno_accessKeys.csv` - Access Key: AKIAU6GDW7GH3G6XD2NK

### Chaves SSH/Certificados (CRÍTICO)
- ❌ `Ansible-Key.pem` - Chave privada EC2
- ❌ `Ansible-Key.ppk` - Chave privada PuTTY
- ❌ `ansible/.ssh/ansible-key` - Chave SSH pública (pode ser exposta mas melhor não)
- ❌ `ansible/.ssh/authorized_keys` - Lista de chaves autorizadas

### Credenciais de Autenticação (CRÍTICO)
- ❌ `ansible/group_vars/windows` - Usuário: bruno@MAESTRIATEC.LOCAL, Senha: Mudar@123
- ❌ `ansible/group_vars/ntlm` - Credenciais NTLM
- ❌ `ansible/group_vars/kerberos` - Credenciais Kerberos
- ❌ `ansible/group_vars/https` - Certificados/credenciais HTTPS

### Inventário com IPs Internos (MÉDIO)
- ⚠️ `ansible/inventory/hosts` - IPs privados: 10.0.2.10, 10.0.2.20
- ⚠️ `ansible/host_vars/*` - Podem conter IPs e configurações específicas

### Arquivos Compactados (VERIFICAR)
- ⚠️ `roles-playbooks.tar.gz` - Precisa ser extraído e verificado

## ✅ ARQUIVOS SEGUROS PARA GIT PÚBLICO

### Documentação
- ✅ Todos os PDFs (*.pdf) - Material de curso
- ✅ `Anotações` - Notas gerais
- ✅ `Ansible Notes` - Notas do Ansible
- ✅ `vimrc.txt` - Configuração do Vim
- ✅ `winrm-commands.txt` - Comandos WinRM
- ✅ `Troubleshooting Ansible.txt` - Guia de troubleshooting
- ✅ `Auth-Kerberos-How-To.txt` - Instruções Kerberos

### Scripts e Configurações
- ✅ `Upgrade-PowerShell_ps1.txt` - Script PowerShell
- ✅ `ConfigureRemotingForAnsible_ps1.txt` - Script de configuração
- ✅ `ansible_cfg.txt` - Exemplo de configuração
- ✅ `aws_yml.txt` - Template AWS
- ✅ `UserDataAWS - ec2-user` - User data script

### Playbooks Ansible
- ✅ `ansible/playbooks/*.yml` - Todos os playbooks (verificar se não têm credenciais hardcoded)
- ✅ `cadastro.yml` - Playbook de cadastro
- ✅ `Untitled-1.yml` - Playbook exemplo

### Roles Ansible
- ✅ `ansible/roles/temp/*` - Role de exemplo
- ✅ `ansible/roles/aws_ec2/*` - Role para EC2 (verificar variáveis)
- ✅ `ansible/roles/nginx/*` - Role para Nginx

### Inventários Dinâmicos
- ✅ `ansible/inventory/localhost` - Inventário local
- ✅ `ansible/inventory/aws/aws_ec2.yml` - Template de inventário dinâmico

## 🔧 AÇÕES RECOMENDADAS

### Antes de Commitar
1. ✅ Verificar todos os playbooks para credenciais hardcoded
2. ✅ Criar templates .example para arquivos de configuração
3. ✅ Adicionar .gitignore robusto
4. ✅ Extrair e verificar roles-playbooks.tar.gz
5. ✅ Sanitizar group_vars e host_vars

### Após Criar Repositório
1. 🔄 Revogar todas as Access Keys expostas no código
2. 🔄 Rotacionar senhas (bruno@MAESTRIATEC.LOCAL)
3. 🔄 Gerar novas chaves SSH
4. 🔄 Usar Ansible Vault para credenciais futuras

### Boas Práticas
- Use variáveis de ambiente para credenciais
- Use Ansible Vault para dados sensíveis
- Nunca commite chaves privadas
- Use inventários dinâmicos quando possível
- Mantenha credenciais em arquivos .example

## 📋 CHECKLIST PRÉ-COMMIT

- [ ] Verificar .gitignore está completo
- [ ] Nenhum arquivo .pem ou .ppk no staging
- [ ] Nenhum arquivo *_accessKeys.csv no staging
- [ ] Nenhum arquivo *_credentials.csv no staging
- [ ] Group_vars não contém senhas reais
- [ ] Host_vars não contém IPs de produção
- [ ] Playbooks não têm credenciais hardcoded
- [ ] Arquivo .aws/credentials não está no staging
- [ ] Chaves SSH privadas não estão no staging

## 🚨 SE CREDENCIAIS FORAM EXPOSTAS

1. **Imediatamente revogar** todas as access keys no AWS IAM
2. **Rotacionar senhas** de todos os usuários expostos
3. **Gerar novas chaves SSH**
4. **Verificar logs de acesso** no AWS CloudTrail
5. **Notificar equipe de segurança**
6. **Usar git-filter-repo** para remover do histórico se já commitado
