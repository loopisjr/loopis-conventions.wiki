### Estrutura de commit:

```
tipo[escopo opcional]: descrição
[corpo opcional]
[rodapé opcional]
```


### Exemplo de commit:

```
fix: corrige pequenos erros de digitação no código
veja o ticket para detalhes sobre os erros de digitação corrigidos
closes issue #12
```

### Lista de tipos permitidos
- feat: Uma funcionalidade
- fix: Um ajuste de erro/bug
- view: Criação ou modificações em arquivos estáticos (ccs, html, assets)
- refactor: Mudança de código que não adiciona funcionalidade ou arruma um erro
- test: Novos testes ou correção de antigos
- build: Mudanças que afetam o build ou dependências externas (yarn, npm, mvn)
- docs: Mudanças na documentação do código
- env: Mudanças referentes ao ambiente e as dependências do projeto (variáveis de ambiente, docker, bancos de dados, rotas)

A única exceção é o primeiro commit, que deve ser "Commit inicial"
