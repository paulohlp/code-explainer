# Code Explainer (Agent Skill)

> Skill didática para agentes de IA (Antigravity, Claude Code, Cursor, Codex, etc.) que explica a arquitetura, a estrutura de pastas e os fluxos reais de qualquer projeto de software em uma **página HTML autocontida**, pensada para quem está aprendendo.

![Exemplo ilustrativo de página HTML gerada pelo Code Explainer](./example-preview.png)

## O que esta skill gera

Ao pedir para o agente explicar qualquer repositório ou pasta de código, a skill lê o `README`, manifestos e arquivos reais do projeto (zero chute), preenche o template base autocontido (`assets/template.html`), executa um **fact-check automático** de todos os `arquivo:linhas` citados e gera um único arquivo `.html` **100% offline / sem CDNs externas**, contendo uma abertura clara de propósito + 4 seções fixas:

0. **Visão geral ("O que é este projeto e para que serve") + Navegação lateral fixa (TOC):**
   - Explica de forma concreta qual problema o software resolve, como o usuário interage com ele no dia a dia e quais são seus principais recursos reais — antes de mergulhar em pastas ou código.
   - Índice lateral fixo com *scroll-spy* (que vira barra horizontal compacta em telas menores) para pular direto entre *Visão Geral*, *Pastas*, *Diagrama*, *Fluxo no Código* e *Outros Fluxos*.

1. **Explicação didática ("Como a casa é dividida"):**
   - Analogia do mundo real adaptada ao projeto (ex.: smartphone + apps, restaurante + cozinha).
   - Cards coloridos para cada pasta/camada explicando *o que mora ali*, *por que existe* e *o que é manual vs. gerado automaticamente* (`.venv`, `node_modules`, `tests/`, etc.).
2. **Diagrama visual SVG interativo:**
   - Mapa limpo das camadas e setas indicando a direção real das dependências e a regra arquitetural do projeto.
   - **Rastreamento interativo:** passar o mouse ou clicar em uma camada do SVG — ou clicar em qualquer passo do fluxo — destaca visualmente aquele caminho/setas e esmaece o resto (`Esc` limpa o destaque).
   - **Zoom, pan e tela cheia + Tema Claro/Escuro:** controles `− / 100% / + / Expandir` no diagrama (com suporte a arrastar e `Ctrl + scroll`), botão de alternar tema escuro/claro salvo no navegador e modo claro automático ao imprimir/salvar PDF.
3. **Fluxo principal aberto no código real (com fact-check):**
   - Passo a passo sequencial de ponta a ponta com `arquivo:linhas` reais validados automaticamente contra o repositório e trechos enxutos comentados de forma didática.
4. **Convite para explorar outros fluxos:**
   - Lista de 3 a 5 fluxos secundários reais do projeto — basta pedir para abrir qualquer um deles e a skill gera um novo HTML focado naquele fluxo.

## Instalação

Esta skill segue a especificação aberta **Agent Skills (`SKILL.md` com frontmatter YAML)** e funciona em diferentes agentes:

### Google Antigravity / Gemini CLI
```bash
git clone https://github.com/paulohlp/code-explainer.git ~/.gemini/config/skills/code-explainer
```

### Claude Code / Cursor / Codex (por projeto ou global)
```bash
# Global (Claude Code)
git clone https://github.com/paulohlp/code-explainer.git ~/.claude/skills/code-explainer

# Ou dentro de um projeto específico
git clone https://github.com/paulohlp/code-explainer.git .claude/skills/code-explainer
```

## Como usar

Depois de instalada, basta pedir ao agente no chat:

- *"Explique a arquitetura e as pastas deste projeto usando a skill code-explainer"*
- *"Me explica como este código funciona passo a passo"*
- *"Agora abra o fluxo de autenticação da mesma forma"*

## Estrutura do Repositório

```text
code-explainer/
├── SKILL.md               # Instruções, procedimento e etapa de fact-check (v1.6.0)
├── README.md              # Documentação e guia de instalação
├── assets/
│   └── template.html      # Esqueleto HTML/CSS/JS autocontido (TOC fixo, visão geral, SVG interativo, zoom e tema)
└── example-preview.png    # Mock visual da página HTML gerada
```

## Licença

MIT
