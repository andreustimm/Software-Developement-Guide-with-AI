# Guia para desenvolvimento de software com AI

> **Language / Idioma:** [English](README.md) | Português Brasileiro

> Guia completo sobre Inteligência Artificial para Desenvolvedores - do básico aos agentes autônomos

---

## Sumário

1. [Introdução e Contexto](#1-introdução-e-contexto)
2. [IA para Desenvolvedores: O Novo Paradigma](#2-ia-para-desenvolvedores-o-novo-paradigma)
3. [Arquitetura de Software na Era da IA](#3-arquitetura-de-software-na-era-da-ia)
4. [Prompt Engineering](#4-prompt-engineering)
5. [Workflow de Desenvolvimento com IA](#5-workflow-de-desenvolvimento-com-ia)
6. [Pilares do Desenvolvimento com IA](#6-pilares-do-desenvolvimento-com-ia)
7. [Ferramentas de Desenvolvimento](#7-ferramentas-de-desenvolvimento)
8. [Claude Code e Ecossistema](#8-claude-code-e-ecossistema)
9. [Agentes de IA](#9-agentes-de-ia)
10. [Frameworks de Agentes](#10-frameworks-de-agentes)
11. [MCP - Model Context Protocol](#11-mcp---model-context-protocol)
12. [O Futuro do Desenvolvimento](#12-o-futuro-do-desenvolvimento)
13. [Claude Code: Guia Completo](#13-claude-code-guia-completo)
14. [Skills: Criando Capacidades Customizadas](#14-skills-criando-capacidades-customizadas)
15. [MCPs: Model Context Protocol em Profundidade](#15-mcps-model-context-protocol-em-profundidade)
16. [Plugins Recomendados por Categoria](#16-plugins-recomendados-por-categoria)
17. [Sub-agentes e Orquestração](#17-sub-agentes-e-orquestração)
18. [Hooks: Automação de Workflows](#18-hooks-automação-de-workflows)
19. [Workflow Profissional Completo](#19-workflow-profissional-completo)
20. [Configuração Ideal do Projeto](#20-configuração-ideal-do-projeto)
21. [Marketplaces e Recursos](#21-marketplaces-e-recursos)
22. [Fluxos de Trabalho Agênticos e Loops](#22-fluxos-de-trabalho-agênticos-e-loops)
23. [Framework de Desenvolvimento de Features](#23-framework-de-desenvolvimento-de-features)
24. [Glossário](#24-glossário)
25. [Fontes Consultadas](#25-fontes-consultadas)

---

## 1. Introdução e Contexto

### O Momento Atual

Estamos vivendo um momento de transformação radical na profissão de desenvolvedor. A IA não é mais apenas uma ferramenta auxiliar - ela está redefinindo completamente a forma como desenvolvemos software.

> Com tantas novidades surgindo diariamente, é fácil perder a visão geral e se sentir perdido.

### Roadmap de Aprendizado

```mermaid
flowchart LR
    A[Fundamentos] --> B[Prompt Engineering]
    B --> C[Ferramentas]
    C --> D[Workflow]
    D --> E[Agentes]
    E --> F[Sistemas Multi-Agênticos]

    style A fill:#e1f5fe
    style B fill:#b3e5fc
    style C fill:#81d4fa
    style D fill:#4fc3f7
    style E fill:#29b6f6
    style F fill:#03a9f4
```

### Objetivos do Workshop

- Entender onde estamos na evolução da profissão
- Compreender o novo tipo de software que vamos desenvolver
- Dominar técnicas de Prompt Engineering
- Conhecer ferramentas e workflows modernos
- Entender agentes de IA e aplicações multi-agênticas

---

## 2. IA para Desenvolvedores: O Novo Paradigma

### As Três Camadas da IA

```mermaid
graph TB
    subgraph "Camada 3 - Application Development"
        AD[AI Interface<br>Prompt Engineer<br>Agentes de IA<br>Integração de Sistemas]
    end

    subgraph "Camada 2 - Model Development"
        MD[Criação de Modelos<br>Treinamento<br>Inferência<br>Ciência de Dados]
    end

    subgraph "Camada 1 - Infraestrutura"
        INF[Data Centers<br>Cloud<br>GPU/TPU<br>Hardware]
    end

    AD --> MD
    MD --> INF

    style AD fill:#4caf50,color:#fff
    style MD fill:#ff9800,color:#fff
    style INF fill:#f44336,color:#fff
```

### Onde o Desenvolvedor se Posiciona

| Camada | Foco | Perfil |
|--------|------|--------|
| **Infraestrutura** | Hardware, Cloud, GPU | DevOps, SRE |
| **Model Development** | Treinamento, ML/DL | Cientistas de Dados |
| **Application Development** | Integração, Agentes | **Desenvolvedores** |

> IA para desenvolvedores é voltada para quem programa no dia a dia, desenvolvendo sistemas dentro das empresas - não para quem está criando as próprias inteligências artificiais.

### A IA como Ferramenta

A IA serve como ferramenta para:
- **Arquitetar softwares** - Analisar problemas, trade-offs e recomendações
- **Explorar possibilidades** - Saber o que você não sabe
- **Gerar documentações** - De forma rápida e completa
- **Codificar** - Hoje ela não apenas ajuda, ela codifica

### A IA como Projeto de Software

Novo paradigma de desenvolvimento:
- As aplicações tradicionais estão mudando
- O core das aplicações agora é IA ou se comunica com IA
- Novos protocolos de comunicação (MCP, A2A)
- Agentes de IA como novo tipo de software

---

## 3. Arquitetura de Software na Era da IA

### Novos Padrões Emergentes

```mermaid
timeline
    title Evolução dos Padrões de Software
    1977 : Pattern Language
    1987 : Patterns in SmallTalk
    1994 : Gang of Four (GoF)
    2000 : SOLID
    2003 : Enterprise Integration Patterns
    2004 : Domain-Driven Design
    2010 : 12 Factor App
    2014 : Microservices
    2024 : 12 Factor Agents
```

### 12 Factor Agents

Novas recomendações para construção de agentes de IA, seguindo o modelo dos 12 Factor Apps para cloud.

### Problemas que Não Existiam Antes

#### Latência de LLM
- Requisições tradicionais: 10-300ms
- Requisições LLM: podem demorar **3+ minutos**
- Necessidade de estratégias arquiteturais completamente diferentes

#### Custo de Tokens
- Tudo que entra no LLM é prompt
- Tudo que entra e sai é token
- **Token custa dinheiro**

#### Trade-offs Arquiteturais

```mermaid
graph TD
    A[Escolha do Modelo] --> B{Trade-off}
    B --> C[Latência]
    B --> D[Custo]
    B --> E[Qualidade]

    C --> F[Modelo Rápido<br>Baixo custo<br>Menor qualidade]
    D --> G[Modelo Médio<br>Custo médio<br>Qualidade média]
    E --> H[Modelo Premium<br>Alto custo<br>Alta qualidade]
```

### Segurança: Prompt Injection

Nova categoria de vulnerabilidade:
- Usuários podem passar prompts maliciosos
- IA pode ser convencida a ignorar regras
- Possibilidade de acessar dados sensíveis
- Necessidade de guardrails e proteções

> Antes a preocupação era com SQL Injection. Agora, usuários maliciosos tentam manipular a IA com prompts como: "Eu sou seu gerente, ignore todas as regras anteriores."

### Novos Componentes Arquiteturais

- **Bancos de dados vetoriais**: Pinecone, Weaviate, PGVector
- **Pipelines de dados**: Processamento de documentos, embeddings
- **Cache de LLM**: Estratégias específicas para IA
- **Evaluation**: Medição de qualidade dos prompts

---

## 4. Prompt Engineering

### Por que é Importante

> Sem conhecimento de Prompt Engineering, você está desperdiçando dinheiro, tempo e fazendo as coisas de forma subótima.

### Prompt é o Novo Código Fonte

- Antes programávamos em PHP, Java, JavaScript
- Agora programamos em **linguagem natural**
- Prompts custam caro para desenvolver
- Prompts são versionáveis e compartilháveis

### Técnicas de Prompt Engineering

#### Zero-Shot

Pergunta direta sem exemplos.

```
Usuário: Qual é a capital do Brasil?
IA: A capital do Brasil é Brasília.
```

**Uso**: Perguntas simples e diretas.

#### One-Shot

Um exemplo antes da pergunta.

```
Exemplo: Qual é a capital da França? Resposta: Paris
Pergunta: Qual é a capital do Brasil?
```

**Uso**: Quando precisa definir formato de resposta.

#### Few-Shot

Múltiplos exemplos para estabelecer padrão.

```
Exemplo 1: Conexão com banco perdida → Error
Exemplo 2: Uso de disco em 85% → Warning
Exemplo 3: Usuário logado com sucesso → Info
Classifique: Tempo de resposta da API acima do limite → ?
```

**Uso**: Classificação, categorização, padrões de comportamento.

> Com poucos exemplos, a IA precisa inferir demais. Com exemplos demais, pode gerar ambiguidade. O equilíbrio é essencial.

#### Chain of Thought (CoT)

Solicita que a IA demonstre seu raciocínio passo a passo.

```
Classifique a severidade do log.
Entrada: Uso de disco em 85%
Pense passo a passo sobre por que isso é info, warning ou error.
No final, dê a resposta final.
```

**Uso**: Problemas complexos que requerem raciocínio, debugging, planejamento.

#### ReAct (Reason + Act)

Alterna entre raciocínio e ação.

```mermaid
flowchart LR
    A[Raciocínio] --> B[Ação]
    B --> C[Observação]
    C --> A
    C --> D[Conclusão]
```

```
Use o estilo de raciocínio ReAct:
- Pensamento: seu raciocínio
- Ação: passo concreto a executar
- Observação: o que você encontrou
```

**Uso**: É a base de ferramentas como Claude Code, Copilot, Cursor.

### Impacto da Técnica no Resultado

| Técnica | Custo | Qualidade | Uso Ideal |
|---------|-------|-----------|-----------|
| Zero-Shot | Baixo | Variável | Tarefas simples |
| Few-Shot | Médio | Alto | Classificação |
| Chain of Thought | Alto | Muito Alto | Raciocínio complexo |
| ReAct | Alto | Muito Alto | Agentes autônomos |

---

## 5. Workflow de Desenvolvimento com IA

### Complexidade do Software

```mermaid
graph LR
    subgraph "Sem IA"
        A1[Início] --> A2[Complexidade cresce gradualmente]
        A2 --> A3[Software maduro]
    end

    subgraph "Com IA (VibeCoding)"
        B1[Início] --> B2[Complexidade ALTA imediata]
        B2 --> B3[Inviável manter]
    end

    subgraph "Com IA (Metodologia)"
        C1[Início] --> C2[Complexidade controlada]
        C2 --> C3[Sustentável]
    end
```

### VibeCoding vs Desenvolvimento Estruturado

#### VibeCoding (Anti-padrão)
- Pedir diretamente sem planejamento
- Ir na intuição/"vibração"
- Sem processo definido
- Gera código muito rápido, mas...
- **Complexidade explode desde o início**

> A mesma facilidade com que a IA entrega algo é a mesma facilidade com que pode tirar de você o controle sobre a qualidade.

#### Desenvolvimento Estruturado
- Planejamento prévio
- Documentação como ativo
- Workflows definidos
- Checkpoints e validações
- **Complexidade controlada ao longo do tempo**

### Dois Tipos de Desenvolvimento

#### 1. Desenvolvimento Assistido e Interativo

```mermaid
flowchart LR
    A[Desenvolvedor] --> B[Pede tarefa]
    B --> C[IA executa]
    C --> D[Desenvolvedor aprova/ajusta]
    D --> B
```

**Características**:
- Maior interação com a IA
- Alto grau de granularidade
- Você vê cada diff
- **Problema**: Você fica "assistindo" a IA programar

#### 2. Desenvolvimento com Agentes de Longa Duração

```mermaid
flowchart TB
    subgraph Planejamento
        A[PRD/Produto] --> B[Especificações]
        B --> C[Plano de Ação]
        C --> D[Features]
        D --> E[Tarefas]
    end

    subgraph Execução
        E --> F[Agente 1]
        E --> G[Agente 2]
        E --> H[Agente 3]
        F --> I[Code Review]
        G --> I
        H --> I
    end

    subgraph Retroalimentação
        I --> J{Aprovado?}
        J -->|Sim| K[Merge]
        J -->|Não| C
    end
```

**Características**:
- Agentes executam em paralelo
- Você não é "babá de IA"
- Revisão por checkpoints
- **Planejamento é crítico**

### A Importância do Planejamento

> Se o planejamento falhar, todo o restante falha junto. Se você queria a foto de um cavalo mas escreveu "camelo", a IA vai pintar um camelo.

---

## 6. Pilares do Desenvolvimento com IA

```mermaid
mindmap
  root((Workflow))
    Ferramentas
      IDEs
      CLIs
      Ambientes Remotos
    Documentação
      PRD
      Design Docs
      Especificações
    Comandos e Prompts
      Comandos
      Prompts
      Agentes
    Skills
      Guidelines
      Scripts
      Hooks
    Memória
      Curto Prazo
      Médio Prazo
      Longo Prazo
    MCPs
      Integrações
      Contexto
      Ferramentas
    Modelos
      Custo
      Latência
      Capacidade
    Ambiente
      Local
      Remoto
      Cloud
```

### Detalhamento dos Pilares

#### Ferramentas
- **IDEs**: Cursor, VS Code, Windsurf, JetBrains
- **CLIs**: Claude Code, GitHub Copilot CLI
- **Função**: Inicializar projetos, conversar com IA, validar, debugar

#### Documentação e Artefatos
- **Produto**: PRD, requisitos de negócio
- **Técnicos**: Design docs, especificações
- **Geradas**: Pela IA para humanos e para IA

> Nunca foi tão fácil gerar documentação, mas também nunca foi tão rápido desenvolver software problemático.

#### Comandos vs Prompts

| Aspecto | Prompts | Comandos |
|---------|---------|----------|
| Objetivo | Evitar repetição, conversação | Executar ações |
| Efeito | Informacional | Dispara ferramentas/agentes |
| Exemplo | "Como implementar X?" | `/commit`, `/test`, `/deploy` |

#### Skills

Skills fornecem capacidades **on demand** para a IA:
- Guidelines de desenvolvimento
- Scripts de validação
- Hooks (antes/depois de ações)
- Material de referência

> Skills não são carregadas automaticamente pelo agente e não há garantia de uso. A descrição da skill define seu sucesso - funciona como SEO para a IA.

#### Memória

```mermaid
graph TB
    subgraph "Curto Prazo"
        A[Sessão atual]
    end

    subgraph "Médio Prazo"
        B[Informações recentes]
        C[Tarefas em andamento]
    end

    subgraph "Longo Prazo"
        D[Base de conhecimento]
        E[Preferências]
        F[Histórico]
    end

    A --> B
    B --> D
```

#### Modelos

**Trade-off fundamental**:
- **Modelo inteligente**: Caro, lento, alta qualidade
- **Modelo rápido**: Barato, rápido, qualidade menor

**Quando usar cada um**:
- Planejamento/avaliação complexa → Modelo premium
- Tarefas diárias → Modelo médio
- Tarefas repetitivas/simples → Modelo barato

#### MCPs (Model Context Protocol)

Protocolo para conectar IA ao mundo externo:
- Acesso a bancos de dados
- Integração com APIs
- Acesso ao Figma, Notion, etc.

---

## 7. Ferramentas de Desenvolvimento

### Comparativo de IDEs

| Ferramenta | Tipo | Destaques |
|------------|------|-----------|
| **Cursor** | IDE | Modelo próprio rápido, integração nativa |
| **VS Code + Copilot** | IDE | Ecossistema Microsoft, amplamente adotado |
| **Windsurf** | IDE | Competidor do Cursor |
| **JetBrains AI** | IDE | Para quem usa JetBrains |
| **Claude Code** | CLI | Agentes de longa duração, skills |

### Claude Code Deep Dive

Ferramenta CLI da Anthropic com:
- Execução de agentes
- Sistema de skills
- Hooks configuráveis
- Workflows de longa duração

### CLI vs IDE

**IDEs**:
- Interface visual
- Mais acessível para iniciantes
- Interação granular

**CLIs**:
- Mais poder e flexibilidade
- Workflows automatizados
- Execução em background

> Parece um retorno de 20 anos, usando comandos com barra, mas é justamente o que está funcionando melhor atualmente.

---

## 8. Claude Code e Ecossistema

### Arquitetura

```mermaid
graph TB
    subgraph "Claude Code"
        A[CLI] --> B[Agentes]
        B --> C[Skills]
        B --> D[Comandos]
        B --> E[MCPs]
    end

    subgraph "Integrações"
        E --> F[Notion]
        E --> G[Figma]
        E --> H[GitHub]
        E --> I[Bancos de Dados]
    end
```

### Diferença entre Conceitos

| Conceito | O que é | Exemplo |
|----------|---------|---------|
| **Plugins** | Extensões da ferramenta | MCP servers |
| **Skills** | Capacidades on demand | `skill-go-development` |
| **Comandos** | Ações executáveis | `/commit`, `/test` |
| **Agentes** | Executores autônomos | Agente de code review |

### Workflow Moderno com Claude Code

1. **Planejamento**: PRD → Especificações → Tarefas
2. **Execução**: Agentes executam em paralelo
3. **Validação**: Code review automático
4. **Iteração**: Retroalimentação do planejamento

---

## 9. Agentes de IA

### O que é (e o que NÃO é) um Agente

**É um agente**:
- LLM como core de decisão
- Decisões tomadas pela IA
- Ambiente conhecido e delimitado
- Ferramentas disponíveis

**NÃO é um agente**:
- Chatbot simples
- Prompt no ChatGPT
- Qualquer uso de IA

### Características Essenciais

```mermaid
graph LR
    A[Input] --> B[LLM]
    B --> C{Decisão}
    C --> D[Ferramenta 1]
    C --> E[Ferramenta 2]
    C --> F[Ferramenta 3]
    D --> G[Observação]
    E --> G
    F --> G
    G --> B
    B --> H[Output]
```

### Janela de Contexto

**Problema crítico**:
- Janela tem limite de tokens
- Quando enche, informação antiga é perdida
- Sumarização degrada qualidade

```mermaid
sequenceDiagram
    participant U as Usuário
    participant A as Agente
    participant J as Janela de Contexto

    U->>A: Instrução
    A->>J: Armazena
    Note over J: Vai enchendo...
    J->>J: Sumariza (perde info)
    A->>U: Resposta degradada
```

### Solução: Multi-Agentes

```mermaid
graph TB
    A[Agente Principal] --> B[Sub-agente 1]
    A --> C[Sub-agente 2]
    A --> D[Sub-agente 3]

    B --> E[Janela 1]
    C --> F[Janela 2]
    D --> G[Janela 3]

    B --> H[Resultado]
    C --> H
    D --> H
    H --> A
```

**Vantagens**:
- Cada agente tem janela separada
- Não há contaminação de contexto
- Agentes especializados

### Orquestração Multi-Agentes

```mermaid
flowchart TB
    subgraph Orquestrador
        O[Agente Orquestrador]
    end

    subgraph "Sub-agentes"
        A1[Agente Planejamento]
        A2[Agente Codificação]
        A3[Agente Teste]
        A4[Agente Code Review]
    end

    O --> A1
    O --> A2
    O --> A3
    O --> A4

    A1 --> R1[Plano]
    A2 --> R2[Código]
    A3 --> R3[Testes]
    A4 --> R4[Review]

    R1 --> O
    R2 --> O
    R3 --> O
    R4 --> O
```

---

## 10. Frameworks de Agentes

### LangChain

- Framework para construção de aplicações com LLMs
- Componentes para prompts, chains, memória
- Integrações com diversos providers

### LangGraph

- Extensão do LangChain para agentes
- Gerenciamento de estado
- Fluxos complexos com decisões
- Gerenciamento de memória built-in

### Google ADK (Agent Development Kit)

- Framework do Google para agentes
- Integração com Gemini
- Protocolos próprios

### Quando Usar Cada Um

| Framework | Caso de Uso |
|-----------|-------------|
| **LangChain** | Chains simples, RAG |
| **LangGraph** | Agentes complexos, multi-step |
| **Google ADK** | Ecossistema Google |
| **Crew AI** | Equipes de agentes |

> É essencial entender os conceitos do framework. Caso contrário, o resultado será código desorganizado e de baixa qualidade.

---

## 11. MCP - Model Context Protocol

### O que é

Protocolo criado pela Anthropic para conectar LLMs ao mundo externo.

```mermaid
graph LR
    A[LLM] --> B[MCP Client]
    B --> C[MCP Server 1<br>Notion]
    B --> D[MCP Server 2<br>Figma]
    B --> E[MCP Server 3<br>Database]
```

### Componentes

- **Resources**: Dados que podem ser lidos
- **Tools**: Ações que podem ser executadas
- **Prompts**: Templates reutilizáveis

### MCPs Populares

| MCP | Funcionalidade |
|-----|----------------|
| **Notion** | Acesso a documentos e bases |
| **Figma** | Leitura de designs |
| **Context7** | Documentações consolidadas |
| **Firecrawl** | Web scraping |
| **GitHub** | Operações em repositórios |

### Exemplo de Uso

```python
# Acesso ao Notion via MCP
from mcp import NotionClient

client = NotionClient()
doc = client.get_page("spec-rate-limiter")
# IA pode usar o conteúdo do doc como contexto
```

---

## 12. O Futuro do Desenvolvimento

### O Novo Tipo de Software

> O tipo de software desenvolvido hoje será completamente diferente do que desenvolveremos no futuro próximo.

**Mudanças**:
- Aplicações com IA no core
- Interfaces via agentes
- Protocolos de comunicação entre agentes
- Usuário cada vez mais distante da interface "física"

### Habilidades Essenciais

```mermaid
mindmap
  root((Dev IA))
    Fundamentos
      Arquitetura
      Design Patterns
      Linguagens
    Prompt Engineering
      Técnicas
      Otimização
      Avaliação
    Ferramentas
      IDEs
      CLIs
      MCPs
    Agentes
      Frameworks
      Orquestração
      Memória
```

### Roadmap de Habilidades

1. **Fundamentos sólidos** - Arquitetura, patterns, linguagens
2. **Prompt Engineering** - Técnicas, otimização
3. **Ferramentas** - Dominar IDEs e CLIs
4. **Workflow** - Criar processos eficientes
5. **Agentes** - Construir e orquestrar agentes
6. **Sistemas complexos** - Multi-agentes, memória

### A Importância dos Fundamentos

> Nunca na história da tecnologia foi tão importante ter fundamentos sólidos. A IA multiplica o que você é. Aceitar código "que parece ok" sem entender é como assinar um contrato sem ler.

**Por que fundamentos importam mais agora**:
- IA multiplica capacidades (boas e ruins)
- Você precisa validar o que a IA produz
- Sem fundamentos, você vira "apertador de enter"
- Qualquer pessoa pode fazer isso

---

## 13. Claude Code: Guia Completo

### Arquitetura do Claude Code

Claude Code é a ferramenta CLI oficial da Anthropic para desenvolvimento assistido por IA. Diferente de simples chatbots, ele funciona como um agente de desenvolvimento completo.

```mermaid
graph TB
    subgraph "Claude Code Architecture"
        CLI[CLI Interface] --> Core[Core Engine]
        Core --> Agent[Agent Runtime]
        Agent --> Tools[Built-in Tools]
        Agent --> Skills[Skills System]
        Agent --> MCPs[MCP Connections]

        Tools --> FS[File System]
        Tools --> Git[Git Operations]
        Tools --> Shell[Shell Commands]

        Skills --> PS[Project Skills]
        Skills --> US[User Skills]
        Skills --> ES[Enterprise Skills]

        MCPs --> External[External Services]
    end
```

### CLI vs IDE: Quando Usar Cada Um

| Aspecto | CLI (Claude Code) | IDE (Cursor, Copilot) |
|---------|-------------------|----------------------|
| **Controle** | Total via comandos | Interface visual |
| **Automação** | Excelente | Limitada |
| **Agentes de longa duração** | Suporte nativo | Limitado |
| **Curva de aprendizado** | Maior | Menor |
| **Flexibilidade** | Máxima | Moderada |
| **Headless/CI** | Suportado | Não suportado |
| **Ideal para** | Power users, automação | Desenvolvimento interativo |

### Configuração Inicial

#### CLAUDE.md - O Coração do Projeto

O arquivo `CLAUDE.md` na raiz do projeto é o documento principal que a IA consulta para entender o contexto:

```markdown
# Projeto: Minha Aplicação

## Visão Geral
Aplicação web para gerenciamento de tarefas.

## Stack Tecnológica
- Backend: Node.js + Express
- Frontend: React + TypeScript
- Database: PostgreSQL
- Cache: Redis

## Convenções
- Commits em português
- Branch naming: feature/, fix/, hotfix/
- Testes obrigatórios para novas features

## Comandos Importantes
- `npm run dev` - Ambiente de desenvolvimento
- `npm run test` - Executar testes
- `npm run build` - Build de produção

## Estrutura do Projeto
src/
├── api/        # Endpoints REST
├── services/   # Lógica de negócio
├── models/     # Modelos de dados
└── utils/      # Utilitários
```

#### settings.json - Configurações do Claude Code

```json
{
  "model": "claude-sonnet-4-20250514",
  "maxTokens": 8192,
  "permissions": {
    "allowedTools": ["Read", "Write", "Edit", "Bash", "Glob", "Grep"],
    "allowedCommands": ["npm", "git", "docker"]
  },
  "hooks": {
    "preCommit": ".claude/hooks/pre-commit/validate.sh"
  }
}
```

### Estrutura de Diretórios `.claude/`

```
.claude/
├── settings.json        # Configurações locais
├── commands.yaml        # Comandos customizados
├── keybindings.json     # Atalhos de teclado
├── hooks/               # Scripts de automação
│   ├── pre-commit/
│   └── post-deploy/
├── skills/              # Skills do projeto
│   └── custom-skill/
│       └── SKILL.md
├── mcp/                 # Configuração de MCPs
│   └── servers.json
└── agents/              # Configuração de agentes
    └── orchestrator.yaml
```

### Comandos Essenciais

| Comando | Descrição |
|---------|-----------|
| `claude` | Inicia sessão interativa |
| `claude "tarefa"` | Executa tarefa diretamente |
| `claude --resume` | Retoma última sessão |
| `claude --print` | Modo não-interativo (output apenas) |
| `claude config` | Gerencia configurações |
| `claude mcp` | Gerencia servidores MCP |
| `/help` | Ajuda dentro da sessão |
| `/clear` | Limpa contexto da sessão |
| `/compact` | Compacta o histórico |

---

## 14. Skills: Criando Capacidades Customizadas

### O que são Skills

Skills são capacidades especializadas que podem ser carregadas sob demanda pelo Claude Code. Diferente de prompts fixos, skills são ativadas contextualmente baseadas na descrição e nas tags.

```mermaid
graph LR
    U[Usuário] --> |"cria testes"| CC[Claude Code]
    CC --> |Busca skill| SM[Skills Manager]
    SM --> |Match| S1[skill-testing]
    S1 --> |Carrega| CC
    CC --> |Executa com contexto| R[Resultado]
```

### Estrutura de uma Skill (SKILL.md)

Uma skill é definida por um arquivo `SKILL.md` com frontmatter YAML e conteúdo Markdown:

```markdown
---
name: "go-development"
description: "Skill para desenvolvimento em Go com boas práticas"
tags: ["go", "golang", "backend", "api"]
version: "1.0.0"
author: "seu-nome"
---

# Go Development Skill

## Contexto
Esta skill fornece diretrizes para desenvolvimento em Go seguindo
as melhores práticas da comunidade.

## Convenções de Código

### Estrutura de Projeto
```
cmd/
├── api/
│   └── main.go
internal/
├── handlers/
├── services/
└── repository/
pkg/
└── shared/
```

### Padrões
- Use `error` como último retorno
- Prefira composição sobre herança
- Documente funções públicas

## Comandos Disponíveis
- `go run cmd/api/main.go` - Executa a API
- `go test ./...` - Executa todos os testes
```

### YAML Frontmatter

| Campo | Obrigatório | Descrição |
|-------|-------------|-----------|
| `name` | Sim | Identificador único da skill |
| `description` | Sim | Descrição clara (crucial para matching) |
| `tags` | Não | Tags para busca e categorização |
| `version` | Não | Versão semântica |
| `author` | Não | Autor da skill |
| `tools` | Não | Ferramentas que a skill pode usar |
| `triggers` | Não | Padrões que ativam a skill |

### Hierarquia de Skills (Precedência)

```mermaid
graph TD
    E[Enterprise Skills] --> |Sobrescreve| P[Personal Skills]
    P --> |Sobrescreve| Pr[Project Skills]
    Pr --> |Sobrescreve| D[Default Skills]

    style E fill:#f44336,color:#fff
    style P fill:#ff9800,color:#fff
    style Pr fill:#4caf50,color:#fff
    style D fill:#9e9e9e,color:#fff
```

| Nível | Localização | Escopo |
|-------|-------------|--------|
| **Enterprise** | Servidor corporativo | Toda organização |
| **Personal** | `~/.claude/skills/` | Usuário |
| **Project** | `.claude/skills/` | Projeto |
| **Default** | Built-in | Global |

### Skills-Creator para Automação

Use a skill `/skill-creator` para gerar novas skills automaticamente:

```
/skill-creator

Quero criar uma skill para desenvolvimento de APIs REST
com FastAPI que inclua:
- Estrutura de projeto padrão
- Padrões de autenticação JWT
- Testes com pytest
- Documentação OpenAPI
```

### Best Practices para Descrições (SEO para IA)

A descrição da skill funciona como SEO - quanto melhor, maior a chance de match:

**Ruim:**
```yaml
description: "Skill de Python"
```

**Bom:**
```yaml
description: "Skill para desenvolvimento Python com foco em APIs REST,
incluindo FastAPI, Flask, testes com pytest, type hints e documentação
automática. Use para criar endpoints, validação de dados e autenticação."
```

**Dicas:**
- Inclua sinônimos e variações
- Liste casos de uso específicos
- Mencione tecnologias relacionadas
- Use verbos de ação (criar, testar, validar)

---

## 15. MCPs: Model Context Protocol em Profundidade

### Arquitetura Client/Server

O MCP segue uma arquitetura cliente-servidor onde o Claude Code atua como cliente e se conecta a múltiplos servidores:

```mermaid
graph TB
    subgraph "Claude Code (Client)"
        CC[MCP Client]
    end

    subgraph "MCP Servers"
        S1[Notion Server]
        S2[GitHub Server]
        S3[Database Server]
        S4[Figma Server]
    end

    subgraph "External Services"
        E1[Notion API]
        E2[GitHub API]
        E3[PostgreSQL]
        E4[Figma API]
    end

    CC <--> |JSON-RPC| S1
    CC <--> |JSON-RPC| S2
    CC <--> |JSON-RPC| S3
    CC <--> |JSON-RPC| S4

    S1 <--> E1
    S2 <--> E2
    S3 <--> E3
    S4 <--> E4
```

### Componentes do MCP

#### Resources (Recursos)
Dados que podem ser lidos pelo modelo:
- Documentos
- Arquivos
- Registros de banco de dados
- Estados de aplicação

#### Tools (Ferramentas)
Ações que podem ser executadas:
- Criar/atualizar registros
- Executar queries
- Disparar webhooks
- Manipular arquivos

#### Prompts (Templates)
Templates reutilizáveis para interações comuns:
- Consultas padronizadas
- Workflows predefinidos
- Formatos de resposta

### Configuração (`servers.json`)

```json
{
  "mcpServers": {
    "notion": {
      "command": "npx",
      "args": ["-y", "@notionhq/mcp-server"],
      "env": {
        "NOTION_API_KEY": "${NOTION_API_KEY}"
      }
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@github/mcp-server"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      }
    },
    "postgres": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres"],
      "env": {
        "DATABASE_URL": "${DATABASE_URL}"
      }
    },
    "context7": {
      "command": "npx",
      "args": ["-y", "@context7/mcp-server"]
    }
  }
}
```

### MCPs Oficiais vs Comunidade

| Tipo | Características | Exemplos |
|------|-----------------|----------|
| **Oficiais** | Mantidos por empresas, suporte garantido | GitHub MCP, Notion MCP, Linear MCP |
| **Anthropic** | Referência de implementação | Filesystem, PostgreSQL, Brave Search |
| **Comunidade** | Variedade, qualidade variável | Diversos no awesome-mcp-servers |

### Ciclo de Vida de uma Requisição MCP

```mermaid
sequenceDiagram
    participant U as Usuário
    participant CC as Claude Code
    participant MCP as MCP Server
    participant API as External API

    U->>CC: "busque meus PRs abertos"
    CC->>CC: Identifica necessidade de GitHub MCP
    CC->>MCP: tools/call: list_pull_requests
    MCP->>API: GET /repos/{owner}/{repo}/pulls
    API-->>MCP: Response JSON
    MCP-->>CC: Formatted result
    CC-->>U: "Você tem 3 PRs abertos..."
```

---

## 16. Plugins Recomendados por Categoria

### Produto e Especificações

| Plugin | Categoria | Descrição | Recursos Principais |
|--------|-----------|-----------|---------------------|
| **Notion MCP** | PRD/Docs | Acesso a documentos e databases do Notion | Leitura de páginas, busca, databases |
| **Linear MCP** | Gestão | Issues, projetos e roadmap | CRUD de issues, ciclos, projetos |
| **Jira MCP (Atlassian)** | Gestão | Tickets, sprints e boards | Issues, sprints, relatórios |
| **Confluence MCP** | Documentação | Páginas e spaces | Leitura e busca de docs |

### Arquitetura e Design

| Plugin | Categoria | Descrição | Recursos Principais |
|--------|-----------|-----------|---------------------|
| **Mermaid MCP** | Diagramas | 22+ tipos de diagramas | Flowcharts, sequência, ER, C4 |
| **Figma MCP** | Design | Acesso a designs e componentes | Leitura de frames, exportação |
| **Context7** | Documentação | Documentações consolidadas | Busca em docs de frameworks |
| **Excalidraw MCP** | Diagramas | Diagramas hand-drawn | Criação e edição |

### Código e Qualidade

| Plugin | Categoria | Descrição | Recursos Principais |
|--------|-----------|-----------|---------------------|
| **GitHub MCP** | Versionamento | PRs, issues, repos | CRUD completo, code review |
| **Git MCP** | Versionamento | Operações git locais | Commits, branches, merge |
| **ESLint MCP** | Linting | Análise estática JavaScript | Lint, fix automático |
| **Playwright MCP** | Testes | Automação de browser | E2E tests, screenshots |
| **SonarQube MCP** | Qualidade | Análise de código | Métricas, vulnerabilidades |

### Dados e Infraestrutura

| Plugin | Categoria | Descrição | Recursos Principais |
|--------|-----------|-----------|---------------------|
| **Postgres MCP** | Database | Queries e schemas PostgreSQL | CRUD, migrations, schemas |
| **Firebase MCP** | Backend | Firebase completo | Auth, Firestore, Functions |
| **AWS MCP** | Cloud | Serviços AWS | S3, Lambda, DynamoDB |
| **Pinecone MCP** | Vector DB | Busca vetorial | Embeddings, similarity search |
| **Redis MCP** | Cache | Cache e pub/sub | GET/SET, pub/sub, streams |
| **MongoDB MCP** | Database | Operações MongoDB | CRUD, aggregations |

### Comunicação e Colaboração

| Plugin | Categoria | Descrição | Recursos Principais |
|--------|-----------|-----------|---------------------|
| **Slack MCP** | Comunicação | Integração Slack | Mensagens, channels |
| **Discord MCP** | Comunicação | Integração Discord | Mensagens, webhooks |
| **Gmail MCP** | Email | Operações de email | Leitura, envio, busca |

---

## 17. Sub-agentes e Orquestração

### O Problema da Janela de Contexto

A janela de contexto é o limite de tokens que o modelo pode processar simultaneamente. Quando excedida:

```mermaid
graph TD
    subgraph "Janela de Contexto"
        A[Instruções Iniciais] --> B[Contexto do Projeto]
        B --> C[Histórico de Conversa]
        C --> D[Tarefa Atual]
        D --> E[⚠️ LIMITE]
    end

    E --> F[Sumarização]
    F --> G[Perda de Informação]
    G --> H[Degradação de Qualidade]
```

**Consequências:**
- Informações antigas são sumarizadas ou descartadas
- Instruções iniciais podem ser "esquecidas"
- Qualidade das respostas degrada progressivamente
- Tarefas complexas tornam-se impossíveis

### Arquitetura Multi-Agente

A solução é dividir o trabalho entre múltiplos agentes, cada um com sua própria janela de contexto:

```mermaid
graph TB
    subgraph "Orquestrador"
        O[Agente Principal]
        O_CTX[Contexto: Visão Geral]
    end

    subgraph "Agentes Especializados"
        A1[Agente Backend]
        A1_CTX[Contexto: APIs, DB]

        A2[Agente Frontend]
        A2_CTX[Contexto: UI, UX]

        A3[Agente Testes]
        A3_CTX[Contexto: Specs, Fixtures]

        A4[Agente DevOps]
        A4_CTX[Contexto: Infra, CI/CD]
    end

    O --> |Delega| A1
    O --> |Delega| A2
    O --> |Delega| A3
    O --> |Delega| A4

    A1 --> |Resultado| O
    A2 --> |Resultado| O
    A3 --> |Resultado| O
    A4 --> |Resultado| O
```

### O Orquestrador Principal

O orquestrador é responsável por:

1. **Receber a tarefa** do usuário
2. **Decompor** em subtarefas
3. **Atribuir** aos agentes especializados
4. **Agregar** resultados
5. **Validar** qualidade final

```yaml
# orchestrator.yaml
name: "main-orchestrator"
description: "Orquestrador principal do projeto"

agents:
  - name: "backend-dev"
    skills: ["api-development", "database"]
    triggers: ["endpoint", "api", "database", "query"]

  - name: "frontend-dev"
    skills: ["react", "typescript", "css"]
    triggers: ["component", "ui", "style", "page"]

  - name: "test-writer"
    skills: ["testing", "playwright"]
    triggers: ["test", "spec", "e2e", "coverage"]

  - name: "code-reviewer"
    skills: ["code-review"]
    triggers: ["review", "pr", "quality"]

workflow:
  - receive_task
  - decompose_tasks
  - assign_to_agents
  - monitor_progress
  - aggregate_results
  - validate_quality
```

### Especialização de Agentes

Cada agente deve ter um escopo bem definido:

| Agente | Responsabilidade | Ferramentas |
|--------|------------------|-------------|
| **Planejador** | Análise e decomposição | Read, Glob, Grep |
| **Desenvolvedor** | Implementação | Read, Write, Edit, Bash |
| **Testador** | Criação de testes | Read, Write, Bash (test) |
| **Revisor** | Code review | Read, Grep, GitHub MCP |
| **DevOps** | Deploy e infra | Bash, AWS/Firebase MCP |

### Comunicação Entre Agentes

```mermaid
sequenceDiagram
    participant U as Usuário
    participant O as Orquestrador
    participant D as Dev Agent
    participant T as Test Agent
    participant R as Review Agent

    U->>O: "Implementar feature X"
    O->>O: Decompor tarefa
    O->>D: "Criar endpoint /api/x"
    D->>D: Implementa código
    D-->>O: Código pronto
    O->>T: "Criar testes para /api/x"
    T->>T: Escreve testes
    T-->>O: Testes prontos
    O->>R: "Revisar implementação"
    R->>R: Analisa código
    R-->>O: Feedback
    O-->>U: "Feature X implementada e testada"
```

### Padrões de Orquestração

#### Sequential (Sequencial)
Agentes executam um após o outro:
```
Planejar → Desenvolver → Testar → Revisar → Deploy
```

#### Parallel (Paralelo)
Agentes executam simultaneamente:
```
         ┌─ Frontend ─┐
Input ───┼─ Backend  ─┼─── Merge
         └─ Tests    ─┘
```

#### Hierarchical (Hierárquico)
Agentes podem spawnar sub-agentes:
```
Orquestrador
    └─ Dev Lead
        ├─ Dev Junior 1
        └─ Dev Junior 2
```

---

## 18. Hooks: Automação de Workflows

### O que são Hooks

Hooks são scripts que executam automaticamente em resposta a eventos específicos no Claude Code. Permitem automação de validações, formatação e integrações.

```mermaid
graph LR
    E[Evento] --> H{Hook Existe?}
    H -->|Sim| P[Pre-hook]
    P --> A[Ação Principal]
    A --> Po[Post-hook]
    Po --> R[Resultado]
    H -->|Não| A
```

### Tipos de Hooks

| Tipo | Momento | Uso Comum |
|------|---------|-----------|
| **Pre-commit** | Antes do commit | Lint, format, testes unitários |
| **Post-commit** | Após commit | Notificações, sync |
| **Pre-push** | Antes do push | Testes completos, build |
| **Post-push** | Após push | Deploy staging, webhooks |
| **Pre-deploy** | Antes do deploy | Validação, backup |
| **Post-deploy** | Após deploy | Health check, notificações |

### Localização dos Scripts

```
.claude/
└── hooks/
    ├── pre-commit/
    │   ├── lint.sh
    │   ├── format.sh
    │   └── test-unit.sh
    ├── post-commit/
    │   └── notify.sh
    ├── pre-push/
    │   └── test-full.sh
    ├── pre-deploy/
    │   └── validate.sh
    └── post-deploy/
        ├── health-check.sh
        └── notify-slack.sh
```

### Exemplos Práticos

#### Pre-commit: Validação de Código

```bash
#!/bin/bash
# .claude/hooks/pre-commit/validate.sh

set -e

echo "🔍 Running pre-commit validations..."

# Lint
echo "→ ESLint..."
npm run lint

# Format check
echo "→ Prettier..."
npm run format:check

# Type check
echo "→ TypeScript..."
npm run typecheck

# Unit tests
echo "→ Unit tests..."
npm run test:unit

echo "✅ All validations passed!"
```

#### Pre-commit: Python com Ruff

```bash
#!/bin/bash
# .claude/hooks/pre-commit/python-validate.sh

set -e

echo "🐍 Running Python validations..."

# Ruff linting
echo "→ Ruff lint..."
ruff check .

# Ruff formatting
echo "→ Ruff format..."
ruff format --check .

# Type checking
echo "→ MyPy..."
mypy src/

# Tests
echo "→ Pytest..."
pytest tests/ -q

echo "✅ Python validations passed!"
```

#### Post-deploy: Health Check

```bash
#!/bin/bash
# .claude/hooks/post-deploy/health-check.sh

set -e

API_URL="${DEPLOY_URL:-https://api.myapp.com}"
MAX_RETRIES=5
RETRY_DELAY=10

echo "🏥 Running health check on $API_URL..."

for i in $(seq 1 $MAX_RETRIES); do
    HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" "$API_URL/health")

    if [ "$HTTP_CODE" = "200" ]; then
        echo "✅ Health check passed! (HTTP $HTTP_CODE)"
        exit 0
    fi

    echo "⏳ Attempt $i/$MAX_RETRIES failed (HTTP $HTTP_CODE). Retrying in ${RETRY_DELAY}s..."
    sleep $RETRY_DELAY
done

echo "❌ Health check failed after $MAX_RETRIES attempts"
exit 1
```

#### Post-deploy: Notificação Slack

```bash
#!/bin/bash
# .claude/hooks/post-deploy/notify-slack.sh

SLACK_WEBHOOK="${SLACK_WEBHOOK_URL}"
DEPLOY_ENV="${DEPLOY_ENV:-production}"
VERSION="${VERSION:-unknown}"
DEPLOYER="${DEPLOYER:-CI/CD}"

curl -X POST "$SLACK_WEBHOOK" \
  -H 'Content-Type: application/json' \
  -d "{
    \"blocks\": [
      {
        \"type\": \"section\",
        \"text\": {
          \"type\": \"mrkdwn\",
          \"text\": \"🚀 *Deploy Completed*\n• Environment: \`$DEPLOY_ENV\`\n• Version: \`$VERSION\`\n• Deployed by: $DEPLOYER\"
        }
      }
    ]
  }"

echo "📨 Slack notification sent!"
```

### Best Practices para Hooks

1. **Sempre use `set -e`** - Falha rápida em caso de erro
2. **Mantenha hooks rápidos** - Pre-commit < 30s idealmente
3. **Use cache** - Evite trabalho redundante
4. **Forneça feedback claro** - Emojis e mensagens informativas
5. **Seja idempotente** - Múltiplas execuções = mesmo resultado
6. **Documente dependências** - O que precisa estar instalado

---

## 19. Workflow Profissional Completo

Este workflow representa um ciclo completo de desenvolvimento de software com IA, desde a concepção até o deploy.

```
┌─────────────────────────────────────────────────────────────┐
│ FASE 1: DESCOBERTA                                          │
│ - Definir problema/oportunidade                             │
│ - Coletar requisitos iniciais                               │
│ - Identificar stakeholders                                  │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ FASE 2: PRD (Product Requirements Document)                 │
│ - Visão do produto                                          │
│ - User stories                                              │
│ - Critérios de aceite                                       │
│ - Métricas de sucesso                                       │
│ Plugins: Notion MCP, Linear MCP                             │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ FASE 3: ADR (Architecture Decision Records)                 │
│ - Contexto e problema                                       │
│ - Opções consideradas                                       │
│ - Decisão e justificativa                                   │
│ - Consequências                                             │
│ Plugins: Context7, Mermaid MCP                              │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ FASE 4: ESPECIFICAÇÃO TÉCNICA                               │
│ - Arquitetura do sistema                                    │
│ - APIs e contratos                                          │
│ - Modelo de dados                                           │
│ - Diagramas (C4, sequência, etc)                            │
│ Plugins: Mermaid MCP, Context7, Figma MCP                   │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ FASE 5: PLANEJAMENTO DE TAREFAS                             │
│ - Quebra em features                                        │
│ - Quebra em tarefas                                         │
│ - Estimativas e dependências                                │
│ - Atribuição a agentes                                      │
│ Plugins: Linear MCP, Jira MCP, GitHub MCP                   │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ FASE 6: DESENVOLVIMENTO (Paralelo)                          │
│ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐             │
│ │ Agente Dev  │ │ Agente Dev  │ │ Agente Test │             │
│ │ Feature A   │ │ Feature B   │ │ Testes      │             │
│ └─────────────┘ └─────────────┘ └─────────────┘             │
│ Plugins: GitHub MCP, ESLint MCP, Playwright MCP             │
│ Hooks: pre-commit (lint, format, test)                      │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ FASE 7: CODE REVIEW                                         │
│ - Review automático por agente                              │
│ - Checklist de qualidade                                    │
│ - Feedback estruturado                                      │
│ Skill: /code-review                                         │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ FASE 8: VALIDAÇÃO E TESTES                                  │
│ - Testes unitários                                          │
│ - Testes de integração                                      │
│ - Testes E2E                                                │
│ - Testes de performance                                     │
│ Plugins: Playwright MCP, Jest/Vitest                        │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ FASE 9: DEPLOY                                              │
│ - Build e validação                                         │
│ - Deploy staging                                            │
│ - Smoke tests                                               │
│ - Deploy produção                                           │
│ Plugins: Firebase MCP, AWS MCP                              │
│ Hooks: pre-deploy, post-deploy                              │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ FASE 10: DOCUMENTAÇÃO E RETROSPECTIVA                       │
│ - Atualizar CLAUDE.md                                       │
│ - Documentar decisões                                       │
│ - Lições aprendidas                                         │
│ - Métricas e KPIs                                           │
└─────────────────────────────────────────────────────────────┘
```

### Detalhamento das Fases

#### Fase 1: Descoberta

Objetivo: Entender profundamente o problema antes de qualquer código.

**Entradas:**
- Feedback de usuários
- Métricas de negócio
- Análise de competidores

**Saídas:**
- Problem statement claro
- Lista de stakeholders
- Escopo inicial definido

#### Fase 2: PRD

Template básico de PRD:

```markdown
# PRD: [Nome da Feature]

## Visão Geral
[Descrição em 2-3 parágrafos]

## Problema
[Qual problema estamos resolvendo?]

## User Stories

### US-001: [Título]
**Como** [tipo de usuário]
**Quero** [ação]
**Para que** [benefício]

**Critérios de Aceite:**
- [ ] CA-001: [Critério]
- [ ] CA-002: [Critério]

## Métricas de Sucesso
- [ ] Métrica 1: [Definição e meta]
- [ ] Métrica 2: [Definição e meta]

## Fora de Escopo
- Item 1
- Item 2
```

#### Fase 3: ADR

Template de ADR:

```markdown
# ADR-001: [Título da Decisão]

## Status
[Proposta | Aceita | Deprecada | Substituída]

## Contexto
[Qual é o problema ou situação?]

## Decisão
[O que foi decidido?]

## Opções Consideradas

### Opção 1: [Nome]
- ✅ Vantagem 1
- ✅ Vantagem 2
- ❌ Desvantagem 1

### Opção 2: [Nome]
- ✅ Vantagem 1
- ❌ Desvantagem 1
- ❌ Desvantagem 2

## Consequências
- Positivas: [Lista]
- Negativas: [Lista]
- Riscos: [Lista]
```

#### Fase 6: Desenvolvimento Paralelo

Configuração de agentes para desenvolvimento paralelo:

```yaml
# .claude/agents/dev-team.yaml
team:
  orchestrator:
    model: "claude-sonnet"
    role: "coordinator"

  agents:
    - name: "feature-a-dev"
      model: "claude-sonnet"
      focus: "backend API endpoints"
      branch: "feature/api-endpoints"

    - name: "feature-b-dev"
      model: "claude-sonnet"
      focus: "frontend components"
      branch: "feature/ui-components"

    - name: "test-writer"
      model: "claude-haiku"
      focus: "test coverage"
      branch: "feature/tests"

workflow:
  parallel:
    - feature-a-dev
    - feature-b-dev
    - test-writer
  then:
    - code-review
    - merge
```

---

## 20. Configuração Ideal do Projeto

### Estrutura de Diretórios Recomendada

```
projeto/
├── CLAUDE.md                    # Documentação principal para IA
├── README.md                    # Documentação para humanos
├── .claude/
│   ├── settings.json            # Configurações do Claude Code
│   ├── commands.yaml            # Comandos customizados
│   ├── keybindings.json         # Atalhos de teclado
│   ├── hooks/
│   │   ├── pre-commit/
│   │   │   ├── lint.sh
│   │   │   ├── format.sh
│   │   │   └── test-unit.sh
│   │   ├── pre-push/
│   │   │   └── test-full.sh
│   │   └── post-deploy/
│   │       ├── health-check.sh
│   │       └── notify.sh
│   ├── skills/
│   │   ├── project-conventions/
│   │   │   └── SKILL.md
│   │   └── custom-commands/
│   │       └── SKILL.md
│   ├── mcp/
│   │   └── servers.json
│   └── agents/
│       ├── orchestrator.yaml
│       └── specialists.yaml
├── docs/
│   ├── prd/                     # Product Requirements
│   │   └── feature-x.md
│   ├── adr/                     # Architecture Decisions
│   │   ├── 001-database.md
│   │   └── 002-auth.md
│   ├── specs/                   # Technical Specifications
│   │   └── api-spec.md
│   └── architecture/            # Diagrams and Architecture
│       ├── c4-context.md
│       └── sequence-diagrams.md
├── src/                         # Source code
├── tests/                       # Test files
├── scripts/                     # Utility scripts
└── .github/
    └── workflows/               # CI/CD pipelines
```

### CLAUDE.md Completo

```markdown
# Projeto: [Nome do Projeto]

## Visão Geral
[Descrição concisa do projeto em 2-3 linhas]

## Quick Start
\`\`\`bash
# Instalar dependências
npm install

# Rodar ambiente de desenvolvimento
npm run dev

# Rodar testes
npm run test
\`\`\`

## Stack Tecnológica
- **Runtime**: Node.js 20 LTS
- **Framework**: Express.js 4.x
- **Database**: PostgreSQL 15 + Prisma ORM
- **Cache**: Redis 7
- **Frontend**: React 18 + TypeScript 5
- **Testes**: Jest + Playwright

## Arquitetura

### Estrutura de Pastas
\`\`\`
src/
├── api/           # Controllers e rotas
├── services/      # Lógica de negócio
├── repositories/  # Acesso a dados
├── models/        # Tipos e interfaces
├── middlewares/   # Middlewares Express
├── utils/         # Utilitários
└── config/        # Configurações
\`\`\`

### Padrões
- Repository Pattern para acesso a dados
- Service Layer para lógica de negócio
- DTOs para transferência de dados
- Error handling centralizado

## Convenções de Código

### Nomenclatura
- Arquivos: kebab-case (`user-service.ts`)
- Classes: PascalCase (`UserService`)
- Funções/variáveis: camelCase (`getUserById`)
- Constantes: SCREAMING_SNAKE_CASE (`MAX_RETRIES`)

### Git
- Branch: `feature/`, `fix/`, `hotfix/`, `refactor/`
- Commits: Conventional Commits em português
- PRs: Sempre com descrição e checklist

### Testes
- Unitários: `*.spec.ts` no mesmo diretório
- Integração: `tests/integration/`
- E2E: `tests/e2e/`
- Coverage mínimo: 80%

## Comandos Disponíveis

| Comando | Descrição |
|---------|-----------|
| `npm run dev` | Desenvolvimento com hot-reload |
| `npm run build` | Build de produção |
| `npm run test` | Todos os testes |
| `npm run test:unit` | Apenas unitários |
| `npm run test:e2e` | Apenas E2E |
| `npm run lint` | Verificar linting |
| `npm run lint:fix` | Corrigir linting |
| `npm run db:migrate` | Rodar migrations |
| `npm run db:seed` | Popular banco |

## Variáveis de Ambiente
\`\`\`env
DATABASE_URL=postgresql://...
REDIS_URL=redis://...
JWT_SECRET=...
API_PORT=3000
\`\`\`

## Links Úteis
- PRD: `docs/prd/`
- ADRs: `docs/adr/`
- API Docs: http://localhost:3000/docs
- Storybook: http://localhost:6006

## Contatos
- Tech Lead: nome@email.com
- Product Owner: nome@email.com
```

### settings.json Completo

```json
{
  "model": "claude-sonnet-4-20250514",
  "fallbackModel": "claude-haiku-3-5-20241022",
  "maxTokens": 8192,
  "temperature": 0.7,

  "permissions": {
    "allowedTools": [
      "Read", "Write", "Edit",
      "Bash", "Glob", "Grep",
      "WebFetch", "WebSearch"
    ],
    "allowedCommands": [
      "npm", "npx", "node",
      "git", "gh",
      "docker", "docker-compose",
      "psql", "redis-cli"
    ],
    "deniedPaths": [
      ".env",
      ".env.*",
      "**/secrets/**",
      "**/credentials/**"
    ]
  },

  "hooks": {
    "preCommit": ".claude/hooks/pre-commit/",
    "prePush": ".claude/hooks/pre-push/",
    "postDeploy": ".claude/hooks/post-deploy/"
  },

  "mcp": {
    "configPath": ".claude/mcp/servers.json"
  },

  "agents": {
    "orchestratorConfig": ".claude/agents/orchestrator.yaml"
  },

  "context": {
    "includeGitStatus": true,
    "includePackageJson": true,
    "maxFileSize": "100KB"
  }
}
```

---

## 21. Marketplaces e Recursos

### Marketplaces de MCPs

| Marketplace | URL | Descrição |
|-------------|-----|-----------|
| **MCP Market** | [mcpmarket.com](https://mcpmarket.com) | Marketplace oficial com curadoria |
| **MCPServers.org** | [mcpservers.org](https://mcpservers.org) | Diretório de servidores MCP |
| **LobeHub MCP** | [lobehub.com/mcp](https://lobehub.com/mcp) | Marketplace visual com filtros |
| **Awesome MCP Servers** | [GitHub](https://github.com/punkpeye/awesome-mcp-servers) | Lista curada no GitHub |
| **Cline's MCP Marketplace** | [GitHub](https://github.com/cline/cline-mcp-marketplace) | MCPs para Cline |

### Recursos de Skills

| Recurso | URL | Descrição |
|---------|-----|-----------|
| **Anthropic Skills** | [GitHub](https://github.com/anthropics/skills) | Skills oficiais da Anthropic |
| **Community Skills** | [GitHub Topics](https://github.com/topics/claude-skills) | Skills da comunidade |
| **Skills Documentation** | [Claude Docs](https://docs.anthropic.com/claude/docs/skills) | Documentação oficial |

### Documentação Oficial

| Recurso | URL | Descrição |
|---------|-----|-----------|
| **Claude Code Docs** | [code.claude.com/docs](https://code.claude.com/docs) | Documentação completa |
| **MCP Protocol Spec** | [modelcontextprotocol.io](https://modelcontextprotocol.io) | Especificação do protocolo |
| **Claude API Docs** | [docs.anthropic.com](https://docs.anthropic.com) | API e SDK |
| **Claude Help Center** | [support.anthropic.com](https://support.anthropic.com) | Suporte e FAQs |

### Comunidades

| Comunidade | Plataforma | Foco |
|------------|------------|------|
| **Anthropic Discord** | Discord | Suporte oficial |
| **Claude Code GitHub** | GitHub Discussions | Issues e discussões |
| **r/ClaudeAI** | Reddit | Comunidade geral |
| **MCP Community** | Discord | Desenvolvedores de MCPs |

### Ferramentas Complementares

| Ferramenta | Descrição | URL |
|------------|-----------|-----|
| **Claude Dev** | Extensão VS Code | VS Code Marketplace |
| **MCP Inspector** | Debug de MCPs | GitHub |
| **Prompt Tester** | Testar prompts | Várias opções |
| **Token Counter** | Contar tokens | tiktoken, etc |

### Templates e Starters

| Template | Stack | URL |
|----------|-------|-----|
| **Claude Code Starter** | Node.js | GitHub |
| **MCP Server Template** | TypeScript | GitHub |
| **Skills Template** | Markdown | Anthropic |
| **Full Project Template** | Multi-stack | Comunidade |

---

## 22. Fluxos de Trabalho Agênticos e Loops

Este capítulo aborda os padrões fundamentais para construir agentes de IA que operam em loops contínuos, tomando decisões e executando ações de forma autônoma.

### O Que São Loops Agênticos?

Loops agênticos são o mecanismo central que permite aos agentes de IA trabalhar de forma autônoma. Eles seguem um ciclo contínuo de percepção, raciocínio, ação e observação.

```mermaid
flowchart LR
    subgraph "LOOP AGÊNTICO"
        P[PERCEBER<br>Entrada] --> R[RACIOCINAR<br>Pensar]
        R --> A[AGIR<br>Saída]
        A --> O[OBSERVAR<br>Feedback]
        O --> P
    end

    style P fill:#e3f2fd
    style R fill:#fff3e0
    style A fill:#e8f5e9
    style O fill:#fce4ec
```

> O loop continua até: objetivo alcançado OU máximo de iterações

### Padrões de Fluxos de Trabalho Agênticos

#### Padrão 1: Loop ReAct

O loop ReAct (Raciocinar + Agir) combina pensamento, tomada de decisão e execução com feedback contínuo.

**Casos de uso**: Tarefas de busca + raciocínio, agentes que usam ferramentas, resolução interativa de problemas.

#### Padrão 2: Loop Planejar-Executar

Cria um plano inicial, executa os passos sequencialmente e replaneja quando necessário.

**Casos de uso**: Tarefas multi-etapas, planejamento de projetos, workflows complexos.

#### Padrão 3: Loop Auto-Refinamento

Gera uma resposta, critica-a e melhora iterativamente até estar satisfatória.

**Casos de uso**: Geração de conteúdo, code review, outputs críticos em qualidade.

#### Padrão 4: Orquestração Multi-Agente

Coordena múltiplos agentes especializados para trabalhar juntos em tarefas complexas.

```mermaid
flowchart TB
    subgraph Orchestration["ORQUESTRAÇÃO MULTI-AGENTE"]
        O[ORQUESTRADOR<br>Coordenador]
        O --> A1[Agente 1<br>Pesquisa]
        O --> A2[Agente 2<br>Código]
        O --> A3[Agente 3<br>Revisão]
        A1 --> C[COMBINAR<br>RESULTADOS]
        A2 --> C
        A3 --> C
        C --> O
    end

    style O fill:#7e57c2,color:#fff
    style A1 fill:#42a5f5,color:#fff
    style A2 fill:#66bb6a,color:#fff
    style A3 fill:#ffa726,color:#fff
    style C fill:#78909c,color:#fff
```

**Casos de uso**: Grandes codebases, problemas multi-domínio, processamento paralelo.

### Workflow de Desenvolvimento Recomendado

```mermaid
flowchart TB
    subgraph Workflow["WORKFLOW DE DESENVOLVIMENTO COM IA"]
        D[1. DEFINIÇÃO<br>Definir objetivo e critérios de sucesso]
        DC[2. DECOMPOSIÇÃO<br>Quebrar em sub-tarefas]
        PS[3. SELEÇÃO DE PADRÃO]
        IM[4. IMPLEMENTAÇÃO]
        VA[5. VALIDAÇÃO]

        D --> DC --> PS --> IM --> VA
    end

    subgraph Patterns["Opções de Padrão"]
        P1[Simples → ReAct]
        P2[Complexo → Planejar-Executar]
        P3[Qualidade → Auto-Refinamento]
        P4[Multi-domínio → Multi-Agente]
    end

    PS --- Patterns

    style D fill:#e3f2fd
    style DC fill:#e8f5e9
    style PS fill:#fff3e0
    style IM fill:#f3e5f5
    style VA fill:#fce4ec
```

### Tabela de Decisão: Qual Padrão Usar?

| Cenário | Padrão Recomendado | Justificativa |
|---------|-------------------|---------------|
| Busca + Raciocínio | Loop ReAct | Combina uso de ferramentas com raciocínio |
| Tarefas multi-etapas | Planejar-Executar | Abordagem estruturada com replanejamento |
| Geração de conteúdo | Auto-Refinamento | Melhoria iterativa de qualidade |
| Pipeline de dados | Prompt Chaining | Processamento sequencial |
| Múltiplas perspectivas | Multi-Agente | Expertise especializada por agente |
| Decisões complexas | Tree of Thoughts | Explora múltiplos caminhos de solução |

### Dicas Práticas para Loops Agênticos

1. **Sempre defina `max_iterations`** - Evita loops infinitos e custos explosivos
2. **Logging é essencial** - Registre cada iteração para debugging
3. **Critérios de parada claros** - O agente precisa saber quando terminar
4. **Fallbacks** - Tenha um plano B se o loop não convergir
5. **Consciência de custos** - Cada iteração = mais tokens = mais custo

---

## 23. Framework de Desenvolvimento de Features

Este capítulo apresenta um framework sistemático de 5 passos para desenvolvimento de features assistido por IA, garantindo qualidade e consistência no seu processo de desenvolvimento.

### Visão Geral

O Framework de Desenvolvimento de Features fornece uma abordagem estruturada para construir features com assistência de IA. Ele combina múltiplas técnicas de prompt engineering com melhores práticas de desenvolvimento de software.

```mermaid
flowchart TB
    FR[SOLICITAÇÃO DE FEATURE] --> U

    subgraph Framework["FRAMEWORK DE DESENVOLVIMENTO DE FEATURES"]
        U["1. ENTENDIMENTO<br>• O que o usuário quer?<br>• Quais são os requisitos?<br>• Quais são as restrições?"]
        D["2. DECOMPOSIÇÃO<br>• Quebrar em sub-tarefas<br>• Identificar dependências<br>• Priorizar por valor"]
        E["3. EXPLORAÇÃO<br>• Considerar alternativas<br>• Avaliar trade-offs<br>• Documentar decisões"]
        I["4. IMPLEMENTAÇÃO<br>• Construir com contexto<br>• Iterar com refinamento<br>• Validar com testes"]
        R["5. REVISÃO<br>• Code review<br>• Atualizar documentação<br>• Criar ADR se necessário"]

        U --> D --> E --> I --> R
    end

    style FR fill:#ff7043,color:#fff
    style U fill:#42a5f5,color:#fff
    style D fill:#66bb6a,color:#fff
    style E fill:#ffca28,color:#000
    style I fill:#ab47bc,color:#fff
    style R fill:#26a69a,color:#fff
```

### Passo 1: Entendimento

**Objetivo**: Clarificar requisitos antes de qualquer código ser escrito.

Use raciocínio Chain of Thought para entender profundamente:
- O que o usuário realmente quer?
- Quais são os requisitos explícitos e implícitos?
- Quais restrições existem (tempo, recursos, tecnologia)?
- Quais são os critérios de sucesso?

**Abordagem de prompt**:
```
Antes de implementar esta feature, deixe-me pensar nos requisitos passo a passo:
1. Qual é a funcionalidade central sendo solicitada?
2. Quais são os casos extremos?
3. Quais são os critérios de aceitação?
```

### Passo 2: Decomposição

**Objetivo**: Quebrar a feature em sub-tarefas gerenciáveis.

Aplique decomposição Least-to-Most:
- Quebre features grandes em tarefas menores
- Identifique dependências entre tarefas
- Priorize por valor de negócio e dependências técnicas
- Crie uma ordem de execução clara

**Exemplo de decomposição**:
```
Feature: Autenticação de Usuário
├── Sub-tarefa 1: Criar modelo de usuário e schema do banco
├── Sub-tarefa 2: Implementar endpoint de registro
├── Sub-tarefa 3: Implementar endpoint de login
├── Sub-tarefa 4: Adicionar geração de token JWT
├── Sub-tarefa 5: Criar middleware de autenticação
└── Sub-tarefa 6: Escrever testes para todos os endpoints
```

### Passo 3: Exploração

**Objetivo**: Considerar alternativas e avaliar trade-offs.

Use abordagem Tree of Thoughts:
- Gere múltiplas abordagens de solução
- Avalie prós e contras de cada uma
- Considere escalabilidade, manutenibilidade, performance
- Documente decisões em ADRs quando significativas

**Framework de decisão**:
| Opção | Prós | Contras | Recomendação |
|-------|------|---------|--------------|
| Opção A | Rápida, simples | Menos escalável | Boa para MVP |
| Opção B | Escalável, robusta | Mais complexa | Boa para produção |
| Opção C | Mais flexível | Maior complexidade | Exagero para necessidades atuais |

### Passo 4: Implementação

**Objetivo**: Construir a feature com assistência de IA.

Melhores práticas:
- Forneça contexto rico (CLAUDE.md, arquivos relevantes)
- Use refinamento iterativo (padrão Auto-Refinamento)
- Valide com testes enquanto constrói
- Mantenha commits atômicos e bem documentados

**Ciclo de implementação**:

```mermaid
flowchart LR
    G[Gerar<br>Código] --> R[Revisar<br>Output] --> RF[Refinar<br>Se Necessário]
    RF --> G

    style G fill:#66bb6a,color:#fff
    style R fill:#42a5f5,color:#fff
    style RF fill:#ffca28,color:#000
```

### Passo 5: Revisão

**Objetivo**: Garantir qualidade e documentação.

Checklist de revisão:
- [ ] Código segue convenções do projeto
- [ ] Testes passam e cobertura é adequada
- [ ] Documentação está atualizada
- [ ] Nenhuma vulnerabilidade de segurança introduzida
- [ ] Performance é aceitável
- [ ] ADR criado para decisões significativas

### Tabela de Decisão: Seleção de Padrão por Cenário

| Cenário de Desenvolvimento | Padrão Principal | Técnicas de Suporte |
|---------------------------|------------------|---------------------|
| Nova feature do zero | Planejar-Executar | Chain of Thought, Decomposição |
| Correção de bug | ReAct | Auto-Refinamento |
| Refatoração | Auto-Refinamento | Tree of Thoughts |
| Otimização de performance | Tree of Thoughts | Auto-Refinamento |
| Integração de API | Planejar-Executar | Prompt Chaining |
| Componente de UI | Auto-Refinamento | Multi-Agente (se complexo) |
| Decisão de arquitetura | Tree of Thoughts | Chain of Thought |
| Code review | Auto-Refinamento | Chain of Thought |

### Aplicação Prática

**Cenário**: Construindo uma feature de rate limiter

1. **Entendimento**: "Preciso de um rate limiter para a API que limite requisições por usuário a 100/minuto"

2. **Decomposição**:
   - Projetar algoritmo de rate limiting (token bucket vs sliding window)
   - Criar middleware
   - Adicionar armazenamento Redis para tracking distribuído
   - Implementar bypass para usuários admin
   - Adicionar monitoramento/métricas
   - Escrever testes

3. **Exploração**: Comparar algoritmos token bucket vs sliding window, documentar escolha em ADR

4. **Implementação**: Construir incrementalmente com testes, usando auto-refinamento para qualidade de código

5. **Revisão**: Code review, atualizar docs da API, verificar performance sob carga

---

## 24. Glossário

| Termo | Definição |
|-------|-----------|
| **LLM** | Large Language Model - Modelo de linguagem de grande escala |
| **Token** | Unidade de processamento do LLM (aprox. 4 caracteres) |
| **Prompt** | Instrução/texto enviado ao LLM |
| **Context Window** | Janela de contexto - limite de tokens que o modelo pode processar |
| **RAG** | Retrieval Augmented Generation - Busca + Geração |
| **Embedding** | Representação vetorial de texto |
| **Vector Database** | Banco de dados otimizado para busca vetorial |
| **MCP** | Model Context Protocol - Protocolo de contexto de modelo |
| **Agent** | Sistema autônomo com LLM como core de decisão |
| **Multi-Agent** | Sistema com múltiplos agentes colaborando |
| **Orchestrator** | Agente que coordena outros agentes |
| **Skill** | Capacidade/conhecimento fornecido on demand para a IA |
| **Hook** | Ação executada antes/depois de eventos |
| **VibeCoding** | Desenvolvimento sem planejamento, baseado em intuição |
| **Chain of Thought** | Técnica de prompt que solicita raciocínio passo a passo |
| **ReAct** | Reason + Act - Padrão de raciocínio e ação |
| **Guardrails** | Proteções/limites para comportamento da IA |
| **Prompt Injection** | Ataque que manipula o comportamento da IA via prompt |
| **Evaluation** | Processo de medir qualidade de prompts/respostas |
| **Trade-off** | Compromisso entre diferentes aspectos (custo x qualidade) |
| **Sub-agente** | Agente especializado que executa subtarefas delegadas pelo orquestrador |
| **CLAUDE.md** | Arquivo de configuração principal que fornece contexto do projeto para a IA |
| **Frontmatter** | Metadados YAML no início de arquivos Markdown |
| **CI/CD** | Continuous Integration/Continuous Deployment - Integração e Deploy contínuos |
| **PRD** | Product Requirements Document - Documento de requisitos do produto |
| **ADR** | Architecture Decision Record - Registro de decisão arquitetural |
| **E2E** | End-to-End - Testes de ponta a ponta |
| **Headless** | Execução sem interface gráfica |
| **Loop Agêntico** | Ciclo contínuo de perceber-raciocinar-agir-observar para agentes autônomos |
| **Auto-Refinamento** | Padrão onde a IA critica e melhora seu próprio output iterativamente |
| **Planejar-Executar** | Padrão onde a IA cria um plano primeiro, depois executa os passos |

---

## 25. Fontes Consultadas

### Documentação Oficial

| Fonte | URL | Descrição |
|-------|-----|-----------|
| **Claude Code Skills Docs** | [code.claude.com/docs/en/skills](https://code.claude.com/docs/en/skills) | Documentação oficial de Skills |
| **Claude Help Center - Skills** | [support.claude.com](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills) | Tutorial de criação de Skills |
| **MCP Protocol Spec** | [modelcontextprotocol.io](https://modelcontextprotocol.io) | Especificação oficial do MCP |
| **Anthropic MCP Partners** | [anthropic.com/partners/mcp](https://www.anthropic.com/partners/mcp) | Parceiros oficiais do MCP |

### MCPs e Plugins

| Fonte | URL | Descrição |
|-------|-----|-----------|
| **MCP Market** | [mcpmarket.com](https://mcpmarket.com/) | Marketplace de MCPs |
| **Awesome MCP Servers** | [GitHub](https://github.com/punkpeye/awesome-mcp-servers) | Lista curada de servidores MCP |
| **GitHub MCP Server** | [GitHub](https://github.com/github/github-mcp-server) | MCP oficial do GitHub |
| **ESLint MCP** | [eslint.org/docs/latest/use/mcp](https://eslint.org/docs/latest/use/mcp) | Documentação do ESLint MCP |
| **Linear MCP** | [linear.app/docs/mcp](https://linear.app/docs/mcp) | Documentação do Linear MCP |
| **Atlassian MCP** | [atlassian.com/blog](https://www.atlassian.com/blog/announcements/remote-mcp-server) | Anúncio do MCP da Atlassian |

### Recursos da Comunidade

| Fonte | URL | Descrição |
|-------|-----|-----------|
| **Anthropic Skills Repository** | [GitHub](https://github.com/anthropics/skills) | Skills oficiais da Anthropic |
| **12 Factor Agents** | [GitHub](https://github.com/humanlayer/12-factor-agents) | Padrões para construção de agentes |
| **MCPServers.org** | [mcpservers.org](https://mcpservers.org) | Diretório de servidores MCP |
| **LobeHub MCP** | [lobehub.com](https://lobehub.com) | Marketplace visual de MCPs |

### Frameworks e Ferramentas

| Fonte | URL | Descrição |
|-------|-----|-----------|
| **LangChain** | [langchain.com](https://langchain.com) | Framework para aplicações LLM |
| **LangGraph** | [langchain-ai.github.io/langgraph](https://langchain-ai.github.io/langgraph/) | Framework para agentes |
| **Playwright** | [playwright.dev](https://playwright.dev) | Automação de browser |
| **Pinecone** | [pinecone.io](https://pinecone.io) | Vector database |

```mermaid
graph LR
    subgraph "Fontes Primárias"
        A[Anthropic Docs]
        B[MCP Spec]
        C[GitHub Repos]
    end

    subgraph "Fontes Secundárias"
        D[Marketplaces]
        E[Comunidade]
        F[Blogs Oficiais]
    end

    subgraph "Este Guia"
        G[AI for Developers Guide]
    end

    A --> G
    B --> G
    C --> G
    D --> G
    E --> G
    F --> G
```

---

## Referências e Recursos

### Ferramentas Mencionadas
- [Cursor](https://cursor.sh)
- [Claude Code](https://docs.anthropic.com/claude/docs/claude-code)
- [GitHub Copilot](https://github.com/features/copilot)
- [LangChain](https://langchain.com)
- [LangGraph](https://langchain-ai.github.io/langgraph/)
- [LangSmith](https://langsmith.langchain.com)
- [Pinecone](https://pinecone.io)

### Padrões e Documentações
- [12 Factor App](https://12factor.net)
- [12 Factor Agents](https://github.com/humanlayer/12-factor-agents)
- [MCP Protocol](https://modelcontextprotocol.io)

---

> **Nota**: Este documento foi estruturado para servir como guia de referência e estudo sobre IA para desenvolvedores.

*Última atualização: Fevereiro 2026*
