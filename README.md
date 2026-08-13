# Gestão de Capacitação (PAC)

Protótipo funcional de um sistema de solicitação, aprovação e controle orçamentário de capacitações (cursos, congressos, treinamentos), com fluxo de assinatura eletrônica e log em cada etapa.

> Protótipo em HTML/JS (arquivos `.dc.html`). A versão de produção está prevista em **Java/Spring Boot + Angular**, rodando na Intranet com login via SSO.

## Papéis e fluxo

| Papel | Solicita para | Orçamento | Aprova |
|---|---|---|---|
| Analista | Apenas para si | Não vê | — |
| Gerente | Colaboradores da sua área | Só da sua área | Etapa Gerente |
| Gecon | Qualquer colaborador | Todas as áreas | Etapa Gecon |
| Selog | Qualquer colaborador | Todas as áreas | Inscrição final |

Fluxo padrão: **Solicitação → Gerente → Gecon → Selog (inscrição)**, com assinatura e log em cada etapa. O orçamento e os cursos são organizados **por gerência** (setores herdam da gerência-mãe), separados em dois blocos independentes: **Departamental** e **Institucional**.

## Arquivos do projeto

- [`Sistema Capacitacao.dc.html`](./Sistema%20Capacitacao.dc.html) — o sistema (protótipo funcional).
- [`Documentacao para DEV.dc.html`](./Documentacao%20para%20DEV.dc.html) — documentação funcional para desenvolvimento.
- [`Manual do Usuario.dc.html`](./Manual%20do%20Usuario.dc.html) — manual de operação passo a passo.
- [`Sistema Capacitacao - Layouts.dc.html`](./Sistema%20Capacitacao%20-%20Layouts.dc.html) — mapa/exploração de telas e fluxo.
- `support.js` — suporte de renderização do protótipo.

## Telas do sistema

### Início — cursos institucionais
![Tela de Início](img/inicio.png)

### Nova solicitação
![Tela de Nova Solicitação](img/nova-solicitacao.png)

### Catálogo de cursos
![Tela de Catálogo](img/catalogo.png)

### Aprovações
![Tela de Aprovações](img/aprovacoes.png)

### Orçamento
![Tela de Orçamento](img/orcamento.png)

### Relatórios do funcionário
![Tela de Relatórios](img/relatorios.png)

### Todas as solicitações
![Tela de Todas as Solicitações](img/todas-as-solicitacoes.png)
