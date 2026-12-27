<div align="center">

# W3D by Web Wild

### A IA própria da Web Wild — beta, produto final

**Web Wild cria. Ágile opera. W3D pensa junto.**

Assistente inteligente em português para negócios locais, vendas, estudos e criação —
com a personalidade, as regras e a experiência desenhadas pela Web Wild.

[![Status](https://img.shields.io/badge/status-beta%20%C2%B7%20produto%20final-16a34a?style=for-the-badge)](https://github.com/waissow/w3d)
[![Ecossistema](https://img.shields.io/badge/ecossistema-Web%20Wild%20%2B%20%C3%81gile%20%2B%20W3D-2563eb?style=for-the-badge)](https://webwild.com.br)
[![Código](https://img.shields.io/badge/c%C3%B3digo-fonte-privado-111827?style=for-the-badge)](#este-repositório)

[Web Wild](https://webwild.com.br) · [Ágile by Web Wild](https://nexcrm.cloud) · [Instagram @webwild.com.br](https://instagram.com/webwild.com.br)

</div>

---

> **Este repositório é a vitrine pública da W3D.** Aqui está a apresentação completa do produto. O código-fonte completo é privado, e nenhum segredo, chave ou dado de cliente é publicado — nem aqui, nem no código.

## O que é a W3D

A **W3D** é a inteligência própria da **Web Wild**: um assistente conversacional desenhado, treinado em comportamento e operado pela Web Wild para o contexto real de quem toca um negócio local no Brasil — e de quem estuda e cria.

O nome resume o produto:

| Parte | Significado |
|---|---|
| **W** | **Web Wild** — a casa que cria os produtos |
| **3** | As **três frentes** do ecossistema: criar (Web Wild), operar (Ágile) e pensar (W3D) |
| **D** | **Direto ao ponto** — resposta clara, prática e acionável, sem enrolação |

Não é um chat genérico com outra cor. A W3D tem **camada própria de inteligência**: personalidade, modos de trabalho, regras de resposta, roteamento por intenção, formatação estruturada e limites de segurança — tudo definido e evoluído pela Web Wild. É essa camada que transforma uma conversa comum em ajuda de verdade para vender, atender, estudar e construir.

## Para quem é

- **Negócios locais** — lojas, prestadores e profissionais que precisam de texto, ideia de campanha, resposta pra cliente e plano de ação sem contratar uma agência inteira.
- **Lojas de veículos da Ágile** — apoio para anúncio de veículo, abordagem no WhatsApp, objeções de cliente e organização da rotina de vendas.
- **Estudantes de IA & Química** — explicação passo a passo, resolução comentada e revisão com a conta aberta, no mesmo espírito dos projetos abertos do autor.
- **Criadores e programadores** — rascunho, estrutura, revisão de texto e apoio de código com explicação, não só o trecho pronto.

## O que a W3D faz (beta final)

### Modos de trabalho

| Modo | Para quê | Exemplo de pedido |
|---|---|---|
| **Negócio** | Marketing, atendimento e gestão do dia a dia | "Monte um roteiro de stories pra divulgar a promoção de sábado" |
| **Vendas · Ágile** | Anúncio, abordagem e follow-up de veículos | "Escreva a mensagem de confirmação de visita sem parecer robô" |
| **Estudo · Química** | Conceitos, cálculos e revisão | "Explique pH com um exemplo e depois me teste" |
| **Criação** | Texto, roteiro, ideia e estrutura | "Transforme essas ideias soltas num post pronto" |
| **Código** | Explicação, depuração e trecho comentado | "Por que esse formulário não envia? Mostre a correção" |

### Experiência

- **Conversa contextual em pt-BR** — ela lembra do fio da conversa e responde no tom certo para cada modo.
- **Resposta estruturada** — títulos, listas, tabelas e plano de ação quando o pedido pede; resposta curta quando não pede.
- **Prompts rápidos** — atalhos de um toque para os pedidos mais comuns de cada modo, pra começar sem tela em branco.
- **Histórico no aparelho** — conversas salvas localmente, com opção de apagar tudo; nada de conversa publicada.
- **Copiar e exportar** — leve a resposta pra onde ela vai ser usada: WhatsApp, documento ou anúncio.
- **Mobile de verdade** — interface rápida no celular, tema claro/escuro e experiência de app, no padrão visual da Web Wild.
- **Identidade própria** — nome, voz, limites e comportamento definidos pela Web Wild. A W3D se apresenta como o que é: a IA da Web Wild.

## A união: Web Wild + Ágile + W3D

A W3D não nasceu sozinha. Ela é a terceira peça de um ecossistema construído pela mesma mão, em Caxias/MA:

| Produto | Papel | Onde vive |
|---|---|---|
| **Web Wild** | **Cria** — sites e sistemas para negócios locais | [webwild.com.br](https://webwild.com.br) · [github.com/waissow/webwild](https://github.com/waissow/webwild) |
| **Ágile by Web Wild** | **Opera** — agendamento + CRM para lojas de veículos | [nexcrm.cloud](https://nexcrm.cloud) · [github.com/waissow/agile](https://github.com/waissow/agile) |
| **W3D by Web Wild** | **Pensa junto** — a IA própria do ecossistema | Este repositório (vitrine) · código privado |

O fluxo é um só: o cliente **descobre** o negócio pelo site da Web Wild, **agenda e é atendido** pela Ágile, e o dono **decide melhor** com a W3D — texto do anúncio, resposta pro cliente, ideia da próxima campanha e estudo pra evoluir. Três produtos, uma assinatura: **Web Wild**.

## Como funciona (alto nível)

```text
Você ──► Interface W3D (web, mobile-first)
              │
              ▼
         Backend próprio da Web Wild
         · autenticação e limite de uso
         · modo, personalidade e regras da W3D
         · montagem do contexto da conversa
              │
              ▼
         Núcleo de inteligência W3D
              │
              ▼
         Resposta estruturada, pronta pra usar
```

| Camada | Tecnologia |
|---|---|
| Interface | HTML, CSS e JavaScript próprios — leve, sem framework pesado, tema claro/escuro |
| Backend | PHP próprio, organizado por módulos, validação e limite de requisições por IP/sessão |
| Inteligência | Núcleo W3D com orquestração própria: modos, regras, contexto e formatação |
| Histórico | Local, no aparelho do usuário, com apagamento total em um toque |
| Hospedagem | Infraestrutura enxuta, no mesmo padrão dos outros produtos da casa |

Os detalhes internos do núcleo — prompts, regras e parâmetros — fazem parte do código privado. O que o usuário vê é o produto: rápido, direto e com a cara da Web Wild.

## Segurança e privacidade

- **Nenhum segredo neste repositório** — e nenhum segredo versionado no código privado. Credenciais vivem só no servidor, fora do alcance web.
- **Nada de chave no navegador** — toda chamada de inteligência passa pelo backend próprio; o navegador nunca vê credencial.
- **Validação e limite de uso** — tamanho de mensagem, frequência e formato são conferidos no servidor antes de qualquer processamento.
- **Conversa é do usuário** — histórico local, apagável, sem publicação e sem exposição para outros usuários.
- **Erros sem vazamento** — mensagem de erro clara para o usuário, detalhe interno só no log do servidor.
- **HTTPS sempre**, cabeçalhos de segurança e o mesmo rigor aplicado na Ágile by Web Wild.

## Status: beta, produto final

A W3D está em **beta com escopo final fechado**: o que está descrito aqui é o produto, não uma promessa de protótipo. O beta serve para validar com usuários reais do ecossistema antes da abertura geral.

- [x] Identidade, nome e voz próprios (W3D by Web Wild)
- [x] Cinco modos de trabalho: Negócio, Vendas · Ágile, Estudo · Química, Criação e Código
- [x] Interface mobile-first com tema claro/escuro e prompts rápidos
- [x] Backend próprio com validação, limite de uso e credenciais só no servidor
- [x] Histórico local com apagamento total e exportação da conversa
- [x] Integração de marca com Web Wild e Ágile by Web Wild
- [ ] Abertura do beta para os primeiros negócios parceiros
- [ ] Contas de usuário com plano do ecossistema (Web Wild + Ágile + W3D)
- [ ] Memória de negócio: a W3D conhecendo a loja, o catálogo e o tom de cada cliente
- [ ] Voz: falar e ouvir a W3D no celular

## Acesso ao beta

O beta é **fechado e por convite**, começando pelos negócios do ecossistema Web Wild e Ágile.

- 🌐 **Web Wild:** [webwild.com.br](https://webwild.com.br)
- 🚀 **Ágile by Web Wild:** [nexcrm.cloud](https://nexcrm.cloud) — 7 dias grátis
- 📸 **Instagram:** [@webwild.com.br](https://instagram.com/webwild.com.br)
- ✉️ **E-mail:** dantoswallysson@gmail.com

## Autor

**Walysson Lima** ([@waissow](https://github.com/waissow)) — Engenharia de IA & Química · Caxias/MA.
Criador da **Web Wild**, da **Ágile by Web Wild** e da **W3D**.

## Licença e marca

Este repositório é uma **vitrine de apresentação**. O código-fonte da W3D é **privado e proprietário**; o nome **W3D**, a marca **Web Wild** e a identidade do produto pertencem à Web Wild. Todos os direitos reservados.

---

<div align="center">

**Web Wild cria. Ágile opera. W3D pensa junto.**

</div>
