# Guia de Contribuição

Obrigado por considerar contribuir para este projeto! 

## Como Contribuir

### Reportar Bugs

- Use a aba Issues do GitHub
- Descreva o comportamento esperado vs atual
- Inclua steps para reproduzir
- Informe versões (Ansible, Python, SO)

### Sugerir Melhorias

- Abra uma Issue descrevendo a melhoria
- Explique o caso de uso
- Considere a compatibilidade com código existente

### Pull Requests

1. Fork o repositório
2. Crie uma branch descritiva (`git checkout -b feature/minha-feature`)
3. Faça commits claros e concisos
4. Teste suas mudanças
5. Atualize a documentação se necessário
6. Submeta o PR com descrição detalhada

## Padrões de Código

### Playbooks e Roles

- Use YAML válido com indentação de 2 espaços
- Nomeie tasks de forma descritiva
- Use tags apropriadas
- Documente variáveis em defaults/main.yml
- Inclua README.md em cada role

### Commits

- Use mensagens claras em português ou inglês
- Formato: `tipo: descrição curta`
- Tipos: feat, fix, docs, style, refactor, test, chore

Exemplo:
```
feat: adiciona role para configuração de firewall
fix: corrige permissões em playbook de deploy
docs: atualiza README com exemplos de uso
```

## Testes

- Teste playbooks em ambiente de desenvolvimento primeiro
- Use `--check` mode quando possível
- Valide sintaxe com `ansible-playbook --syntax-check`
- Teste em diferentes distribuições Linux quando aplicável

## Dúvidas?

Abra uma Issue ou entre em contato com os mantenedores.
