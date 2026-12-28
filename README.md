<!-- Repo: waissow/w3d — vitrine pública explicativa, projeto em destaque do ecossistema Web Wild.
     Subir junto: banner-w3d.jpg, w3d-docs-desktop.jpg, w3d-docs-mobile.jpg, w3d-docs-api.jpg -->
<p align="center"><img src="banner-w3d.jpg" alt="W3D 3.4 Swayable — a IA da Web Wild" width="100%"></p>

# W3D 3.4 Swayable

### A IA para devs da Web Wild — projeto em destaque do ecossistema

**Web Wild cria. Ágile opera. W3D pensa junto.**

O W3D não é um chat genérico com uma caixa de texto. É uma **camada de orquestração de IA construída pela Web Wild**: recebe o briefing de um projeto, conversa para fechar as lacunas, aplica as regras de engenharia da casa e devolve um **prompt técnico, objetivo e funcional** — pronto para colar na ferramenta de construção e gerar o site ou sistema.

Este repositório é a vitrine explicativa do produto: como ele funciona, como ele "pensa", qual é a arquitetura, quais são os modelos, a API própria, a voz, a segurança e os limites — do jeito que um dev gosta de ler.

[![Usar o W3D](https://img.shields.io/badge/webwild.com.br%2Fw3d-usar-ffb300?style=for-the-badge&labelColor=050505)](https://webwild.com.br/w3d)
[![Documentação](https://img.shields.io/badge/documenta%C3%A7%C3%A3o-para_devs-ff9500?style=for-the-badge&labelColor=050505)](https://webwild.com.br/w3d/documentacao.php)
[![Assinatura](https://img.shields.io/badge/assinatura-uso_liberado_ap%C3%B3s_assinar-ff7a00?style=for-the-badge&labelColor=050505)](https://webwild.com.br/w3d/assinatura.php)

> **Status:** produto em operação na Web Wild · **IA só para devs, uso liberado após assinar** · licença proprietária · código-fonte não é público — este repo documenta o produto e a engenharia da camada W3D.

---

## Índice

- [Demonstração visual](#demonstração-visual)
- [A Web Wild como organismo vivo](#a-web-wild-como-organismo-vivo)
- [Generalista ou especialista: onde eu escolhi brigar](#generalista-ou-especialista-onde-eu-escolhi-brigar)
- [Como o W3D pensa](#como-o-w3d-pensa)
- [Arquitetura](#arquitetura)
- [Modelos W3D 3.4](#modelos-w3d-34)
- [Conversa antes do prompt](#conversa-antes-do-prompt)
- [Anatomia do prompt](#anatomia-do-prompt)
- [Ligação e voz](#ligação-e-voz)
- [Histórico e chats](#histórico-e-chats)
- [API própria do W3D](#api-própria-do-w3d)
- [Engenharia da camada W3D](#engenharia-da-camada-w3d)
- [Assinatura, cotas e gate de devs](#assinatura-cotas-e-gate-de-devs)
- [Painel do administrador](#painel-do-administrador)
- [Segurança](#segurança)
- [Cache, timeout e performance](#cache-timeout-e-performance)
- [Design system e responsividade](#design-system-e-responsividade)
- [Versões e evolução](#versões-e-evolução)
- [Limites e boas práticas](#limites-e-boas-práticas)
- [Regras de uso](#regras-de-uso)
- [Diário de engenharia: como eu construí o W3D](#diário-de-engenharia-como-eu-construí-o-w3d)
- [Manual de engenharia do W3D](#manual-de-engenharia-do-w3d)
- [Pipeline de pensamento, passo a passo](#pipeline-de-pensamento-passo-a-passo)
- [Decisão: conversar ou gerar](#decisão-conversar-ou-gerar)
- [Perfis de modelo em profundidade](#perfis-de-modelo-em-profundidade)
- [Anatomia completa do prompt, bloco por bloco](#anatomia-completa-do-prompt-bloco-por-bloco)
- [API própria, endpoint por endpoint](#api-própria-endpoint-por-endpoint)
- [Ligação e voz: a máquina de estados que eu codifiquei](#ligação-e-voz-a-máquina-de-estados-que-eu-codifiquei)
- [Histórico e chats: como eu guardo a conversa](#histórico-e-chats-como-eu-guardo-a-conversa)
- [Autenticação e sessão: como eu fechei a porta](#autenticação-e-sessão-como-eu-fechei-a-porta)
- [Assinatura, cotas e o gate que eu codifiquei](#assinatura-cotas-e-o-gate-que-eu-codifiquei)
- [Painel do administrador, aba por aba](#painel-do-administrador-aba-por-aba)
- [Segurança: ameaça e mitigação, do meu jeito](#segurança-ameaça-e-mitigação-do-meu-jeito)
- [Cache, timeout e rate limit: os números que eu escolhi](#cache-timeout-e-rate-limit-os-números-que-eu-escolhi)
- [Capacidade e suportabilidade: começou pequeno, nasceu para escalar](#capacidade-e-suportabilidade-começou-pequeno-nasceu-para-escalar)
- [Por que o W3D é um sistema complexo, e não uma chamada solta](#por-que-o-w3d-é-um-sistema-complexo-e-não-uma-chamada-solta)
- [Testes e QA: meu método antes de publicar](#testes-e-qa-meu-método-antes-de-publicar)
- [Perguntas de dev sênior, respondidas direto](#perguntas-de-dev-sênior-respondidas-direto)
- [Glossário do meu sistema](#glossário-do-meu-sistema)
- [O ecossistema](#o-ecossistema)

---

## Demonstração visual

A documentação viva do produto, no mesmo design system do site — preto quadriculado, lava contida, Inter delicada e muito respiro:

<p align="center"><img src="w3d-docs-desktop.jpg" alt="Documentação do W3D no desktop: hero lava, índice lateral e diagrama de arquitetura" width="100%"></p>

<p align="center">
  <img src="w3d-docs-mobile.jpg" alt="Documentação do W3D no celular, com chips de navegação roláveis" width="32%">
  <img src="w3d-docs-api.jpg" alt="Seção da API própria do W3D na documentação" width="64%">
</p>

---

## A Web Wild como organismo vivo

A Web Wild não é um site com ferramentas soltas: é um **ecossistema conectado**, em que cada parte tem uma função clara e alimenta as outras. A metáfora é de engenharia, não de enfeite — é assim que o produto é desenhado, operado e evoluído.

| Órgão | Função no organismo |
|---|---|
| **Site** — a presença | A cara pública: coloca a loja no mapa, apresenta planos e showcases, recebe o cliente. |
| **W3D** — o cérebro | IA só para devs: conversa, entende o projeto e gera o prompt técnico que constrói o próximo site ou sistema. |
| **Ágile** — a operação | Agendamento e CRM da loja: agenda, clientes e rotina funcionando atrás da vitrine. |
| **Admin** — o controle | Painel do dono: integrações, notificações, planos e interruptores gerais, separados por abas. |
| **Assinatura** — a energia | Planos e cotas que sustentam o custo de inferência e liberam o uso da IA para quem assina. |
| **API e docs** — o sistema nervoso | Endpoints próprios e esta documentação: o contrato que liga cliente, orquestração e modelos com segurança. |

Na prática: **o site atrai, o W3D projeta, a Ágile opera, a assinatura sustenta, o admin controla e a API conecta tudo.** Um organismo só, com cada órgão fazendo o que sabe fazer melhor.

---

## Generalista ou especialista: onde eu escolhi brigar

Eu não construí o W3D para ser mais um assistente que responde qualquer coisa. Os assistentes generalistas mais atualizados do mercado — como ChatGPT e Claude — foram desenhados para abraçar o mundo: texto, código, estudo, imagem, planilha, conversa. Eu respeito esse alcance, mas eu escolhi outra briga: **profundidade num trabalho só**. O W3D é especialista em transformar o briefing de um projeto em prompt técnico para dev construir site e sistema. É só isso — e é exatamente por ser só isso que cada camada dele foi desenhada para esse resultado.

Não é uma disputa de benchmark, e eu não vou fingir que medi superioridade onde não medi. É uma diferença de foco, e foco muda o desenho inteiro do produto:

| Critério | Assistente generalista | W3D, do jeito que eu construí |
|---|---|---|
| **Foco** | Qualquer assunto, para qualquer pessoa. | Um assunto: prompts técnicos de sites e sistemas, para devs. |
| **Conversa antes do prompt** | Depende do que você pedir; o rumo é seu. | Eu codifiquei a conversa: briefing vago gera perguntas curtas para fechar nome, objetivo, público e estilo antes de gerar — no máximo duas rodadas. |
| **Anatomia da saída** | Texto livre, no formato que a conversa tomar. | Prompt com anatomia fixa em blocos: contexto, stack, estrutura, design, motion, responsividade, acessibilidade, SEO, segurança e critérios de aceite testáveis. |
| **Voz e ligação** | Recurso de conversa por voz dentro do assistente. | Ligação desenhada para o fluxo do produto: falar o briefing, ouvir a pergunta certa, interromper, trocar de voz e receber o resumo do prompt gerado. |
| **Ecossistema** | Produto isolado, por mais completo que seja. | Órgão de um organismo: o site da Web Wild atrai, o W3D projeta, a Ágile opera o agendamento, o admin controla e a assinatura sustenta. |
| **Acesso** | Conta e plano do próprio serviço. | Login com Google e uso liberado após assinar — porque eu posicionei o W3D como ferramenta de trabalho de dev, não como brinquedo aberto. |

A minha aposta é simples de explicar: quem tenta fazer tudo precisa ser bom em tudo; quem escolhe um trabalho pode ser **obcecado** por ele. Eu sou obcecado pelo momento em que um dev sai daqui com um prompt que constrói de verdade — objetivo, técnico, funcional e sem genérico. É nesse ponto, e só nele, que eu quero o W3D batendo de frente com qualquer gigante.

---

## Como o W3D pensa

O "pensamento" do W3D é um pipeline de decisão na camada de orquestração — antes, durante e depois da inferência. A maior parte das respostas boas nasce dessas regras, não de sorte:

```mermaid
flowchart TD
    A[Briefing do dev] --> B{É tema de site ou sistema?}
    B -- Não --> C[Recusa curta, sem gastar inferência nem cota]
    B -- Sim --> D{Perguntou o modelo?}
    D -- Sim --> E[Identidade resolvida na orquestração]
    D -- Não --> F{Briefing completo?}
    F -- Não --> G[Conversa: até 2 rodadas, sem consumir cota]
    G --> H[Contexto persistido na conversa]
    H --> F
    F -- Sim / pode gerar --> I[Montagem do briefing final]
    I --> J[Pedido digitado prevalece sobre selecionados]
    J --> K{Cache de prompts}
    K -- Hit --> L[fonte: w3d-cache]
    K -- Miss --> M[Inferência no perfil W3D 3.4 escolhido]
    M --> N[Revisão interna: nada genérico, nada inventado]
    N --> O[Prompt técnico em blocos testáveis]
    M -. falha .-> P[Fallback local com o briefing real]
    P --> O
```

Decisões que fazem diferença no resultado:

1. **Identidade e recusa fora do tema são resolvidas sem inferência.** Perguntar "qual é o seu modelo?" responde o perfil selecionado; pedir algo fora de sites e sistemas recebe recusa curta e educada. Nenhum dos dois gasta cota.
2. **Briefing vago não vira prompt genérico.** "Loja de carro" dispara conversa primeiro: nome e cidade, o que vende, ação principal, estilo, cores e seções. No máximo duas rodadas — uma no Turbo — e a conversa não consome cota de geração.
3. **O pedido digitado manda.** Nicho, estilo, cores e objetivo selecionados na interface são subordinados ao texto do dev. Em conflito, o selecionado é ignorado. Nicho nasce automático ("pelo meu pedido") e nome nunca é inventado.
4. **Revisão interna antes de entregar.** A saída passa por uma checagem de engenharia: nada de genérico, nada de nicho errado, nada de dado que o cliente não deu.
5. **Fallback honesto.** Se a inferência falhar, o servidor monta um prompt de contingência com o briefing real e o campo `fonte` conta a verdade: `local`.

---

## Arquitetura

A arquitetura segue o desenho de qualquer produto sério de IA em produção — cliente fino, API fechada, orquestração com as regras do produto e perfis de inferência por tarefa:

```mermaid
flowchart LR
    subgraph Cliente
        WEB[Interface web<br/>composer · modelos · histórico]
        VOZ[Ligação<br/>microfone · onda reativa]
    end
    subgraph API_W3D[API própria do W3D]
        PORTA[Sessão · CSRF · origem<br/>plano · cota · rate limit]
    end
    subgraph Orquestracao[Orquestração W3D]
        REGRAS[Identidade · guarda de tema<br/>conversa · briefing · revisão]
        CACHE[Cache de prompts e de voz<br/>orçamento de tempo · fallback]
    end
    MODELOS[Modelos W3D 3.4<br/>5 perfis de inferência]
    RESP[Resposta<br/>prompt · fala · JSON]

    WEB --> PORTA
    VOZ --> PORTA
    PORTA --> REGRAS
    REGRAS --> CACHE
    CACHE --> MODELOS
    MODELOS --> RESP
    CACHE -. hit / fallback .-> RESP
```

| Camada | Responsabilidade |
|---|---|
| **Cliente** | Interface web responsiva (desktop e celular): composer com seletor de modelo e voz, ditado por microfone, tela de ligação, histórico gerenciável. |
| **API W3D** | Endpoints próprios no mesmo domínio, fechados por sessão, com validação de origem, CSRF, rate limit e cotas por plano. |
| **Orquestração** | A inteligência do produto: identidade do modelo, regras de conversa, montagem do briefing, guarda de tema, cache, orçamento de tempo e fallback local. |
| **Modelos** | Família W3D 3.4 Swayable, com perfis de inferência ajustados por tarefa: velocidade, profundidade, criatividade e rigor técnico. |

Detalhes internos de infraestrutura não fazem parte da superfície pública do produto — como em qualquer SaaS, o contrato com o dev é a interface, o comportamento e a documentação.

---

## Modelos W3D 3.4

Uma família, cinco perfis de inferência. Todos compartilham a mesma base de orquestração e as mesmas regras de engenharia; o que muda são **parâmetros reais** — temperatura, orçamento de saída, profundidade de raciocínio, rodadas de conversa e teto de palavras do prompt final. A escolha fica salva no aparelho e é validada no servidor por lista fechada: id fora da lista cai no padrão.

| Modelo | `id` | Perfil | Quando usar |
|---|---|---|---|
| **W3D 3.4 Swayable** | `swayable` | Equilíbrio entre velocidade, profundidade e criatividade | Padrão para a maioria dos projetos |
| **Turbo** | `swayable-turbo` | Rápido e direto: pergunta o mínimo, decide o resto, entrega enxuto | Briefing já fechado, pressa de verdade |
| **Deep** | `swayable-deep` | Profundo: negócio, público, objeções e conversão antes de gerar | Projeto estratégico, prompt mais detalhado |
| **Creative** | `swayable-creative` | Conceito visual ousado e memorável, motion/3D com assinatura | Marca que precisa se destacar |
| **Técnico** | `swayable-tecnico` | Engenharia primeiro: stack, estados, validação, performance, aceite | Sistema, painel, e-commerce, regra de negócio |

Os parâmetros são código, não marketing — trecho real da tabela de perfis na camada de orquestração (sanitizado):

```php
$modelosPublicos = [
    'swayable' => [
        'nome' => 'W3D 3.4 Swayable', 'temp' => 0.6,
        'gen_tokens' => 1400, 'conversa_tokens' => 260,
        'palavras' => 500, 'rodadas' => 2,
        'extra' => 'Equilíbrio entre velocidade, profundidade e criatividade.',
    ],
    'swayable-turbo' => [
        'nome' => 'W3D 3.4 Swayable Turbo', 'temp' => 0.35,
        'gen_tokens' => 900, 'conversa_tokens' => 180,
        'palavras' => 320, 'rodadas' => 1,
        'extra' => 'Rápido e direto: pergunte o mínimo, decida o resto.',
    ],
    'swayable-deep' => [
        'nome' => 'W3D 3.4 Swayable Deep', 'temp' => 0.55,
        'gen_tokens' => 2200, 'conversa_tokens' => 380,
        'palavras' => 750, 'rodadas' => 2,
        'extra' => 'Negócio, público, objeções e conversão antes de gerar.',
    ],
    'swayable-creative' => [
        'nome' => 'W3D 3.4 Swayable Creative', 'temp' => 0.95,
        'gen_tokens' => 1700, 'conversa_tokens' => 320,
        'palavras' => 550, 'rodadas' => 2,
        'extra' => 'Conceito ousado e memorável, sem cair em template.',
    ],
    'swayable-tecnico' => [
        'nome' => 'W3D 3.4 Swayable Técnico', 'temp' => 0.25,
        'gen_tokens' => 1800, 'conversa_tokens' => 260,
        'palavras' => 600, 'rodadas' => 2,
        'extra' => 'Stack, estados, validação, performance e aceite testável.',
    ],
];

// Id fora da lista fechada cai no padrão — nunca quebra, nunca vaza.
$modeloId = (string) ($corpo['modelo'] ?? 'swayable');
if (!isset($modelosPublicos[$modeloId])) $modeloId = 'swayable';
```

---

## Conversa antes do prompt

Ele entende antes de gerar. Briefing curto ou vago não vira prompt genérico: a orquestração detecta o que falta e conversa primeiro, mostrando que entendeu o caso e perguntando o essencial — nome e cidade, o que vende ou atende, qual é a ação principal (WhatsApp, agendar, comprar), estilo, cores e seções obrigatórias.

- **Briefing completo gera direto**, sem interrogatório.
- **"Pode gerar"** encerra a conversa a qualquer momento e usa o que já foi dito.
- **O pedido digitado prevalece** sobre nicho, estilo, cores e objetivo selecionados.
- **Fora do tema**, recusa curta resolvida na orquestração, sem gastar inferência nem cota.
- O contexto persiste na conversa salva e é restaurado ao voltar — o prompt final usa nome, cidade, produtos e objetivo reais do projeto.

---

## Anatomia do prompt

Prompt de engenharia, não texto de marketing. A saída é um prompt único, em pt-BR, objetivo e muito técnico, estruturado em blocos testáveis:

1. **Stack e entrega** — tecnologia, arquivos e dependências (só as necessárias).
2. **Objetivo e conversão** — ação principal, CTA e caminho do visitante.
3. **Estrutura e seções** — hero, catálogo com preços, galeria, depoimentos, endereço/horário/mapa, na ordem do briefing.
4. **Design system** — paleta, tipografia, respiro, glassmorphism contido, nada com cara de template.
5. **Motion** — animação suave e com propósito, fluida em celular fraco, respeitando `prefers-reduced-motion`.
6. **Responsividade** — mobile primeiro, sem overflow, alvos de toque confortáveis.
7. **SEO local e performance** — título, descrição, dados estruturados, imagens otimizadas, carregamento rápido.
8. **Validação** — critérios de aceite que dá para testar um por um.

Exemplo de entrada que gera direto, sem rodada de conversa:

```text
Landing page para oficina de bicicletas elétricas em Teresina,
revisão com agendamento pelo WhatsApp, tema verde-limão,
tabela de preços de revisão e galeria de fotos reais.
```

---

## Ligação e voz

Ditar, ligar e interromper falando por cima. O composer tem microfone de ditado (transcrição pt-BR direto para o campo) e o botão **Ligar pra IA**, que abre uma tela de chamada imersiva: escuta contínua, transcrição entrando na conversa e resposta falada com voz neural pt-BR.

- Na ligação, respostas são **orais e curtas** — no máximo duas frases e uma pergunta, sem listas. O prompt gerado vira um resumo falado; o texto completo fica salvo na conversa.
- **Interação pela voz:** a onda e o orbe reagem à amplitude real do microfone e da fala da IA.
- **Falar por cima interrompe na hora**; guarda anti-eco evita a IA ouvir a própria voz.
- Mutar, interromper e encerrar limpam microfone e analisadores ao sair.
- **Opções de voz:** Calorosa (padrão), Amigável, Suave, Clara e Leve, com prévia curta e escolha salva. Trocar durante a ligação refala a frase atual na nova voz.
- Sem suporte do navegador ou sem permissão de microfone, a interface avisa e o texto continua funcionando. A voz tem cota própria de caracteres por dia, por plano.

---

## Histórico e chats

Conversas salvas, gerenciáveis por ícone. As conversas ficam no aparelho e reaparecem ao voltar, com o contexto da fase de conversa restaurado. O menu **Conversas** desce como expansão do menu horizontal — colado na barra, sem tampa e sem vão — com os botões voando e se remontando no encaixe, no espírito da armadura que se monta peça por peça. Em conversa longa, o botão continua acessível sem subir a página inteira.

- Gerenciar por **ícones SVG animados**: renomear inline, fixar/desafixar, copiar o prompt, apagar com confirmação e apagar todos.
- **IDs estáveis** por conversa: renomear ou fixar não embaralha o histórico.
- O prompt gerado persiste junto da conversa — fechar e voltar não perde o trabalho.
- Limite atual, sem maquiagem: a persistência é **local ao aparelho**. Sincronização entre aparelhos, por conta, está no roteiro e só será anunciada quando existir de verdade.

---

## API própria do W3D

O W3D expõe uma **API própria**, no mesmo domínio do produto — o sistema nervoso do ecossistema. É por ela que o cliente web e a ligação conversam com a orquestração e os modelos. Não é uma API pública aberta para terceiros: é a superfície oficial do produto, fechada por sessão, desenhada com as mesmas regras de qualquer API de SaaS sério — autenticação, CSRF, validação de origem, limites de tamanho, rate limit, cotas e códigos de erro previsíveis.

### Fluxo de uma requisição

```mermaid
sequenceDiagram
    participant C as Cliente web / ligação
    participant A as API W3D
    participant O as Orquestração
    participant M as Modelos W3D 3.4

    C->>A: GET /w3d/auth/me.php (cookie de sessão)
    A-->>C: logado, plano, token CSRF
    C->>A: POST /w3d/api.php + X-W3D-CSRF + JSON
    A->>A: método · origem · sessão · CSRF · plano · cota
    A->>O: briefing validado
    O->>O: identidade / recusa / conversa / cache
    O->>M: inferência no perfil escolhido
    M-->>O: prompt
    O-->>C: JSON ok · prompt · fonte · cota_restante
```

1. O cliente obtém sessão e token CSRF em `GET /w3d/auth/me.php`.
2. Chama o endpoint com cookie de sessão, header `X-W3D-CSRF` e corpo JSON.
3. A API valida método, origem, sessão, CSRF, plano e cotas — nessa ordem, **falhando cedo e barato**.
4. A orquestração resolve identidade, recusa fora do tema, conversa ou geração, com cache e orçamento de tempo.
5. A resposta volta em JSON (ou áudio, no endpoint de voz), sempre com `ok` e, em erro, `erro` legível.

### Endpoints

| Método e rota | Função | Autenticação |
|---|---|---|
| `GET /w3d/auth/me.php` | Quem está logado, plano atual e token CSRF | Cookie de sessão (opcional) |
| `POST /w3d/api.php` | Conversa, geração de prompt e canal de ligação | Sessão + CSRF + assinatura ativa |
| `POST /w3d/tts.php` | Voz neural da ligação e prévia de voz | Sessão + CSRF + assinatura ativa |
| `GET /w3d/assinatura.php` | Página pública de planos e checkout | Pública; mostra o plano se logado |
| `POST /w3d/webhook-asaas.php` | Ativação automática da assinatura pelo pagamento | Token do webhook no header |
| `GET /w3d/auth/google` | Início do login Google (OAuth + PKCE) | Pública, com retorno validado |

### Sessão: `GET /w3d/auth/me.php`

Chamável de qualquer página do site, com `credentials: 'same-origin'`. Devolve o estado da sessão sem cache (`Cache-Control: no-store`):

```json
{
  "ok": true,
  "logado": true,
  "usuario": { "nome": "Dev Exemplo", "email": "dev@exemplo.com", "foto": "https://…" },
  "csrf": "token-da-sessao",
  "admin": false,
  "plano": "pro"
}
```

Deslogado, `logado` é `false` e `usuario`, `csrf` e `plano` vêm `null`. O token CSRF vai no header `X-W3D-CSRF` de toda chamada POST da API.

### Geração e conversa: `POST /w3d/api.php`

Um endpoint, três comportamentos, decididos pela orquestração a partir do briefing: **conversa** (falta contexto), **geração** (prompt final) e **recusa/identidade** (resolvidas sem inferência). Corpo JSON de até 8 KB:

```http
POST /w3d/api.php
Content-Type: application/json
X-W3D-CSRF: token-da-sessao

{
  "descricao": "Clínica odontológica em Caxias/MA, agendamento online e convênios",
  "modelo": "swayable-tecnico",
  "nome": "OdontoVida",
  "nicho": "",
  "nicho_explicito": false,
  "objetivo": "agendar avaliação",
  "estilo": "Premium claro, nível Apple/Linear",
  "cores": "branco + azul",
  "tom": "direto e acolhedor",
  "secoes": ["hero com agendamento", "equipe", "convênios", "endereço e mapa"],
  "contexto": [
    { "papel": "assistente", "texto": "Qual é a ação principal do site?" },
    { "papel": "cliente", "texto": "Agendar avaliação pelo WhatsApp" }
  ],
  "canal": "texto",
  "direto": false
}
```

| Campo | Tipo | Regra |
|---|---|---|
| `descricao` | string, até 400 | O pedido do dev. Prevalece sobre todos os selecionados. |
| `modelo` | string | Um dos ids da família W3D 3.4; fora da lista, cai em `swayable`. |
| `nome`, `nicho` | string, até 80 | Nicho vazio = deduzir do pedido. Sem nome inventado. |
| `nicho_explicito` | boolean | Só é `true` quando o dev escolheu o nicho de propósito. |
| `objetivo`, `estilo`, `cores`, `tom` | string | Preferências subordinadas ao pedido digitado. |
| `secoes` | string[] | Seções desejadas; vazio usa o esqueleto padrão do produto. |
| `contexto` | objeto[] | Até 6 mensagens `{papel: cliente\|assistente, texto}` da fase de conversa. |
| `canal` | string | `ligacao` pede resposta oral curta; qualquer outro valor é texto. |
| `direto` | boolean | `true` pula a conversa e gera com o que tem. |

Resposta de conversa (não consome cota de geração):

```json
{
  "ok": true,
  "conversa": true,
  "mensagem": "Entendi! Pra montar um prompt certeiro, me conta: …",
  "fonte": "w3d",
  "rodada": 1,
  "modelo_publico": "W3D 3.4 Swayable Técnico",
  "modelo_id": "swayable-tecnico"
}
```

Resposta de geração:

```json
{
  "ok": true,
  "fonte": "w3d",
  "prompt": "1) STACK E ENTREGA — …",
  "plano": "pro",
  "modelo_publico": "W3D 3.4 Swayable Técnico",
  "modelo_id": "swayable-tecnico",
  "cota_restante": 87
}
```

`fonte` é sempre da família do produto: `w3d` (geração), `w3d-cache` (prompt reaproveitado do cache) ou `local` (fallback de contingência montado no servidor). Fora do tema, a resposta traz `recusado: true` e uma mensagem curta; perguntar o modelo traz `identidade: true`.

### Voz: `POST /w3d/tts.php`

Recebe texto e voz, devolve áudio WAV (`Content-Type: audio/wav`). O texto é sanitizado no servidor (links e marcação fora) e cortado em até 420 caracteres por fala; frases curtas repetidas vêm do cache. Erros voltam em JSON, no mesmo formato da API.

```http
POST /w3d/tts.php
Content-Type: application/json
X-W3D-CSRF: token-da-sessao

{ "texto": "Oi! Eu sou o W3D. Me conta do projeto.", "voz": "calorosa" }
```

Vozes aceitas: `calorosa` (padrão), `amigavel`, `suave`, `clara` e `leve`. Valor fora da lista cai na voz padrão configurada. A cota de voz é em caracteres por dia, por plano, separada da cota de prompts.

### Assinatura e webhook

A página `/w3d/assinatura.php` mostra os planos vigentes (preço e cota vêm do painel do administrador, sem deploy) e leva ao checkout. A ativação automática acontece pelo `POST /w3d/webhook-asaas.php`: o provedor de pagamento chama com token próprio no header, a referência externa da cobrança é o e-mail do assinante, e o servidor ativa o plano por 30 dias em pagamento confirmado/recebido, marca pendente em vencido e desliga em estorno ou cancelamento. O processamento é **idempotente** — o mesmo evento entregue duas vezes não duplica assinatura — e cada evento gera notificação e registro de auditoria no admin.

### Códigos e erros

| Código | Significado | O que fazer |
|---|---|---|
| `400` | JSON inválido | Corrigir o corpo e tentar de novo |
| `401` | Sem sessão | Entrar com Google; a resposta traz `login` e `assinatura` |
| `403` | Origem ou CSRF inválidos | Recarregar a página e renovar o token em `me.php` |
| `403 · assinatura_necessaria` | Logado no plano Grátis | Assinar; a resposta traz a rota da assinatura |
| `405 / 413 / 415` | Método, tamanho ou Content-Type errados | Usar POST com JSON dentro do limite |
| `422` | Briefing vazio | Descrever o projeto ou informar o nome do negócio |
| `429` | Rate limit ou cota do plano atingida | Esperar, ou subir de plano; a resposta traz plano e rota da assinatura |
| `503` | IA pausada para manutenção rápida | Tentar de novo em instantes |

```json
{
  "ok": false,
  "assinatura_necessaria": true,
  "erro": "O W3D é só para devs e o uso é liberado assim que você assina.",
  "assinatura": "/w3d/assinatura.php",
  "plano": "gratis"
}
```

### Cotas e boas práticas de consumo

- Cota de prompts por dia e por hora, conforme o plano; a resposta de geração informa `cota_restante` quando aplicável.
- Rate limit anti-abuso por IP, separado da cota do produto. Rajada vira `429`, sem punir o uso normal.
- Conversa não consome cota — só a geração conta. Briefing completo de primeira é o caminho mais barato.
- Cache a seu favor: o mesmo briefing normalizado pode voltar de `w3d-cache`, rápido e sem nova inferência.
- Trate `429` e `503` com espera e nova tentativa única; nunca repita em loop uma geração que pode ter concluído.
- Não coloque segredo nenhum no cliente: a API não usa chave no navegador — sessão e CSRF bastam.

---

## Engenharia da camada W3D

Trechos reais da camada própria (sanitizados, sem segredos) que mostram como o produto é operado por dentro.

**Gate de assinatura no servidor** — a regra "só dev assinante usa" não é um botão escondido; é a porta da API:

```php
// Gate: só assinante ativo ou admin usa a IA (geração, conversa e ligação).
$planoGate = ww_plano_usuario($usuario, null, $state);
if (($planoGate['plano'] ?? 'gratis') === 'gratis') {
    responder([
        'ok' => false,
        'assinatura_necessaria' => true,
        'erro' => 'O W3D é só para devs e o uso é liberado assim que você assina.',
        'assinatura' => '/w3d/assinatura.php',
        'plano' => 'gratis',
    ], 403);
}
if (!empty($state['settings']['ia_pausada']) && !ww_is_admin($usuario)) {
    responder(['ok' => false, 'erro' => 'A IA está em manutenção rápida.'], 503);
}
```

**Orçamento total de tempo** — a geração tem prazo somando todas as tentativas; a tela espera um pouco mais e avisa "ainda montando" em vez de abortar no meio:

```php
// A tela espera 35s; a API se limita a 25s somando TODAS as tentativas.
$inicio = microtime(true);
$prazo  = $inicio + 25.0;

// Cada tentativa recebe só o tempo que resta do orçamento.
$restante = $prazo - microtime(true);
$timeout  = max(4, min(14, $restante));
```

**Cache de prompts por briefing normalizado** — mesmo briefing, mesmo modelo: resposta pronta, sem nova inferência:

```php
$cacheArq = $cacheDir . '/' . hash('sha256', 'v6|' . $modeloId . '|' . $brief) . '.json';
if (is_file($cacheArq) && filemtime($cacheArq) > time() - 2592000) { // 30 dias
    $c = json_decode((string) file_get_contents($cacheArq), true);
    if (is_array($c) && !empty($c['prompt']) && ($c['fonte'] ?? '') === 'w3d') {
        $prompt = $c['prompt'];
        $fonte  = 'w3d-cache';
    }
}
```

**Limites duros na porta** — método, origem, tamanho e tipo validados antes de qualquer trabalho caro:

```php
if (($_SERVER['REQUEST_METHOD'] ?? '') !== 'POST') {
    responder(['ok' => false, 'erro' => 'Use POST.'], 405);
}
$origem = $_SERVER['HTTP_ORIGIN'] ?? '';
if ($origem !== '' && parse_url($origem, PHP_URL_HOST) !== $host) {
    responder(['ok' => false, 'erro' => 'Origem não permitida.'], 403);
}
$bruto = (string) file_get_contents('php://input', false, null, 0, 8193);
if (strlen($bruto) > 8192) {
    responder(['ok' => false, 'erro' => 'Pedido muito grande.'], 413);
}
```

---

## Assinatura, cotas e gate de devs

Só para devs. Uso liberado após assinar. Qualquer pessoa pode conhecer a interface, mas geração, conversa e ligação só funcionam com assinatura ativa — a regra é aplicada **no servidor**, não só escondida na tela. Nem cache nem fallback furam o gate.

| Estado | O que pode | Resposta da API |
|---|---|---|
| Visitante | Ver a interface e a documentação | `401` com links de login e assinatura |
| Logado, plano Grátis | Conhecer o produto; sem uso da IA | `403 · assinatura_necessaria` |
| Assinante ativo | Gerar, conversar e ligar, dentro da cota do plano | `200` |
| Administrador | Uso livre + painel de controle | `200` |

Inferência custa dinheiro de verdade, então o W3D é sustentado por assinatura: é ela que paga a conta da IA e mantém o produto no ar sem depender de anúncio nem de vender dados. O plano Grátis serve para conhecer; o Pro libera geração, conversa e ligação com cota diária de prompts e cota de voz próprias. Preço e cotas vigentes ficam sempre na [página de assinatura](https://webwild.com.br/w3d/assinatura.php) — configurados no painel, sem deploy, e esta documentação não congela número que pode mudar.

Pagamento via Pix, cartão ou boleto, sem fidelidade: cancelou, o uso pausa no fim do período pago e a conta volta a só conhecer. Ativação automática pelo webhook de pagamento, no mesmo login Google da assinatura. Administrador não tem cota prática — é a conta do dono operando o próprio produto.

O login é com conta Google, via **OAuth 2.0 com PKCE (S256)**, `state` e `nonce` validados no servidor. A sessão vive em cookie `HttpOnly`, `Secure` e `SameSite=Lax`, válido em todo o domínio — entrou na home, continua logado no W3D.

---

## Painel do administrador

Controle geral, separado por partes. O painel `/admin/` é só do dono, com o mesmo login Google, e qualquer outro login recebe `403`. Organizado em abas — uma parte por vez, sem poluição visual:

- **Visão geral** — prompts do dia, usuários gerando, assinantes ativos, receita do mês, estado da IA e do cache.
- **IA e modelos** — estado do serviço e dos perfis W3D 3.4.
- **Assinatura** — nome, preço, cota e visibilidade do plano; assinantes manuais com ativar, renovar, pendente, cancelar e excluir.
- **Integrações** — credenciais e conexões do produto. Segredo é **write-only**: a tela mostra só "configurada", nunca o valor; campo vazio mantém o atual.
- **Notificações** — e-mail destino, ligas por evento (novo assinante, pagamento, erro da IA com teto de 1 por hora), envio de teste e caixa de não lidas.
- **Controle** — pausar a IA para os usuários (admin continua), WhatsApp de vendas e limpeza de cache preservando cotas.
- **Auditoria** — registro das últimas ações administrativas e eventos de pagamento.

---

## Segurança

Fechado por padrão, aberto só onde deve.

- **Autenticação** — OAuth 2.0 com PKCE (S256), `state` e `nonce` validados; sessão em cookie `HttpOnly`, `Secure`, `SameSite=Lax`, guardada fora da pasta pública.
- **CSRF** — token por sessão exigido em toda escrita da API e do painel, comparado em tempo constante.
- **Origem** — chamadas de outra origem são recusadas na porta da API.
- **Segredos fora do site** — credenciais vivem fora da pasta pública, com permissão restrita, e nunca aparecem em tela, pacote ou resposta. No painel, são write-only.
- **Gate no servidor** — plano Grátis não gera nem pelo cache nem pelo fallback: a regra de assinatura vale na API, não só no botão.
- **Limites duros** — tamanho máximo de corpo, teto por campo, rate limit por IP e cotas por usuário e plano.
- **Cabeçalhos** — `no-store` onde há sessão, `nosniff`, CSP e proteção contra incorporação no painel.
- **Webhook autenticado** — token próprio, comparação em tempo constante e processamento idempotente.
- **Erros genéricos** — a API nunca vaza detalhe interno: mensagem legível para o dev, diagnóstico só no admin.

---

## Cache, timeout e performance

Rápido em hospedagem modesta, sem travar a tela.

- **Orçamento de tempo** — a geração tem prazo total no servidor somando todas as tentativas; a tela espera um pouco mais que isso e avisa "ainda montando" em vez de abortar no meio.
- **Cache de prompts** — briefing normalizado reaproveita resultado; limpar o cache pelo admin não zera cotas.
- **Cache de voz** — frases curtas repetidas (saudação, prévia) são servidas prontas.
- **Fallback local** — se a inferência falhar, o servidor monta um prompt de contingência com o briefing real, em vez de devolver erro seco. O campo `fonte` conta a verdade: `local`.
- **Briefing compacto** — a orquestração resume contexto e corta campo longo antes de inferir: menos entrada, resposta mais rápida e barata.
- **Front leve** — fontes locais, ícones SVG, animação só em `transform` e `opacity`, respeito a `prefers-reduced-motion` e economia de dados.

---

## Design system e responsividade

Mesmo corpo, mesma pele. Site, W3D, assinatura, admin e documentação compartilham o mesmo design system: preto com quadriculado sutil, lava amarelo/laranja contida, Inter delicada com títulos leves, muito respiro, logo oficial da Web Wild e ícones SVG de traço fino com microanimação discreta. Nada de emoji, nada de brilho exagerado, nada com cara de template gerado.

- **Menu vertical flush** — desce colado na barra horizontal, como continuação dela, sem tampa, sem vão e sem escurecer a página.
- **Armadura** — botões do menu e das Conversas voam e se remontam encaixando, só com `transform` e opacidade.
- **Composer responsivo** — modelo, voz, ligar e texto sempre dentro da tela, com respiro, em qualquer largura.
- **Leitura confortável** — índice lateral no desktop, chips roláveis no celular, âncoras com margem para a barra fixa.

Fluidez no celular faz parte da beleza: se trava no aparelho do cliente, não está pronto.

---

## Versões e evolução

Construído em ciclos curtos, testado como cliente.

| Marco | O que entrou |
|---|---|
| Nascimento | Gerador de prompts contínuo com o site: mesmo menu, mesmo design, histórico salvo |
| Login próprio | OAuth Google com PKCE, sessão em todo o domínio, API fechada por sessão e CSRF |
| Produto | Admin com integrações e notificações, assinatura com cotas, webhook de pagamento |
| Conversa | Entender antes de gerar, menu Conversas como expansão da barra, animação armadura |
| Modelo | Família W3D 3.4 Swayable com perfis Turbo, Deep, Creative e Técnico |
| Voz | Ditado, ligação ao vivo com onda reativa, opções de voz e voz neural |
| Regra atual | IA só para devs, uso liberado após assinar, gate no servidor |
| Agora | Documentação pública e API própria documentada como produto |

Cada versão é construída fora da produção, testada em celular e desktop como um cliente usaria, e só então publicada como pacote fechado. Correção de defeito vira versão nova — nada de remendo direto no ar.

---

## Limites e boas práticas

Para tirar o melhor do W3D:

- **Briefing bom, prompt bom.** Nome, cidade, o que vende, ação principal, estilo e cores valem mais que qualquer truque.
- **Escolha o perfil pela tarefa:** Turbo para pressa, Deep para estratégia, Creative para marca, Técnico para sistema.
- **Revise antes de construir.** O prompt é engenharia pronta para uso, mas quem assina o projeto é você: confira preços, prazos e dados do cliente.
- **Não cole segredo no briefing.** Senha, chave e dado pessoal de cliente não pertencem a prompt nenhum.
- **Respeite as cotas.** Conversa é livre dentro do plano; geração conta. Rajada de automação contra a API vira `429` e pode suspender o acesso.
- Histórico local ao aparelho: trocou de celular, as conversas antigas não viajam — copie os prompts importantes.
- Fora de sites e sistemas, o W3D recusa. Ele é especialista, não faz-tudo.

---

## Regras de uso

O combinado, em linguagem direta.

- O W3D é uma ferramenta para desenvolvedores criarem sites e sistemas. Uso para spam, golpe, página falsa ou conteúdo ilegal encerra o acesso.
- A assinatura é pessoal, no login Google assinante. Compartilhar conta para furar cota pode suspender o plano.
- Os prompts gerados são seus para usar nos seus projetos. A marca W3D, a interface e esta documentação são da Web Wild.
- Preço, cota e perfis podem evoluir; o que vale é o que a página de assinatura mostra no momento da contratação.
- Manutenção rápida pode pausar a IA por instantes (`503`). Assinante não perde cota por erro do servidor.
- Dúvida, suporte ou proposta comercial: WhatsApp da Web Wild.

---

## Diário de engenharia: como eu construí o W3D

Eu vou contar do meu jeito, simples de ler.

Eu tive a ideia porque eu via um problema todo dia.
Loja boa vendendo só pelo Instagram.
Cliente pesquisando no Google e não achando a loja.
Dev perdendo tempo montando prompt genérico.
E IA respondendo qualquer coisa, sem regra, sem foco.

Eu pensei: e se eu codificasse um cérebro para a minha empresa?
Um cérebro que entende o projeto antes de gerar.
Que conversa igual gente.
Que depois entrega um prompt técnico, pronto para construir.

Foi assim que nasceu o W3D.

### O problema que eu via

Eu construo site para loja.
Eu sei o que um site precisa ter para vender.
Botão de WhatsApp no lugar certo.
Catálogo com preço.
Endereço, horário e mapa.
Foto real, não imagem inventada.
Animação bonita, mas leve no celular fraco.

O problema é que prompt genérico não sabe disso.
Ele entrega texto bonito e vazio.
Aí o dev perde tempo corrigindo.
E o cliente perde venda esperando.

Eu escolhi atacar esse ponto.
Não um chat qualquer.
Um especialista em prompt de site e sistema.

### A primeira decisão que eu tomei

Eu decidi que o W3D seria contínuo com o meu site.
Mesmo menu.
Mesmo design.
Mesma fonte.
Mesmos botões.

Nada de página estranha, com outra cara.
Quem entra na Web Wild e clica em W3D continua no mesmo corpo.
É o organismo vivo que eu defendo.
Site é a presença.
W3D é o cérebro.
Ágile é a operação.
Admin é o controle.
Assinatura é a energia.
API é o sistema nervoso.

### O servidor que eu peguei

Eu coloquei o sistema para rodar na minha hospedagem, no meu servidor.
Eu não quis depender de estrutura cara no começo.
Eu quis provar o produto rodando de verdade, com cliente real usando.

Por isso eu otimizei tudo para rodar leve.
Fonte local, sem depender de CDN.
Ícone em SVG, sem biblioteca pesada.
Animação só em `transform` e `opacity`.
Cache de prompt para não gastar inferência à toa.
Briefing compacto para gastar menos entrada.
Orçamento de tempo para a tela nunca travar esperando.

Se roda leve no meu servidor e fluido no celular do cliente, está certo.
Se trava, eu corrijo. Simples assim.

### Como eu construí, camada por camada

Eu não fiz tudo de uma vez.
Eu fui camada por camada, testando como cliente.

**Primeira camada: a interface.**
Eu codifiquei o composer, o histórico e o menu.
Menu vertical descendo colado no menu horizontal.
Sem tampa, sem vão, sem escurecer a página.
Botão voando e se remontando igual armadura.
Composer responsivo, com respiro, sem cortar nada no celular.

**Segunda camada: o login.**
Eu implementei login Google próprio, com OAuth e PKCE.
Sessão segura, válida no site inteiro.
Entrou na home, continua logado no W3D.
Sem gambiarra de mandar o cliente para outro sistema.

**Terceira camada: a conversa antes do prompt.**
Eu percebi que briefing vago gera prompt genérico.
Então eu codifiquei a conversa primeiro.
Ele entende, pergunta o que falta e só depois gera.
No máximo duas rodadas.
E conversa não gasta cota do cliente.

**Quarta camada: os modelos.**
Eu criei a família W3D 3.4 Swayable.
Cinco perfis com parâmetro real diferente.
Turbo para pressa.
Deep para estratégia.
Creative para marca ousada.
Técnico para sistema.
Swayable para o equilíbrio do dia a dia.

**Quinta camada: a voz.**
Eu coloquei microfone para ditar.
Depois eu fiz a ligação ao vivo.
Ele escuta, transcreve, responde falando.
A onda reage à voz de verdade.
Falar por cima interrompe na hora.
Eu escolhi opções de voz porque voz robótica espanta cliente.

**Sexta camada: assinatura e admin.**
Eu entendi que IA custa dinheiro de verdade.
Então eu codifiquei assinatura para sustentar o produto.
Só dev assinante usa. Regra no servidor, não só na tela.
E eu fiz o painel do administrador para eu controlar tudo.
Integrações, notificações, planos, cotas e auditoria.
Separado por abas, simples e elegante.

**Sétima camada: a API própria e esta documentação.**
Eu documentei o funcionamento como produto.
Endpoint por endpoint.
Erro por erro.
Para qualquer dev sênior ler e entender como eu penso o sistema.

### O que eu aprendi construindo

Eu aprendi que o pedido digitado tem que mandar.
Seletor da interface é sugestão.
Quem sabe do projeto é o dev que escreveu.

Eu aprendi que falhar cedo economiza dinheiro.
Erro de sessão, plano e tamanho eu recuso antes de gastar inferência.

Eu aprendi que fallback honesto vale mais que erro seco.
Se a geração falhar, eu entrego prompt de contingência com o briefing real.
E eu declaro a fonte. Sem maquiagem.

Eu aprendi que fluidez é beleza.
Se trava no meu celular, que é potente, imagina no celular fraco do cliente.

É esse o meu método.
Eu codifico, eu testo como cliente, eu corrijo milimetricamente e só então eu publico.

Daqui para frente, eu detalho cada camada.
Com número, com exemplo e com código.
Do jeito que eu construí.

---

## Manual de engenharia do W3D

As seções anteriores apresentam o produto. Daqui em diante, este README vira o manual de engenharia da camada W3D: como cada decisão é tomada, quais são os limites numéricos, o que acontece em cada erro e como um desenvolvedor sênior deve raciocinar sobre o sistema. Nada aqui é promessa de marketing — são os contratos e comportamentos implementados na versão vigente do produto.

### Princípios que governam o desenho

1. **O pedido do dev manda.** Texto digitado e conversa prevalecem sobre qualquer seletor da interface. Seletor é sugestão; briefing é verdade.
2. **Falhar cedo e barato.** Método, origem, sessão, CSRF, plano e tamanho são validados antes de qualquer trabalho caro. Requisição inválida não consome inferência.
3. **Nada genérico.** Briefing vago dispara conversa, não prompt de template. Nome de negócio nunca é inventado; nicho nunca é presumido contra o texto.
4. **A fonte conta a verdade.** Toda resposta declara de onde veio: `w3d`, `w3d-cache`, `local`, `recusa` ou `w3d-identidade`. O cliente nunca precisa adivinhar.
5. **Gate no servidor, sempre.** Regra comercial não é botão escondido. Assinatura, cota e pausa de manutenção valem na API, inclusive para cache e fallback.
6. **Segredo fora da superfície pública.** Credencial não mora em pacote, tela, resposta ou log de cliente. No painel, segredo é write-only.
7. **Orçamento de tempo total.** A geração tem prazo somando todas as tentativas. A interface espera um pouco mais que o servidor e avisa, em vez de abortar no meio.
8. **Especialista, não faz-tudo.** Fora de sites e sistemas, recusa curta e educada, resolvida sem inferência e sem cota.
9. **Design é parte do produto.** Fluidez no celular, respiro, tipografia delicada e movimento com propósito não são enfeite: são critério de aceite.
10. **Limite declarado vale mais que promessa.** O que ainda não existe — como sincronização de histórico entre aparelhos — é dito como limite, não maquiado.

### O que a camada W3D faz, e o que ela não faz

| Faz | Não faz |
|---|---|
| Conversa para fechar lacunas do briefing | Não inventa nome, preço, prazo ou dado do cliente |
| Gera prompt técnico em blocos testáveis | Não entrega site pronto nem publica nada sozinha |
| Aplica perfis de inferência por tarefa | Não expõe detalhe interno de infraestrutura |
| Controla plano, cota, cache e fallback | Não libera uso fora da assinatura ativa |
| Fala e escuta em ligação pt-BR | Não grava a ligação como produto nem vende dados |
| Registra auditoria e notifica o dono | Não mostra segredo em tela, nem para o admin |

Essa fronteira é deliberada: o W3D é o cérebro que projeta. Quem constrói é a ferramenta do dev, a partir do prompt; quem opera a loja depois é a Ágile; quem vende é o site da Web Wild.

---

## Filosofia: o organismo vivo em detalhe

A metáfora do organismo vivo não é slogan. Ela descreve dependências reais entre as partes do ecossistema e explica por que nenhuma peça é descartável.

### Fluxo de energia do organismo

```mermaid
flowchart LR
    VIS[Visitante] --> SITE[Site Web Wild<br/>presença]
    SITE -->|quer site| WA[WhatsApp / orçamento]
    SITE -->|é dev| W3D[W3D<br/>cérebro]
    W3D -->|prompt técnico| DEV[Dev constrói]
    DEV --> LOJA[Site da loja no ar]
    LOJA --> AGILE[Ágile<br/>operação]
    AGILE -->|agenda e CRM| CLIENTE[Cliente da loja]
    ASS[Assinatura<br/>energia] --> W3D
    ADM[Admin<br/>controle] --> W3D
    ADM --> ASS
    API[API e docs<br/>sistema nervoso] --- W3D
    API --- ADM
```

Leitura do fluxo, órgão por órgão:

- **Presença (site).** É a pele e a cara do organismo: recebe o visitante, mostra planos e showcases, e separa os dois públicos — lojista que quer site e dev que quer a IA.
- **Cérebro (W3D).** Recebe intenção em linguagem natural e devolve especificação de engenharia. Não atende o público final da loja; atende quem constrói.
- **Operação (Ágile).** Depois que o site da loja existe, a rotina — agenda, clientes, lembretes — roda na Ágile, atrás da vitrine.
- **Energia (assinatura).** Inferência custa. A assinatura converte uso em receita recorrente e paga a conta da IA sem anúncio e sem vender dados.
- **Controle (admin).** O dono enxerga o organismo inteiro: uso, assinantes, integrações, notificações e o interruptor de manutenção.
- **Sistema nervoso (API e docs).** O contrato que liga as partes. Sem API documentada, cada integração vira adivinhação; com ela, o comportamento é previsível e testável.

### Por que isso importa para o dev

Um dev que usa o W3D não está comprando "mais um chat". Está plugando no cérebro de um ecossistema que já resolve presença, operação e cobrança. O prompt gerado já nasce sabendo que existe agendamento para embutir, WhatsApp como ação principal da loja brasileira e design system da casa como referência de qualidade. É esse contexto acumulado — regras, limites, anatomia de prompt e testes — que a camada de orquestração carrega em cada geração.

### Regras de convivência entre os órgãos

| Regra | Motivo |
|---|---|
| A página da loja na Ágile nunca é chamada de "site" no marketing | Não canibalizar o site profissional da Web Wild |
| Site novo nasce com agendamento Ágile embutido quando faz sentido | Presença e operação vendem juntas |
| W3D só atende dev assinante | Proteger custo de inferência e posicionamento |
| Admin é uma conta só, a do dono | Controle geral sem superfície de ataque extra |
| Documentação pública não expõe interno | Contrato é comportamento, não implementação |

---

## Pipeline de pensamento, passo a passo

Cada requisição de geração atravessa as mesmas etapas, na mesma ordem. A ordem é o produto: ela garante que erro barato seja recusado antes do trabalho caro e que nenhuma regra comercial seja contornada por atalho.

| # | Etapa | O que acontece | Custo |
|---|---|---|---|
| 1 | Método | Só `POST` é aceito em `api.php` e `tts.php` | Zero |
| 2 | Origem | `Origin` de outro domínio é recusado | Zero |
| 3 | Sessão | Sem login Google, `401` com rotas de login e assinatura | Zero |
| 4 | CSRF | Token da sessão conferido em tempo constante | Zero |
| 5 | Gate de plano | Plano Grátis recebe `403 assinatura_necessaria` | Zero |
| 6 | Pausa | IA em manutenção responde `503` para não-admin | Zero |
| 7 | Tipo e tamanho | JSON obrigatório; corpo acima do teto recebe `413` | Zero |
| 8 | Rate limit por IP | Rajada anti-abuso recebe `429` | Zero |
| 9 | Parse e tetos por campo | Campos cortados nos limites documentados | Zero |
| 10 | Normalização | Acentos e caixa normalizados para decisão de tema | Zero |
| 11 | Identidade | Pergunta de modelo/versão responde na orquestração | Zero |
| 12 | Guarda de tema | Fora de sites/sistemas, recusa curta | Zero |
| 13 | Briefing vazio | Sem descrição e sem nome, `422` | Zero |
| 14 | Contexto | Até 6 mensagens da conversa são incorporadas | Zero |
| 15 | Decisão conversa/geração | Limiar de palavras e rodadas do perfil | Zero |
| 16 | Conversa | Perguntas de fechamento, sem consumir cota | Inferência curta |
| 17 | Cache | Briefing normalizado pode voltar de `w3d-cache` | Zero |
| 18 | Cota | Dia e hora conferidos com trava atômica | Zero |
| 19 | Inferência | Geração no perfil W3D 3.4 escolhido | Cota de geração |
| 20 | Revisão e entrega | Prompt limpo, fonte declarada, cota restante | Zero |
| 21 | Fallback | Falha de inferência vira prompt local com o briefing real | Zero |

Três consequências práticas desse desenho:

- **Identidade e recusa são grátis.** Não faz sentido cobrar cota para dizer o próprio nome ou para recusar uma receita de bolo.
- **Conversa é grátis.** Cobrar por pergunta puniria justamente o comportamento que melhora o prompt final.
- **Cache vem antes da cota.** Se a resposta já existe, o dev não paga de novo pelo mesmo briefing — mas o gate de assinatura vem antes do cache, então plano Grátis não fura a regra pelo atalho.

### Normalização e guarda de tema

Antes de decidir, o texto é normalizado: minúsculas e remoção de acentos. A guarda procura sinais de tema de site/sistema — loja, landing, catálogo, agendamento, delivery, WhatsApp, clínica, academia, oficina e dezenas de outros — e sinais claros de fora do tema, como previsão do tempo, piada, receita, tradução e horóscopo.

A regra é conservadora a favor do dev: havendo sinal de tema, o pedido segue mesmo que contenha palavras ambíguas. Só recusa quando não há sinal de tema e há sinal claro de fora do tema, ou quando é uma pergunta curta genérica. Briefing de projeto escrito de forma incomum não deve ser punido por um classificador apressado.

### O briefing compacto

A orquestração não manda a conversa crua para a inferência. Ela monta um briefing compacto, em uma estrutura fixa:

```text
PEDIDO DO CLIENTE (prevalece sobre nicho/estilo/cores/objetivo
selecionados; em conflito, ignore o selecionado): <descricao>
| conversa: cliente: ... || assistente: ...
| nome: <nome>
| nicho: deduzir do pedido
| obj: <objetivo> | estilo: <estilo> | cores: <cores> | tom: <tom>
| seções: <secao 1>; <secao 2>; ...
```

Por que compacto:

- **Menos entrada, resposta mais rápida e barata.** Campo longo é cortado no teto antes de virar custo.
- **Precedência explícita.** A primeira linha declara que o pedido digitado vence os selecionados. Isso corrigiu, na prática, o defeito clássico de o nicho padrão da interface sequestrar o projeto.
- **Contexto sem ruído.** Só as últimas 6 mensagens da fase de conversa entram, com papel identificado.

### Revisão interna antes de entregar

A instrução de geração manda revisar o próprio rascunho antes de entregar: bloco vago ou repetido é reescrito, dado inventado é removido, nicho trocado é corrigido. O dev recebe só o prompt final, sem assinatura do modelo dentro dele — salvo se o próprio briefing pedir conteúdo sobre o W3D. Prompt bom é especificação, não palco.

---

## Decisão: conversar ou gerar

A decisão mais importante do produto é quando **não** gerar ainda. Prompt gerado cedo demais, com briefing vago, sai genérico — e genérico é o defeito que o W3D existe para evitar.

### A regra, com números

A orquestração conta as palavras do pedido somadas às respostas do cliente na conversa e compara com o limiar do perfil escolhido:

| Perfil | Limiar de palavras (1ª rodada) | Rodadas máximas de conversa |
|---|---:|---:|
| Swayable | 13 | 2 |
| Turbo | 8 | 1 |
| Deep | 16 | 2 |
| Creative | 13 | 2 |
| Técnico | 13 | 2 |

Na segunda rodada, o limiar sobe em uma palavra. A conversa só acontece se todas estas condições forem verdadeiras ao mesmo tempo:

1. O dev não pediu geração direta (`direto: true` ou frases como "pode gerar", "manda o prompt", "faz o prompt").
2. Ainda há rodada de conversa disponível no perfil.
3. O total de palavras está abaixo do limiar.

Fora isso, gera. Briefing completo nunca é interrogado; dev impaciente nunca é refém do questionário.

### Exemplos de decisão

| Entrada | Decisão | Por quê |
|---|---|---|
| `loja de carro` | Conversa | 3 palavras, abaixo de qualquer limiar |
| `Clínica odontológica em Caxias/MA, agendamento e convênios` | Conversa ou geração conforme o perfil | Perto do limiar; Deep pergunta mais, Turbo decide |
| `Landing page para oficina de bicicletas elétricas em Teresina, revisão com agendamento pelo WhatsApp, tema verde-limão, tabela de preços e galeria` | Geração direta | Briefing completo, muito acima do limiar |
| `loja de carro, pode gerar` | Geração direta | Pedido explícito encerra a conversa |
| `qual é o seu modelo?` | Identidade | Resolvido na orquestração, sem cota |
| `me passa uma receita de bolo` | Recusa | Fora do tema, sem cota |

### O que a conversa pergunta

No máximo três perguntas curtas por rodada, sempre sobre o que falta de verdade:

- Nome do negócio e cidade.
- O que vende ou atende principalmente.
- Ação principal no site: WhatsApp, agendar ou comprar.
- Estilo e cores imaginados.
- Seções obrigatórias: catálogo com preços, agendamento, galeria.

Se a inferência da conversa falhar, existe pergunta de contingência local, em duas versões — primeira rodada fecha negócio e ação; segunda fecha estilo e seções. O produto nunca fica mudo por falha interna.

### Canal de voz muda a conversa

Com `canal: "ligacao"`, a resposta de conversa vira fala: no máximo duas frases curtas e uma pergunta simples, sem listas, sem numeração e sem markdown. Quem está no telefone não lê bullet point. O prompt final, quando gerado na ligação, é resumido em voz e salvo inteiro na conversa escrita.

---

## Perfis de modelo em profundidade

Os cinco perfis compartilham orquestração, guarda de tema, gate e anatomia de prompt. O que muda é parâmetro real de inferência e de comportamento:

| Parâmetro | Swayable | Turbo | Deep | Creative | Técnico |
|---|---:|---:|---:|---:|---:|
| Temperatura | 0,60 | 0,35 | 0,55 | 0,95 | 0,25 |
| Orçamento de geração | 1400 | 900 | 2200 | 1700 | 1800 |
| Orçamento de conversa | 260 | 180 | 380 | 320 | 260 |
| Teto de palavras do prompt | 500 | 320 | 750 | 550 | 600 |
| Rodadas de conversa | 2 | 1 | 2 | 2 | 2 |
| Limiar de palavras | 13 | 8 | 16 | 13 | 13 |
| Profundidade de raciocínio | Mínima | Mínima | Alta | Média | Média |

Como ler essa tabela como engenheiro:

- **Temperatura** controla ousadia. Técnico em 0,25 é quase determinístico: mesma entrada tende à mesma especificação. Creative em 0,95 aceita variar para fugir do template.
- **Orçamento de geração** limita o tamanho da saída. Turbo entrega prompt enxuto de propósito; Deep tem fôlego para detalhar negócio, objeções e conversão.
- **Teto de palavras** é instrução de escrita, não só limite técnico: prompt bom é curto o bastante para ser executado sem ambiguidade.
- **Limiar e rodadas** definem quanta conversa cada perfil tolera antes de gerar. Deep pergunta mais porque promete profundidade; Turbo pergunta menos porque promete velocidade.

### Escolha, persistência e validação

- A escolha do perfil fica salva no aparelho e volta na próxima visita.
- O servidor valida o `id` contra lista fechada. Id desconhecido, antigo ou adulterado cai em `swayable` — nunca quebra, nunca vaza.
- A resposta sempre declara `modelo_publico` e `modelo_id`, para o cliente conferir o que foi usado.
- Perguntar o modelo responde o perfil selecionado no momento, inclusive Turbo, Deep, Creative ou Técnico.

### Qual perfil para qual trabalho

| Trabalho | Perfil recomendado | Motivo |
|---|---|---|
| Landing page de loja local | Swayable | Equilíbrio e velocidade |
| Briefing já fechado com o cliente | Turbo | Decide o resto e entrega enxuto |
| Projeto caro, com estratégia comercial | Deep | Público, objeções e conversão antes do layout |
| Marca que precisa de assinatura visual | Creative | Conceito, motion e 3D com identidade |
| Painel, e-commerce, sistema com regra | Técnico | Estados, validação, performance e aceite |
| Refazer prompt que saiu genérico | Deep | Mais contexto e mais detalhe por bloco |
| Padronizar entregas da agência | Técnico ou Swayable | Saída mais estável entre projetos |

---

## Anatomia completa do prompt, bloco por bloco

Eu codifiquei a saída em nove blocos fixos.
Eu escolhi esse método porque prompt sem estrutura vira texto bonito e inútil.
Com bloco fixo, o dev confere item por item.
E a ferramenta que constrói não precisa adivinhar nada.

| Bloco | O que eu exijo nele | Por que eu exijo |
|---|---|---|
| 1. Stack e entrega | Tecnologia, arquivos, dependências só as necessárias | Sem dependência desnecessária, o site nasce leve |
| 2. Design system | Cores em hex, fonte delicada, escala, espaçamento, raios, sombras | Sem token, cada seção inventa um visual |
| 3. Layout e seções | Seções numeradas, conteúdo real, CTA de WhatsApp | Ordem de leitura é ordem de venda |
| 4. Motion e 3D | Lava reagindo ao toque, fallback, reveal, 60fps | Movimento com propósito, nunca enfeite que trava |
| 5. Responsivo | 390, 768 e 1280, mobile primeiro, toque de 44px | Cliente abre no celular, não no monitor do dev |
| 6. Performance | LCP abaixo de 2,5s, WebP dimensionado, lazy-load | Site lento perde cliente antes de abrir |
| 7. Funcional | Links, botões e formulários com estado de erro e sucesso | Botão que não funciona é venda perdida |
| 8. SEO e acessibilidade | Title, meta, OG, semântica, contraste AA, foco visível | Ser achado e ser usável por todo mundo |
| 9. Critérios de aceite | Checklist objetivo e testável | Pronto é o que passa no teste, não o que parece pronto |

### Exemplo longo comentado

O exemplo abaixo é **ilustrativo**.
Eu escrevi ele para mostrar o formato que eu exijo.
Ele não é saída copiada de um cliente real.

Entrada de exemplo:

```text
Clínica odontológica em Caxias/MA, nome OdontoVida,
agendamento de avaliação pelo WhatsApp, convênios,
equipe com foto real, branco com azul, visual premium claro.
```

Saída de exemplo, no formato dos nove blocos:

```text
1) STACK E ENTREGA
HTML, CSS e JavaScript puros, sem framework.
Arquivos: index.html, css/site.css, js/site.js, imagens/.
Nenhuma dependência externa além da fonte local.
Entregar pacote fechado, testado em 390, 768 e 1280.

2) DESIGN SYSTEM
Fundo #ffffff, texto #0b1526, azul principal #0a6bff,
azul profundo #0030c9, apoio #eef4ff.
Fonte Inter local, títulos peso 320, corpo peso 400.
Espaçamento em múltiplos de 8px. Raios de 16px e 26px.
Sombra suave, sem brilho exagerado. Nada com cara de template.

3) LAYOUT E SEÇÕES
Hero: nome OdontoVida, promessa curta, botão Agendar avaliação.
Convênios: lista real dos convênios aceitos, sem inventar nenhum.
Equipe: foto real de cada profissional, nome e especialidade.
Tratamentos: implante, ortodontia, clareamento, com descrição curta.
Depoimentos: só depoimento real autorizado pelo cliente.
Endereço, horário e mapa: Caxias/MA, com botão de rota.
Rodapé: contato, WhatsApp e assinatura discreta.

4) MOTION
Reveal suave ao rolar, só transform e opacity.
Hover de botão com transição curta.
Respeitar prefers-reduced-motion desligando o movimento.
Nada de animação que atrase o clique no WhatsApp.

5) RESPONSIVO
Mobile primeiro. Sem rolagem horizontal em nenhuma largura.
Botão de WhatsApp fixo e alcançável com o polegar.
Alvos de toque de no mínimo 44px.
Texto nunca cortado dentro de card.

6) PERFORMANCE
Imagens WebP dimensionadas para o tamanho exibido.
Lazy-load abaixo da dobra.
LCP abaixo de 2,5 segundos em conexão móvel comum.
JavaScript mínimo, sem biblioteca para efeito simples.

7) FUNCIONAL
Todo botão de agendamento abre o WhatsApp com mensagem pronta.
Formulário valida nome e telefone antes de enviar.
Estados de erro e sucesso visíveis e em português claro.
Menu abre e fecha com Esc e clique fora.

8) SEO E ACESSIBILIDADE
Title e meta description com clínica, cidade e serviço.
Open Graph com imagem real da clínica.
HTML semântico, alt em toda imagem, foco visível.
Contraste mínimo AA em texto e botão.

9) CRITÉRIOS DE ACEITE
[ ] Abre sem erro em 390, 768 e 1280.
[ ] WhatsApp abre com a mensagem certa em todos os botões.
[ ] Nenhum convênio inventado na página.
[ ] Nenhuma foto de banco fingindo ser a equipe.
[ ] Sem rolagem horizontal e sem texto cortado.
[ ] LCP abaixo de 2,5s no teste móvel.
```

Repare no que eu **não** deixo entrar:

- Nome de convênio inventado.
- Preço que o cliente não passou.
- Depoimento falso.
- Foto de banco fingindo ser gente real da empresa.
- Lorem ipsum em qualquer seção.

Isso é regra minha, codificada na instrução de geração.
Prompt específico daquele negócio, zero genérico.

### Como eu trato dado que falta

Se o briefing não traz preço, eu não invento preço.
Eu mando escrever "consulte o valor" ou pedir o dado na conversa.
Se não traz nome, eu não invento nome.
Eu uso o negócio descrito pelo cliente.
Se o nicho selecionado briga com o pedido digitado, eu ignoro o selecionado.

Eu já vi esse defeito acontecer: cliente pede clínica e sai prompt de loja de carro porque o seletor nasceu no padrão.
Eu corrigi na raiz: nicho nasce automático, pelo pedido.
E criei guarda para cliente antigo em cache que ainda manda o padrão sem escolher.

---

## API própria, endpoint por endpoint

Eu codifiquei a API no mesmo domínio do produto.
Eu escolhi esse método porque sessão e CSRF ficam simples e seguros.
Não é API aberta para terceiro raspar.
É a superfície oficial do meu produto, fechada por login e assinatura.

### Cabeçalhos que eu uso

| Cabeçalho | Onde | Para que serve |
|---|---|---|
| `Content-Type: application/json; charset=utf-8` | Respostas JSON | Cliente sabe que é JSON em UTF-8 |
| `X-Content-Type-Options: nosniff` | API e voz | Navegador não adivinha tipo de conteúdo |
| `Cache-Control: no-store` | Sessão, API, voz, assinatura, webhook | Resposta com sessão nunca fica em cache |
| `X-W3D-CSRF` | Requisição POST do cliente | Prova que a chamada veio da minha página |
| `Content-Type: audio/wav` | Resposta de voz | Áudio pronto para tocar |
| `X-W3D-Voice` | Resposta de voz | Declara se a fala veio de cache ou geração |

### `GET /w3d/auth/me.php` — quem está logado

Eu uso esse endpoint em qualquer página do site.
Ele me diz se tem sessão, quem é, qual o plano e qual o token CSRF.
Sem cache, sempre fresco.

Exemplo de chamada, em JavaScript:

```js
const r = await fetch('/w3d/auth/me.php', {
  credentials: 'same-origin',
  cache: 'no-store',
});
const sessao = await r.json();
// sessao.logado, sessao.plano, sessao.csrf
```

Resposta de exemplo, com dados fictícios rotulados:

```json
{
  "ok": true,
  "logado": true,
  "usuario": { "nome": "Dev Exemplo", "email": "dev@exemplo.com", "foto": "https://…" },
  "csrf": "token-da-sessao",
  "admin": false,
  "plano": "pro"
}
```

Deslogado, eu devolvo `logado: false` e os campos de usuário, CSRF e plano nulos.
Eu nunca devolvo segredo aqui. Só estado de sessão.

### `POST /w3d/api.php` — conversa, geração e ligação

Esse é o coração.
Um endpoint só, três comportamentos.
Eu decido pelo briefing: conversar, gerar ou recusar.

Limites reais que eu codifiquei:

| Limite | Valor |
|---|---:|
| Corpo JSON máximo | 8.192 bytes |
| `descricao` | até 400 caracteres |
| `nome` e `nicho` | até 80 caracteres cada |
| `objetivo` | até 80 caracteres |
| `estilo` | até 100 caracteres |
| `cores` e `tom` | até 60 caracteres cada |
| `secoes` | até 10 itens, 90 caracteres cada |
| `contexto` | até 6 mensagens, 300 caracteres cada |
| Rate limit anti-abuso | 60 requisições por hora por IP |
| Orçamento total de geração | 25 segundos somando tentativas |
| Espera da tela | 35 segundos, com aviso aos 9 segundos |

Exemplo de chamada completa:

```js
const r = await fetch('/w3d/api.php', {
  method: 'POST',
  credentials: 'same-origin',
  cache: 'no-store',
  headers: {
    'Content-Type': 'application/json',
    'X-W3D-CSRF': sessao.csrf,
  },
  body: JSON.stringify({
    descricao: 'Clínica odontológica em Caxias/MA, agendamento e convênios',
    modelo: 'swayable-tecnico',
    nome: 'OdontoVida',
    nicho: '',
    nicho_explicito: false,
    objetivo: 'agendar avaliação',
    estilo: 'Premium claro, nível Apple/Linear',
    cores: 'branco + azul',
    tom: 'direto e acolhedor',
    secoes: ['hero com agendamento', 'equipe', 'convênios', 'endereço e mapa'],
    contexto: [],
    canal: 'texto',
    direto: false,
  }),
});
const dados = await r.json();
```

Como eu leio cada campo:

- `descricao` é o pedido. Ele prevalece sobre todo o resto.
- `modelo` é o perfil. Fora da lista fechada, eu caio no padrão.
- `nicho` vazio quer dizer: deduz do meu pedido.
- `nicho_explicito` só é verdadeiro quando o dev escolheu de propósito.
- `contexto` carrega a conversa anterior, com papel de cliente ou assistente.
- `canal: "ligacao"` pede resposta oral curta.
- `direto: true` pula a conversa e gera com o que tem.

Resposta de conversa, de exemplo:

```json
{
  "ok": true,
  "conversa": true,
  "mensagem": "Entendi! Qual é a ação principal: WhatsApp, agendar ou comprar?",
  "fonte": "w3d",
  "rodada": 1,
  "modelo_publico": "W3D 3.4 Swayable Técnico",
  "modelo_id": "swayable-tecnico"
}
```

Resposta de geração, de exemplo:

```json
{
  "ok": true,
  "fonte": "w3d",
  "prompt": "1) STACK E ENTREGA — …",
  "plano": "pro",
  "modelo_publico": "W3D 3.4 Swayable Técnico",
  "modelo_id": "swayable-tecnico",
  "cota_restante": 87
}
```

Resposta de identidade, quando perguntam meu modelo:

```json
{
  "ok": true,
  "identidade": true,
  "fonte": "w3d-identidade",
  "modelo_publico": "W3D 3.4 Swayable",
  "modelo_id": "swayable",
  "mensagem": "Sou o W3D 3.4 Swayable, a IA da Web Wild para devs."
}
```

Resposta de recusa fora do tema:

```json
{
  "ok": true,
  "recusado": true,
  "fonte": "recusa",
  "modelo_publico": "W3D 3.4 Swayable",
  "modelo_id": "swayable",
  "mensagem": "Só consigo ajudar com sites e sistemas. Me descreva o projeto."
}
```

### `POST /w3d/tts.php` — a voz da ligação

Eu recebo texto curto e devolvo áudio WAV.
Eu sanitizo o texto no servidor: link e marcação saem fora.
Ligação é conversa, não leitura de documento.

Limites reais que eu codifiquei:

| Limite | Valor |
|---|---:|
| Corpo JSON máximo | 4.096 bytes |
| Texto por fala | até 420 caracteres, cortado em fim de frase quando passa |
| Cache de frase curta | texto até 180 caracteres, válido por 30 dias |
| Rate limit anti-abuso | 180 pedidos por hora por IP |
| Falas por usuário | até 90 por hora |
| Cota de voz do plano Pro | 30.000 caracteres por dia, configurável |
| Áudio entregue | WAV mono, 16 bits, taxa declarada no arquivo |

Vozes públicas que eu ofereço: `calorosa`, `amigavel`, `suave`, `clara` e `leve`.
Voz fora da lista cai na padrão configurada. Nunca quebra.

Exemplo de chamada:

```js
const r = await fetch('/w3d/tts.php', {
  method: 'POST',
  credentials: 'same-origin',
  cache: 'no-store',
  headers: {
    'Content-Type': 'application/json',
    'X-W3D-CSRF': sessao.csrf,
  },
  body: JSON.stringify({
    texto: 'Oi! Eu sou o W3D. Me conta do projeto.',
    voz: 'calorosa',
  }),
});
const audio = await r.blob(); // audio/wav
```

Erro de voz volta em JSON, no mesmo formato da API.
Cliente nunca recebe página de erro HTML onde esperava áudio.

### `GET /w3d/assinatura.php` — planos e checkout

Página pública.
Mostra plano vigente, preço e cota lidos do meu painel.
Eu escolhi ler do painel para mudar preço sem fazer deploy.
Logado, ela mostra o plano atual da conta.
É para cá que a API aponta quem bate no gate.

### `POST /w3d/webhook-asaas.php` — pagamento ativa sozinho

Eu cadastrei esse endpoint para o provedor de pagamento me avisar.
Ele exige token próprio no cabeçalho, comparado em tempo constante.
Corpo acima de 65.536 bytes eu recuso.
A referência externa da cobrança é o e-mail do assinante, o mesmo do login Google.

Eventos reais que eu trato:

| Evento | O que eu faço |
|---|---|
| `PAYMENT_CONFIRMED` | Ativo o Pro por mais 30 dias |
| `PAYMENT_RECEIVED` | Ativo o Pro por mais 30 dias |
| `PAYMENT_OVERDUE` | Marco pendente e notifico |
| `PAYMENT_CREATED` | Marco pendente |
| `PAYMENT_REFUNDED` | Desligo o acesso Pro |
| `PAYMENT_DELETED` | Desligo o acesso Pro |
| `PAYMENT_CHARGEBACK_REQUESTED` | Desligo o acesso Pro |
| `SUBSCRIPTION_DELETED` | Desligo o acesso Pro |

Eu codifiquei idempotência: o mesmo evento entregue duas vezes não duplica assinatura.
Eu guardo os ids já processados e respondo `duplicado: true` na repetição.
Evento sem e-mail na referência eu confirmo, registro e não ativo nada.
Cada evento gera notificação para mim e linha de auditoria.

### Login Google e logout

`GET /w3d/auth/google` inicia o fluxo com `state`, `nonce` e PKCE S256.
O retorno valida tudo antes de criar sessão.
Eu regenero o id da sessão no login, contra fixação de sessão.
O retorno para a página de origem é validado para ser interno.
Logout limpa o cookie nos caminhos do site e do W3D.

### Erros, um por um, sem mistério

| Código | Quando eu devolvo | O que o cliente deve fazer |
|---|---|---|
| `400` | JSON inválido | Corrigir o corpo |
| `401` | Sem sessão, ou token de webhook inválido | Entrar com Google |
| `403` | Origem errada ou CSRF inválido | Recarregar e renovar o token |
| `403` com `assinatura_necessaria` | Logado no plano Grátis | Assinar para liberar o uso |
| `405` | Método diferente de POST | Usar POST |
| `413` | Corpo acima do teto | Encurtar o pedido |
| `415` | Content-Type não é JSON | Mandar JSON de verdade |
| `422` | Briefing vazio ou texto de voz vazio | Descrever o projeto |
| `429` | Rate limit ou cota do plano | Esperar ou subir de plano |
| `503` | IA pausada para manutenção rápida | Tentar de novo em instantes |

Eu nunca vazo detalhe interno em erro.
Mensagem legível para o dev.
Diagnóstico detalhado só no meu painel e no log do servidor.

---

## Ligação e voz: a máquina de estados que eu codifiquei

Eu quis conversa de verdade, não botão de microfone decorativo.
Então eu desenhei a ligação como máquina de estados.
Cada estado tem entrada, saída e limpeza.

```mermaid
stateDiagram-v2
    [*] --> Conectando
    Conectando --> Ouvindo: microfone liberado
    Conectando --> Bloqueado: permissão negada ou sem suporte
    Ouvindo --> Pensando: fala final transcrita
    Pensando --> Falando: resposta pronta
    Falando --> Ouvindo: fala terminou
    Falando --> Ouvindo: dev falou por cima
    Ouvindo --> Mutado: mutar
    Mutado --> Ouvindo: desmutar
    Ouvindo --> Encerrado: encerrar
    Pensando --> Encerrado: encerrar
    Falando --> Encerrado: encerrar
    Bloqueado --> Encerrado: fechar
    Encerrado --> [*]
```

| Estado | O que a tela mostra | O que eu faço por dentro |
|---|---|---|
| Conectando | Preparando a ligação | Peço microfone e preparo analisador de amplitude |
| Ouvindo | Onda reagindo à voz do dev | Transcrevo pt-BR e espero o fim da fala |
| Pensando | Estado de espera curto | Chamo a API com `canal: "ligacao"` |
| Falando | Onda reagindo à minha voz | Toco o áudio e vigio interrupção |
| Mutado | Microfone fechado | Fecho microfone e analisador |
| Bloqueado | Aviso claro de permissão | Texto continua funcionando |
| Encerrado | Tela fecha | Limpo microfone, analisadores e timers |

Decisões que eu tomei na voz:

- **Resposta oral curta.** No máximo duas frases e uma pergunta. Prompt gerado vira resumo falado; o texto inteiro fica salvo.
- **Interrupção de verdade.** Falou por cima, eu paro de falar e volto a ouvir.
- **Guarda anti-eco.** Depois que eu falo, eu espero um instante antes de ouvir, para não transcrever minha própria voz.
- **Onda pela amplitude real.** Não é animação fingida: a onda reage ao volume do microfone e do áudio que eu toco.
- **Troca de voz no meio.** Trocou a voz, eu refalo a frase atual na voz nova, sem cair a ligação.
- **Fallback honesto.** Se a voz do servidor falhar, o navegador fala com voz local pt-BR. A conversa não morre.

---

## Histórico e chats: como eu guardo a conversa

Eu guardo as conversas no aparelho do dev.
Eu escolhi assim para lançar rápido e sem custo de banco por usuário no começo.
E eu declaro o limite: trocou de aparelho, o histórico antigo não viaja.
Sincronização por conta está no meu roteiro, e eu só anuncio quando existir.

Cada conversa guarda:

| Campo | Para que serve |
|---|---|
| `id` estável | Renomear e fixar sem embaralhar a lista |
| Título | Aparece na lista de conversas |
| Descrição do pedido | Restaura o que foi pedido |
| Prompt gerado | Fechar e voltar não perde o trabalho |
| Fonte da resposta | Mostra se veio de geração, cache ou fallback |
| Tema | Classificado pelo pedido digitado, não pelo seletor |
| Contexto da conversa | Restaura as rodadas de pergunta e resposta |

Operações que eu codifiquei, todas por ícone SVG animado:

- Renomear inline, sem sair da lista.
- Fixar e desafixar no topo.
- Copiar o prompt com um toque.
- Apagar com confirmação.
- Apagar todos de uma vez.
- Buscar no histórico pelo título e pelo tema.
- Mostrar mais, em páginas, sem travar a lista.

Em conversa longa, o botão de conversas continua acessível.
Eu não obrigo ninguém a subir a página inteira para abrir o menu.
Isso eu corrigi depois de usar eu mesmo e me irritar.

---

## Autenticação e sessão: como eu fechei a porta

Eu implementei login Google próprio para o W3D.
Não reaproveitei login de outro sistema meu.
Produto sério tem porta própria.

O fluxo que eu codifiquei:

```mermaid
sequenceDiagram
    participant D as Dev
    participant W as W3D
    participant G as Google
    D->>W: clica em Entrar
    W->>W: gera state, nonce e PKCE S256
    W->>G: redireciona para autorizar
    G-->>W: volta com código e state
    W->>W: confere state em tempo constante
    W->>G: troca código com verificador PKCE
    G-->>W: identidade assinada
    W->>W: valida emissor, audiência, validade e nonce
    W->>W: regenera id da sessão
    W-->>D: sessão em cookie seguro
```

Proteções que eu coloquei:

- `state` aleatório de 32 bytes, conferido com comparação em tempo constante.
- `nonce` aleatório de 32 bytes, conferido na identidade recebida.
- PKCE com método S256: o verificador nunca viaja na ida.
- Validação de emissor, audiência, expiração e assunto da identidade.
- Token de acesso descartado depois do login: eu não guardo o que não uso.
- Sessão regenerada no login, contra fixação de sessão.
- Cookie `HttpOnly`, `Secure` e `SameSite=Lax`, válido no domínio inteiro.
- Sessão guardada fora da pasta pública do site.
- Validade de 30 dias, com conferência de idade do login.
- Retorno pós-login só para caminho interno validado. Nada de redirecionar para fora.

O token CSRF nasce com a sessão e vai em toda escrita.
Eu comparo em tempo constante.
Sessão expirada devolve erro claro pedindo recarregar, não erro misterioso.

---

## Assinatura, cotas e o gate que eu codifiquei

Eu decidi: IA só para dev, e só usa depois de assinar.
Eu codifiquei essa regra no servidor, na porta da API e da voz.
Nem cache nem fallback furam o gate.
Botão escondido não é segurança; regra no servidor é.

### Estados da conta

```mermaid
stateDiagram-v2
    [*] --> Visitante
    Visitante --> Gratis: entra com Google
    Gratis --> ProAtivo: pagamento confirmado
    ProAtivo --> Pendente: cobrança vencida
    Pendente --> ProAtivo: pagamento confirmado
    ProAtivo --> Cancelado: estorno ou cancelamento
    Cancelado --> ProAtivo: assina de novo
    ProAtivo --> Gratis: validade termina
```

| Estado | Gera prompt | Conversa | Liga | Vê documentação |
|---|---|---|---|---|
| Visitante | Não | Não | Não | Sim |
| Grátis logado | Não | Não | Não | Sim |
| Pro ativo | Sim, na cota | Sim | Sim, na cota de voz | Sim |
| Pendente | Não | Não | Não | Sim |
| Administrador | Sim, sem cota prática | Sim | Sim | Sim |

### Como eu conto cota

Eu conto geração, não conversa.
Perguntar para entender é grátis dentro do plano.
Identidade e recusa também não contam.
Cache também não conta de novo.

A contagem é por usuário, com trava de arquivo para não perder uso em paralelo.
O dia vira no fuso de São Paulo, que é o dia real do meu cliente.
A resposta de geração devolve `cota_restante` quando aplicável.
Bateu no limite do dia ou da hora, eu devolvo `429` com a rota da assinatura.

Preço e cota vigentes eu configuro no painel, sem deploy.
Por isso esta documentação não congela número de preço.
O que vale é a página de assinatura no momento da contratação.

### Ativação manual e automática

Eu tenho os dois caminhos:

- **Automático:** pagamento confirmado chama meu webhook e ativa por 30 dias.
- **Manual:** eu ativo, renovo, marco pendente, cancelo ou excluo assinante no painel.

Renovação soma 30 dias a partir do maior entre hoje e a validade atual.
Quem paga adiantado não perde dia já pago.
Isso é respeito com o cliente, codificado.

---

## Painel do administrador, aba por aba

Eu fiz o painel para eu operar o organismo inteiro de um lugar só.
Mesmo login Google meu.
Outro login recebe `403`.
Eu organizei em abas porque tela poluída me faz errar.
Uma parte por vez, simples e elegante, sem cara de IA genérica.

| Aba | O que eu controlo nela |
|---|---|
| Visão geral | Prompts do dia, usuários gerando, assinantes ativos, receita do mês, estado da IA e do cache |
| IA e modelos | Estado do serviço e dos perfis W3D 3.4 |
| Assinatura | Nome, preço, cota e visibilidade do plano; assinantes manuais |
| Integrações | Credenciais e conexões, sempre write-only |
| Notificações | E-mail destino, ligas por evento, teste e não lidas |
| Controle | Pausar a IA, WhatsApp de vendas, limpar cache |
| Auditoria | Últimas ações e eventos de pagamento |

Detalhes que eu faço questão:

- **Segredo write-only.** A tela mostra só "configurada". Campo vazio mantém o valor atual. Nem eu vejo o segredo de volta.
- **Pausar a IA não me trava.** Usuário recebe manutenção rápida; eu continuo gerando para testar.
- **Limpar cache não zera cota.** Cache é performance; cota é contrato. Eu não misturo os dois.
- **Notificação com teto.** Erro repetido da IA me avisa no máximo uma vez por hora. Alerta que grita demais vira ruído e eu paro de ler.
- **Auditoria sem segredo.** Registro ação e detalhe curto, nunca credencial.
- **Estado fora da pasta pública.** Planos, assinantes, notificações e auditoria vivem em arquivo protegido, com trava de escrita e permissão restrita.
- **Retenção limitada.** Guardo as últimas 200 notificações, 200 linhas de auditoria e 500 ids de webhook. Histórico infinito em arquivo é convite para problema.

---

## Segurança: ameaça e mitigação, do meu jeito

Eu penso segurança como lista de ataque e resposta.
Cada linha abaixo é uma decisão que eu codifiquei.

| Ameaça | Como eu mitigo |
|---|---|
| Roubo de sessão por script na página | Cookie `HttpOnly`; script não lê o cookie |
| Sessão vazando em rede aberta | Cookie `Secure`, só em HTTPS |
| Site de fora disparando ação logada | `SameSite=Lax`, CSRF por sessão e conferência de origem |
| Fixação de sessão | Regenero o id da sessão no login |
| Código de login interceptado | PKCE S256; sem o verificador, o código não vale |
| Retorno de login forjado | `state` e `nonce` conferidos em tempo constante |
| Redirecionamento para fora após login | Retorno só para caminho interno validado |
| Plano Grátis furando o gate pelo cache | Gate antes do cache, no servidor |
| Rajada de automação gastando inferência | Rate limit por IP, cota por usuário e teto por campo |
| Corpo gigante travando o servidor | Teto de bytes lido antes do parse completo |
| Webhook falso ativando assinatura | Token próprio em tempo constante e idempotência |
| Segredo aparecendo em tela ou pacote | Segredo fora da pasta pública e write-only no painel |
| Erro vazando detalhe interno | Mensagem genérica para o cliente, diagnóstico só para mim |
| Painel incorporado em página de terceiro | Proteção contra incorporação e CSP no admin |
| Resposta com sessão guardada em cache | `Cache-Control: no-store` onde há sessão |
| Tipo de conteúdo adivinhado pelo navegador | `X-Content-Type-Options: nosniff` |

Eu não prometo invencibilidade. Ninguém honesto promete.
Eu prometo fechado por padrão, aberto só onde deve, e correção rápida quando aparece defeito.

---

## Cache, timeout e rate limit: os números que eu escolhi

### Cache de prompts

Eu guardo prompt por briefing normalizado e perfil de modelo.
A chave é hash SHA-256 do briefing com versão do formato.
Validade de 30 dias.
Só reaproveito o que foi geração de verdade, nunca fallback local.
Briefing igual, mesmo perfil: resposta pronta, fonte `w3d-cache`, sem gastar cota.

Eu versiono a chave porque regra muda.
Quando eu mudo a anatomia do prompt, cache antigo não pode responder pela regra nova.

### Cache de voz

Frase curta repetida — saudação, prévia, confirmação — eu sirvo pronta.
Texto até 180 caracteres entra no cache, válido por 30 dias.
Eu confiro a assinatura do arquivo WAV antes de servir.
Cache não gasta cota de voz.

### Orçamento de tempo

Eu já sofri o defeito contrário: tela desistindo antes da API terminar.
Eu corrigi com orçamento total.

| Peça | Tempo |
|---|---:|
| API somando todas as tentativas | até 25 segundos |
| Cada tentativa | só o tempo que resta, entre 4 e 14 segundos |
| Tela esperando | até 35 segundos |
| Aviso "ainda montando" | aos 9 segundos |

Tentativa nova só entra se ainda houver folga real no orçamento.
Nada de empilhar chamada até estourar a paciência do cliente.

### Rate limit em camadas

Eu separo três coisas que muita gente mistura:

| Camada | Limite real | Para quê |
|---|---|---|
| Anti-abuso da API | 60 requisições/hora por IP | Barrar rajada e automação |
| Cota de prompts | Por plano, dia e hora, por usuário | Contrato comercial |
| Anti-abuso de voz | 180 pedidos/hora por IP | Ligação real fala muitas frases curtas |
| Falas por usuário | 90 por hora | Teto de uso humano razoável |
| Cota de voz | Caracteres por dia, por plano | Custo de voz sob controle |

Rate limit protege o servidor.
Cota protege o contrato.
Misturar os dois pune cliente bom e deixa abusador passar.

---

## Capacidade e suportabilidade: começou pequeno, nasceu para escalar

Eu vou falar a verdade sem diminuir o tamanho do sonho.

Hoje o W3D é um projeto inicial.
Ele roda leve na minha hospedagem.
Ele ainda não passou por teste de carga com milhares de pessoas ao mesmo tempo.
Eu não vou inventar um número bonito só para impressionar no README.

Mas eu também não construí um brinquedo descartável.
Eu construí a primeira forma de um organismo.
Pequeno de propósito no começo.
Ambicioso sem vergonha no desenho.

A diferença é simples: projeto inicial não é projeto fraco.
Projeto inicial é projeto que sabe exatamente onde está, o que já aguenta, onde aperta e qual é o próximo degrau quando a demanda chegar.
Eu codifiquei pensando nisso desde o primeiro dia.

### O que já protege o W3D hoje

Eu não deixei a porta aberta para a primeira rajada derrubar tudo.
O que já existe no código vigente:

| Proteção real | Número que eu escolhi | O que ela segura |
|---|---:|---|
| Anti-abuso da API | 60 requisições/hora por IP | Rajada, automação e abuso |
| Anti-abuso de voz | 180 pedidos/hora por IP | Ligação real sem virar enxurrada |
| Falas por usuário | 90 por hora | Teto humano razoável |
| Cota de prompts | Por plano, por dia e por hora | Custo e contrato sob controle |
| Cota de voz | Caracteres por dia, por plano | Voz não vira custo infinito |
| Cache de prompts | Briefing igual por 30 dias | Repetição não gera trabalho novo |
| Cache de voz | Frases curtas por 30 dias | Saudação repetida não é refeita |
| Orçamento da API | Até 25 segundos somando tentativas | Nada fica pendurado sem fim |
| Espera da tela | Até 35 segundos, aviso aos 9 | O dev sabe que ainda está montando |
| Conversa antes do prompt | Não gasta cota de geração | Entender é barato; gerar é o ato caro |
| Recusa fora do tema | Sem inferência | Pedido errado morre na porta |
| Gate de assinatura | Antes de gerar e antes da voz | Só dev assinante consome o cérebro |

Isso não é enfeite.
Isso é suportabilidade desenhada.
Cada limite separa uma coisa da outra: abuso de uso legítimo, conversa de geração, cache de trabalho novo, contrato de proteção do servidor.

Eu prefiro um sistema que diz "calma, chegou no teto" do que um sistema que aceita tudo, cai feio e some com o cliente no meio do caminho.

### Onde aperta de verdade

Eu conheço os gargalos pelo nome.
Não escondo nenhum.

**Primeiro gargalo: a hospedagem atual.**
Hoje eu rodo em hospedagem compartilhada, leve, barata e suficiente para validar o produto com os primeiros devs.
Compartilhada quer dizer vizinho, limite de processo e teto que não é meu.
Para nascer, perfeito.
Para dominar, é só o primeiro degrau.

**Segundo gargalo: a inferência.**
Gerar prompt técnico de verdade custa tempo e custa processamento.
Por isso eu criei perfis: Turbo para o direto, Swayable para o equilíbrio, Deep para o profundo, Creative para o ousado e Técnico para a engenharia seca.
Nem todo pedido merece o cérebro no máximo.
Quem trata tudo igual paga caro e entrega lento.

**Terceiro gargalo: a voz.**
Ligação é o recurso mais sensível: escuta, transcrição, resposta curta e fala de volta, tudo em tempo real, com interrupção e anti-eco.
Por isso a voz tem cota própria, cache de frase curta e limite próprio.
Voz é experiência premium, não torneira aberta.

**Quarto gargalo: estado e histórico.**
Hoje o histórico mora no aparelho do dev, leve e rápido.
Quando a base crescer, conversa, cota e assinatura pedem banco de verdade, com leitura e escrita pensadas para concorrência.
Eu sei disso.
Está no desenho, não é surpresa.

### A escada que eu desenhei

Aqui eu falo de visão e projeção.
Projeção não é medição.
Meta não é resultado.
Eu rotulo porque eu respeito quem lê código.

| Fase | Infraestrutura | O que destrava | Projeção de escala |
|---|---|---|---|
| 1. Inicial, onde eu estou | Hospedagem leve atual, cache, cotas e rate limit | Validar com os primeiros devs assinantes | Dezenas de devs usando com folga |
| 2. VPS própria | Servidor dedicado ao ecossistema, PHP e filas sob meu controle | Processo, memória e tempo de resposta previsíveis | Centenas de devs ativos |
| 3. Filas e cache forte | Fila de geração, cache compartilhado, workers separados | Rajada vira fila organizada, não queda | Centenas a milhares de pedidos/dia com calma |
| 4. Múltiplos workers | Geração e voz em processos separados, escala horizontal | Um worker ocupado não trava o resto | Milhares de devs na base |
| 5. CDN e banco robusto | Arquivos estáticos na borda, banco com réplica e backup sério | Site e documentação voando, estado consistente | Base grande sem o servidor suar |
| 6. Organismo completo | Web Wild, W3D e Ágile em serviços separados e conectados | Cada órgão escala no seu ritmo | Ecossistema, não só uma IA |

Eu não preciso pular para a fase seis amanhã.
Eu preciso não construir a fase um de um jeito que impeça a fase seis.
Foi isso que eu evitei: API própria, camada de orquestração separada, cotas, cache versionado, admin com controle e documentação desde cedo.

Quando a demanda apertar, eu não reescrevo o produto.
Eu troco o degrau embaixo dele.

### Por que eu acredito nessa escala

Porque o W3D não vende "conversa infinita".
Ele vende um trabalho específico: sair com prompt objetivo, técnico e funcional para site e sistema.
Trabalho específico escala melhor que faz-tudo.
Eu consigo prever custo, medir cota, cachear repetição e recusar o que foge do tema antes de gastar qualquer coisa.

E porque ele não está sozinho.
A Web Wild traz o cliente.
O W3D projeta.
A Ágile opera.
O admin controla.
A assinatura financia o crescimento.
Cada assinante novo paga o próximo degrau da escada.
É assim que um projeto inicial vira empresa sem depender de milagre.

### Minha promessa de engenharia

Eu não vou anunciar capacidade que eu não medi.
Quando eu fizer teste de carga, eu publico o número medido, o método e o gargalo encontrado.
Até lá, o que eu afirmo é o que está no código: limites reais, cache real, cotas reais e uma arquitetura que já nasceu separada em camadas.

Começou pequeno de propósito.
Nasceu para escalar sem pedir desculpa.
E eu vou subir essa escada degrau por degrau, com dev assinante financiando o próximo nível.

---

## Por que o W3D é um sistema complexo, e não uma chamada solta

Eu faço questão de mostrar isso com código.
Chamada solta é: manda texto, recebe texto.
O que eu codifiquei tem decisão antes, regra durante e controle depois.

As camadas reais, todas no código vigente:

| Camada | O que ela decide |
|---|---|
| Porta | Método, origem, sessão, CSRF, plano, pausa, tamanho |
| Identidade e tema | Responde nome do modelo e recusa fora do tema sem inferência |
| Contexto | Incorpora até 6 mensagens da conversa com papel identificado |
| Decisão | Conversa ou gera, por limiar de palavras e rodadas do perfil |
| Briefing | Monta pedido compacto com precedência do texto digitado |
| Perfis | Temperatura, orçamento, palavras, rodadas e profundidade por tarefa |
| Anatomia | Nove blocos fixos de prompt, com revisão interna |
| Cache | Briefing normalizado reaproveita geração válida por 30 dias |
| Cotas | Dia e hora por usuário, com trava atômica |
| Tempo | Orçamento total de 25s somando tentativas |
| Fallback | Prompt local com o briefing real quando a geração falha |
| Voz | Ligação com estados, interrupção, anti-eco e cota própria |
| Admin | Planos, integrações, notificações, pausa e auditoria |
| Segurança | PKCE, sessão segura, segredo fora da pasta pública |

### A decisão conversa ou geração, em código

Trecho real da minha camada de decisão, sanitizado:

```php
$palavrasTotal = str_word_count($norm($descricao . ' ' . implode(' ',
    array_map(static fn($m) => $m['texto'], array_filter($contexto,
        static fn($m) => $m['papel'] === 'cliente')))));

$querPrompt = !empty($corpo['direto']) || (bool) preg_match(
    '/(gera|gerar|faz o prompt|manda o prompt|pode gerar|so gera|prompt pronto)/',
    $descNorm);

if (!$querPrompt && $rodada < $variante['rodadas']
    && $palavrasTotal < ($rodada === 0
        ? $variante['limiar']
        : $variante['limiar'] + 1)) {
    // Conversa primeiro: entender antes de gerar. Não gasta cota.
}
```

Eu conto palavra do pedido e das respostas do cliente.
Eu respeito o "pode gerar" a qualquer momento.
Eu limito rodada para conversa não virar interrogatório.

### O contexto persistido, em código

```php
$contexto = [];
foreach ((array) ($corpo['contexto'] ?? []) as $m) {
    if (!is_array($m)) continue;
    $papel = ($m['papel'] ?? '') === 'assistente' ? 'assistente' : 'cliente';
    $texto = $txt($m['texto'] ?? '', 300);
    if ($texto !== '') $contexto[] = ['papel' => $papel, 'texto' => $texto];
    if (count($contexto) >= 6) break;
}
$rodada = count(array_filter(
    $contexto,
    static fn($m) => $m['papel'] === 'assistente'
));
```

Papel fora do esperado eu trato como cliente.
Texto longo eu corto no teto.
Contexto infinito eu não aceito: custo e ruído sobem juntos.

### A montagem do briefing, em código

```php
$brief = 'PEDIDO DO CLIENTE (prevalece sobre nicho/estilo/cores/objetivo '
    . 'selecionados; em conflito, ignore o selecionado): '
    . ($descricao !== '' ? $descricao : '(sem descricao)')
    . ($transcricao !== '' ? " | conversa: {$transcricao}" : '')
    . ($nome !== '' ? " | nome: {$nome}" : '')
    . ($nicho !== '' ? " | nicho selecionado (so se nao conflitar "
        . "com o pedido): {$nicho}" : ' | nicho: deduzir do pedido')
    . " | obj: {$objetivo} | estilo: {$estilo} | cores: {$cores}"
    . " | tom: {$tom}"
    . ' | seções: ' . implode('; ', $secoes);
```

Essa primeira linha é a regra de ouro do meu sistema.
Ela existe porque eu vi o seletor sequestrar o projeto.
Hoje quem manda é o texto do dev.

### O orçamento de tempo, em código

```php
$wwInicio = microtime(true);
$wwPrazo  = $wwInicio + 25.0; // total, somando todas as tentativas

// Cada tentativa recebe só o tempo que resta do orçamento.
$restante = $wwPrazo - microtime(true);
$timeout  = max(4, min(14, $restante));
```

Eu não deixo tentativa nova nascer sem folga.
A tela espera 35 segundos e avisa aos 9.
Cliente nunca fica olhando para o nada sem saber o que está acontecendo.

### O fallback, sem maquiagem

Se a geração falhar, eu monto prompt local com o briefing real.
Nome, pedido, objetivo, estilo, cores, tom e seções entram de verdade.
A fonte volta declarada como `local`.
E eu me notifico do erro, com teto de um aviso por hora para não virar enxurrada.

Fallback bom não finge que deu tudo certo.
Ele entrega o melhor possível e conta a verdade.

### Observabilidade do meu jeito

Eu não opero no escuro:

- Painel mostra prompts do dia e usuários gerando.
- Notificação me avisa de novo assinante e pagamento.
- Erro da IA me avisa com teto anti-enxurrada.
- Auditoria registra ação administrativa e evento de pagamento.
- Log do servidor guarda diagnóstico sem segredo e sem dado do cliente além do necessário.

Sistema complexo sem observabilidade é caixa-preta.
Eu quero enxergar meu organismo funcionando.

---

## Performance, responsividade e design: como eu testo beleza

Eu defendo que fluidez é parte da beleza.
Site bonito que trava é site feio no celular do cliente.

Regras que eu sigo no front:

- Fonte local, sem depender de CDN para o texto aparecer.
- Ícone SVG de traço fino, sem biblioteca de ícone pesada.
- Animação só em `transform` e `opacity`, que o aparelho acelera bem.
- Lava com fallback em CSS quando o aparelho não aguenta o efeito completo.
- Vídeo de showcase em loop, sem capa, só onde ele vende de verdade.
- Imagem dimensionada para o tamanho exibido, em formato leve.
- `prefers-reduced-motion` respeitado: quem pede menos movimento, recebe menos movimento.
- Economia de dados respeitada nas animações pesadas.

Responsividade que eu confiro sempre:

| Largura | O que eu olho |
|---|---|
| 390 | Celular comum: composer inteiro, menu sem corte, toque confortável |
| 768 | Tablet e celular grande: respiro sem desperdício |
| 1280 | Desktop: índice lateral, menu completo, leitura confortável |

Composer é meu ponto de honra.
Modelo, voz, ligar e texto sempre dentro da tela.
Prompt longo com link quebra sem sobrar imagem cortada.
Barra fixa reserva espaço para não tampar a última mensagem.

### Acessibilidade que eu cobro de mim

- Foco visível em botão, link e campo.
- Menu fecha com Esc e devolve o foco para onde estava.
- Alvo de toque de no mínimo 44px.
- Contraste AA em texto e botão.
- Alt em imagem que informa; ícone decorativo fora da leitura.
- Estado da ligação anunciado em texto, não só em cor.
- Seleção de texto liberada onde o dev precisa copiar; bloqueada só onde atrapalha o gesto.

Acessibilidade não é favor.
É o cliente conseguindo usar o que eu construí.

---

## Testes e QA: meu método antes de publicar

Eu construo fora da produção.
Eu testo como cliente, no celular e no computador.
Só então eu publico pacote fechado.
Correção vira versão nova. Nada de remendo direto no ar.

### Matriz que eu rodo a cada versão

| Área | O que eu exerço |
|---|---|
| Home | Carrega, menu abre e fecha, busca, planos, links |
| Login | Entra com Google, persiste entre páginas, sai limpo |
| W3D texto | Briefing vago conversa, briefing completo gera, fora do tema recusa |
| Modelos | Troca perfil, escolha persiste, id inválido cai no padrão |
| Gate | Grátis recebe assinatura necessária; assinante gera; admin livre |
| Histórico | Renomear, fixar, copiar, apagar, buscar, restaurar conversa |
| Voz | Ditado, ligação, interromper, mutar, encerrar, trocar voz |
| Assinatura | Página mostra plano atual; webhook ativa, pendente e cancela |
| Admin | Abas, segredo write-only, pausa da IA, notificação, auditoria |
| Erros | 400, 401, 403, 405, 413, 415, 422, 429 e 503 no formato certo |
| Visual | 390 e 1280 sem rolagem horizontal, sem texto cortado |
| Console | Zero erro de JavaScript nas páginas alteradas |

### Regras de publicação que eu sigo

1. Pacote fechado, sem pasta-raiz, com versão no nome.
2. Permissão de pasta e arquivo conferida depois de extrair.
3. Pastas de showcase e configurações fora do pacote, preservadas.
4. Teste ao vivo depois de publicar, nas mesmas rotas do teste local.
5. Defeito relatado pelo cliente vale mais que meu teste verde.
6. Se eu não consegui testar um fluxo, eu digo qual ficou sem prova.

Eu já aprendi do jeito difícil: prévia bonita no desktop não prova fluidez no celular.
Por isso meu teste inclui largura de celular e, quando dá, aparelho real.

---

## Versões e evolução, contadas por mim

Eu construí em ciclos curtos.
Cada ciclo resolveu um problema real que eu vi usando.

| Marco | Problema que eu vi | O que eu codifiquei |
|---|---|---|
| Nascimento | Prompt genérico de chat comum | Gerador contínuo com o site, mesmo design e menu |
| Login próprio | Cliente caindo em outro sistema para entrar | OAuth Google com PKCE e sessão no domínio inteiro |
| Nicho pelo pedido | Seletor padrão trocando o negócio do cliente | Nicho automático e precedência do texto digitado |
| Conversa antes | Briefing vago virando prompt vazio | Até duas rodadas de pergunta, sem gastar cota |
| Admin e assinatura | Custo de IA sem controle nem receita | Painel por abas, planos, cotas e webhook |
| Modelos | Um comportamento só para todo trabalho | Família 3.4 Swayable com cinco perfis |
| Voz | Digitar briefing longo no celular é ruim | Ditado, ligação, interrupção e opções de voz |
| Gate de devs | Uso aberto queimando custo sem retorno | Só assinante usa, regra no servidor |
| Documentação | Produto bom sem contrato claro | Docs pública, API documentada e este README |

### Meu roteiro honesto daqui para frente

Sem promessa com data que eu não controlo.
Na ordem que faz sentido para o produto:

1. Sincronização de histórico por conta, entre aparelhos.
2. Cobrança automática completa e testada de ponta a ponta.
3. Mais perfis e ajustes finos a partir do uso real dos assinantes.
4. Exportação do prompt em formatos que o dev já usa no fluxo dele.
5. Métricas de qualidade do prompt, sem expor dado de cliente.

Cada item só vira anúncio quando estiver no ar e testado.
Antes disso, é roteiro. Eu não vendo roteiro como produto.

---

## Perguntas de dev sênior, respondidas direto

### Isso é só uma chamada de API com nome bonito?

Não. A chamada é uma camada entre várias.
Antes dela eu decido identidade, tema, conversa, briefing, perfil, cache e cota.
Depois dela eu reviso, declaro fonte, conto uso e trato falha com fallback.
É esse conjunto que eu chamo de W3D.

### Por que conversa não gasta cota?

Porque conversa melhora o prompt final.
Cobrar por pergunta faria o dev pular a etapa que evita prompt genérico.
Eu cobro pela geração, que é onde está o valor e o custo maior.

### Por que o gate vem antes do cache?

Porque cache não pode virar porta dos fundos.
Se plano Grátis recebesse prompt do cache, minha regra comercial seria teatro.
Gate primeiro, cache depois. Sempre.

### O que acontece se a geração falhar no meio?

Eu entrego prompt local montado com o briefing real e declaro `fonte: "local"`.
O dev não fica de mãos vazias.
E eu recebo notificação do erro para corrigir a causa.

### Como vocês evitam prompt genérico?

Quatro travas: conversa antes quando falta contexto, precedência do pedido digitado, anatomia fixa em nove blocos e revisão interna antes de entregar.
Genérico ainda pode acontecer se o briefing for pobre e o dev mandar gerar direto.
Aí a responsabilidade é compartilhada, e eu digo isso na documentação.

### O histórico fica onde?

No aparelho do dev, hoje.
Eu declaro esse limite sem maquiagem.
Sincronização por conta é o próximo passo do roteiro.

### A API é pública para eu integrar no meu sistema?

Hoje ela é a superfície oficial do produto, fechada por sessão e assinatura.
Não é API aberta de terceiros com chave pública.
Se eu abrir integração externa, eu documento contrato, chave e limites antes.

### Como o preço não fica desatualizado na documentação?

Preço e cota moram no meu painel e a página de assinatura lê de lá.
Documentação que congela preço vira mentira em um mês.
Eu prefiro apontar para a fonte viva.

### Voz grava minha ligação?

A ligação transcreve para a conversa e salva o texto na conversa do dev.
Eu não vendo dado, não uso ligação como produto e não exponho áudio de cliente.
Controle de microfone é do dev: mutar e encerrar limpam tudo na hora.

### E se eu mandar segredo no briefing?

Não mande.
Senha, chave e dado pessoal de cliente não pertencem a prompt.
O briefing é cortado em tetos curtos e tratado como texto de projeto, não como cofre.

### Qual perfil eu uso para padronizar minha agência?

Técnico para sistema e Swayable para site de loja.
Temperatura baixa e anatomia fixa dão saída estável entre projetos.
Creative é para quando a marca pede assinatura, não para padrão.

### O que vocês fazem com erro repetido?

Eu me notifico com teto de um aviso por hora por tipo.
Auditoria guarda o evento.
Correção vira versão nova, testada antes de publicar.

---

## Glossário do meu sistema

| Termo | O que significa aqui |
|---|---|
| Briefing | O pedido do dev mais o contexto da conversa |
| Briefing compacto | Briefing resumido em estrutura fixa antes da inferência |
| Camada de orquestração | Minhas regras antes, durante e depois da geração |
| Perfil de inferência | Conjunto de parâmetros de um modelo W3D 3.4 |
| Limiar | Palavras mínimas para gerar sem conversar antes |
| Rodada | Uma pergunta minha e uma resposta do dev |
| Gate | Regra no servidor que libera ou barra o uso |
| Cota | Limite de uso do plano, por dia e por hora |
| Fonte | De onde a resposta veio: geração, cache, local ou recusa |
| Fallback local | Prompt de contingência montado no servidor |
| Organismo vivo | Minha visão do ecossistema conectado |
| Write-only | Segredo que se escreve, mas nunca se lê de volta |
| Idempotência | Repetir o mesmo evento sem duplicar o efeito |
| Orçamento de tempo | Prazo total somando todas as tentativas |
| Anatomia do prompt | Os nove blocos fixos da saída |

---

## Regras de uso, expandidas

Eu escrevo regra em linguagem direta.
Sem letra miúda escondida.

- O W3D é para desenvolvedor criar site e sistema.
- Spam, golpe, página falsa e conteúdo ilegal encerram o acesso.
- Assinatura é pessoal, no login Google assinante.
- Compartilhar conta para furar cota pode suspender o plano.
- Prompt gerado é do dev para usar nos projetos dele.
- Marca W3D, interface e documentação são da Web Wild.
- Preço, cota e perfil podem evoluir; vale a página de assinatura da contratação.
- Manutenção rápida pode pausar a IA por instantes, com erro `503` claro.
- Erro do meu servidor não consome cota do assinante em geração que não concluiu.
- Automação abusiva contra a API recebe `429` e pode suspender o acesso.
- Não cole segredo, senha ou dado pessoal de cliente no briefing.
- Revise preço, prazo e dado do cliente antes de construir. Quem assina o projeto é o dev.

---

## Checklist do dev antes de gerar

Eu deixo esse checklist porque ele evita retrabalho:

- [ ] Nome do negócio e cidade estão no pedido?
- [ ] O que vende ou atende está claro em uma frase?
- [ ] A ação principal está escolhida: WhatsApp, agendar ou comprar?
- [ ] Estilo e cores têm referência concreta, não só "bonito"?
- [ ] Seções obrigatórias estão listadas?
- [ ] Preço que aparece é preço real passado pelo cliente?
- [ ] Foto é real ou está marcado onde entra foto real?
- [ ] Perfil certo para a tarefa foi escolhido?
- [ ] Nenhum segredo foi colado no briefing?
- [ ] Depois de gerar, critérios de aceite foram conferidos um por um?

Briefing bom, prompt bom.
Não tem truque que substitua informação real do projeto.

---

## Como eu quero ser lembrado neste repositório

Eu sou o Walysson, de Caxias/MA.
Eu construí a Web Wild para colocar loja no mapa.
Eu construí a Ágile para operar a loja depois do site.
E eu codifiquei o W3D para ser o cérebro que projeta o próximo site.

Eu não quero parecer grande fingindo.
Eu quero ser grande construindo, testando e corrigindo.
Este README é a prova escrita do meu método: camada por camada, número por número, sem esconder limite.

**Web Wild cria. Ágile opera. W3D pensa junto.**

---

## O ecossistema

**Web Wild cria. Ágile opera. W3D pensa junto.**

- **Web Wild** — sites para lojas e negócios: [webwild.com.br](https://webwild.com.br)
- **W3D** — IA para devs: [webwild.com.br/w3d](https://webwild.com.br/w3d) · [documentação](https://webwild.com.br/w3d/documentacao.php) · [assinatura](https://webwild.com.br/w3d/assinatura.php)
- **Ágile by Web Wild** — agendamento + CRM: [nexcrm.cloud](https://nexcrm.cloud)

<sub>W3D 3.4 Swayable by Web Wild · Caxias/MA · atende todo o Brasil · licença proprietária</sub>
