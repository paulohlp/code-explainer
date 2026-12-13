# Code Explainer (Agent Skill — v2.0.0)

> Skill didática para agentes de IA (Antigravity, Claude Code, Cursor, Codex, etc.) que explica o propósito real, a arquitetura, a estrutura de pastas e os fluxos de qualquer projeto de software em uma **página HTML autocontida**, pensada para quem está aprendendo.

![Preview real da página HTML gerada pelo Code Explainer v2.0.0](./example-preview.png)

## O que esta skill gera

Ao pedir para o agente explicar qualquer repositório ou pasta de código, a skill lê o `README`, manifestos e arquivos reais do projeto (zero chute), preenche o template base autocontido (`assets/template.html`), executa um **fact-check automático** de todos os `arquivo:linhas` e da integridade do SVG, e gera um único arquivo `.html` **100% offline / sem CDNs externas**:

0. **Visão geral ("O que é este projeto e para que serve") + Navegação lateral fixa (TOC):**
   - Explica de forma concreta qual problema o software resolve, como o usuário interage com ele no dia a dia e quais são seus principais recursos reais — antes de mergulhar em pastas ou código.
   - Índice lateral fixo com *scroll-spy* (que vira barra horizontal compacta em telas menores) para pular direto entre *Visão Geral*, *Pastas*, *Diagrama*, *Fluxo no Código*, *Glossário*, *Raio-X* e *Outros Fluxos*.
1. **Explicação didática ("Como a casa é dividida"):**
   - Analogia do mundo real adaptada ao projeto (ex.: smartphone + apps, restaurante + cozinha).
   - Cards coloridos para cada pasta/camada explicando *o que mora ali*, *por que existe* e *o que é manual vs. gerado automaticamente* (`.venv`, `node_modules`, `tests/`, etc.).
2. **Diagrama visual SVG interativo:**
   - Mapa limpo das camadas e setas indicando a direção real das dependências e a regra arquitetural do projeto.
   - **Rastreamento interativo:** passar o mouse ou clicar em uma camada do SVG — ou clicar em qualquer passo do fluxo — destaca visualmente aquele caminho/setas e esmaece o resto (`Esc` limpa o destaque).
   - **Zoom, pan e tela cheia + Tema Claro/Escuro:** controles `− / 100% / + / Expandir` no diagrama (com suporte a arrastar e `Ctrl + scroll`), botão de alternar tema escuro/claro salvo no navegador e modo claro automático ao imprimir/salvar PDF.
3. **Fluxo principal aberto no código real (com fact-check):**
   - Passo a passo sequencial de ponta a ponta com `arquivo:linhas` reais validados automaticamente contra o repositório e trechos enxutos comentados de forma didática.
4. **Glossário didático + tooltips:**
   - Bloco pesquisável traduzindo termos técnicos reais do projeto (`callback`, `adapter`, `lease`, `.venv`, etc.) + tooltips interativos nos termos sublinhados ao longo do texto.
5. **Dois modos de profundidade:**
   - **Modo Didático (padrão):** clareza e analogias para quem está aprendendo.
   - **Modo Crítica / Raio-X (opcional):** aponta acoplamentos, riscos arquiteturais e melhorias concretas com `arquivo:linhas` reais quando o usuário pede *"modo crítica"* ou *"raio-x"*.
6. **Convite para explorar outros fluxos:**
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
- *"Explique este projeto em modo crítica / raio-x"*
- *"Agora abra o fluxo de autenticação da mesma forma"*

## Compatibilidade Multiplataforma (Abrir HTML no Navegador)

A skill orienta o agente a abrir o HTML gerado de forma segura conforme o sistema operacional:

- **Linux:** `setsid -f chromium <caminho_do_html> >/dev/null 2>&1` (ou `setsid -f xdg-open <caminho_do_html> >/dev/null 2>&1`)
- **macOS:** `open "<caminho_do_html>"`
- **Windows (PowerShell):** `Start-Process "<caminho_do_html>"`

## Estrutura do Repositório

```text
code-explainer/
├── SKILL.md               # Instruções, modos de profundidade, multiplataforma e fact-check (v2.0.0)
├── README.md              # Documentação e guia de instalação
├── assets/
│   └── template.html      # Esqueleto HTML/CSS/JS autocontido (TOC, visão geral, SVG interativo, zoom, tema, glossário/tooltips e Raio-X)
└── example-preview.png    # Preview real da página HTML gerada pela v2.0.0
```

## Licença

MIT
