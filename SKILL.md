---
name: code-explainer-paulo
description: Explica a arquitetura, estrutura de pastas e fluxos reais de qualquer projeto de software de forma didática para quem está aprendendo, gerando uma página HTML autocontida com explicação em texto (com analogia do mundo real), diagrama visual SVG das pastas/ligações, passo a passo do fluxo principal no código real (com arquivos e linhas) e convite para explorar outros fluxos do sistema, abrindo automaticamente no Chromium.
version: "1.0.0"
created_at: "2026-12-13"
---

# Code Explainer Paulo

Skill didática para explicar qualquer projeto ou base de código de forma visual, acessível para quem está aprendendo e 100% fundamentada no código real.

## Quando usar

Ative esta skill sempre que o usuário pedir para:
- Entender a arquitetura, estrutura de pastas ou organização de um projeto ("explique esse código", "me explica as pastas", "como esse projeto funciona", "use code-explainer-paulo").
- Visualizar um diagrama das camadas/pastas e acompanhar um fluxo real passo a passo no código.
- Explorar um fluxo secundário específico de um projeto já explicado anteriormente.

## Regras de Ouro

1. **Zero chute — leia o código real primeiro:** antes de escrever qualquer explicação ou diagrama, inspecione a árvore real de diretórios, o ponto de entrada (`main`/`app`/`index`) e as linhas exatas dos arquivos envolvidos no fluxo principal.
2. **Linguagem didática e sem jargão solto:** escreva em **português claro**, como para alguém que está aprendendo programação/arquitetura. Sempre que usar um termo técnico (ex.: *callback*, *snapshot*, *adapter*, *event loop*, `.venv`), traduza imediatamente com uma frase simples ou analogia.
3. **Tudo dentro do HTML:** o texto didático completo (analogia do mundo real, o que cada pasta faz, por que existe, como as pastas são criadas e qual a regra das ligações) **DEVE estar dentro do próprio HTML gerado**, junto com o diagrama SVG e o passo a passo no código — nunca deixe a explicação só no chat.
4. **Sempre abra no Chromium corretamente:** use obrigatoriamente:
   ```bash
   setsid -f chromium <caminho_absoluto_do_html> >/dev/null 2>&1
   ```
   Nunca use `xdg-open ... &`.
5. **Sempre indique outros fluxos:** ao concluir, mostre (tanto no rodapé do HTML quanto na resposta do chat) outros **3 a 5 fluxos reais** que existem naquele projeto e pergunte se o usuário quer abrir algum deles da mesma forma.

## Procedimento Passo a Passo

### Passo 1 — Inspecionar o projeto real
1. Liste a árvore de pastas do projeto (ignorando `.git`, `node_modules`, `.venv`, `__pycache__`, `dist`, `build`).
2. Identifique:
   - O **ponto de entrada** (onde o app liga e conecta as peças).
   - As **pastas/camadas principais** e a direção real das importações/dependências.
   - As **pastas auxiliares/automáticas** (ex.: `tests/`, `docs/`, `.venv/`, `node_modules/`, caches).
   - O **fluxo principal** (a jornada mais representativa do sistema, de ponta a ponta — ex.: "usuário aperta botão físico → ação executa → tela atualiza", ou "requisição HTTP chega → valida → salva no banco → responde").
   - **3 a 5 fluxos secundários reais** que o usuário pode querer explorar depois (ex.: salvar configuração, autenticação, tratamento de erro/reconexão, tarefas em segundo plano, integrações externas).
3. Leia os trechos exatos do código (anotando `arquivo:linha_inicial-linha_final`) para cada passo do fluxo escolhido.

### Passo 2 — Gerar a página HTML autocontida
Salve o HTML em `<artifactDir>/code_explainer_<nome_do_projeto>.html` (ou, se não houver diretório de artefatos, em `/tmp/code_explainer_<nome_do_projeto>.html`).

O HTML **deve ser autocontido** (CSS inline, SVG inline, zero CDN externa, tema escuro confortável `#0b1120` / `#111827` / `#0f172a` com cores distintas por camada) e conter **obrigatoriamente estas 4 seções nesta ordem**:

1. **Seção 1 — Como a casa é dividida (Explicação Didática):**
   - **Analogia do mundo real** que encaixe perfeitamente no projeto (ex.: smartphone + apps, restaurante + cozinha, empresa + setores).
   - **Card para cada pasta principal** explicando:
     - O que mora ali;
     - **Por que** fica separado;
     - O papel do ponto de entrada ("Botão de Ligar").
   - **Como essas pastas são criadas:** deixar explícito o que foi organizado manualmente pelos desenvolvedores vs. o que é gerado automaticamente por ferramentas (`.venv`, `node_modules`, caches, `tests/`).

2. **Seção 2 — Diagrama Visual (SVG inline):**
   - Caixas coloridas representando o ponto de entrada, as pastas/camadas e o núcleo/base.
   - Setas com marcadores indicando a **direção real das dependências** (quem chama/conhece quem).
   - Um banner de destaque explicando a **regra de ouro das ligações** daquele projeto e por que ela facilita manutenção e testes.

3. **Seção 3 — Fluxo Principal Aberto Passo a Passo no Código Real:**
   - Título concreto descrevendo a ação do usuário (ex.: *"O que acontece quando você aperta a Tecla 1 (Pomodoro)?"*).
   - De **4 a 6 passos sequenciais** ligados por setas (`▼`), cada um com:
     - Borda colorida correspondente à pasta/camada onde o código roda;
     - Título curto em linguagem simples;
     - Badge monospace com **`caminho/do/arquivo.ext:linhas`**;
     - Explicação clara em 1–2 frases do que acontece ali;
     - Bloco `<pre>` com o **trecho real e enxuto do código** (com comentários didáticos curtos e cores de destaque).

4. **Seção 4 — Outros Fluxos que Você Pode Explorar:**
   - Lista de **3 a 5 outros fluxos reais** identificados no projeto, cada um com uma descrição de 1 linha, avisando: *"Peça para abrir qualquer um destes fluxos e eu gero o passo a passo completo no mesmo formato!"*

### Passo 3 — Abrir no Chromium e responder ao usuário
1. Abra o arquivo HTML no navegador:
   ```bash
   setsid -f chromium <caminho_absoluto_do_html> >/dev/null 2>&1
   ```
2. Na resposta do chat:
   - Forneça o link clicável `file://` para o HTML gerado e para os arquivos reais do fluxo aberto.
   - Faça um resumo super conciso (3–5 linhas) do fluxo principal aberto.
   - Liste os **outros fluxos disponíveis** do projeto e pergunte qual deles o usuário quer abrir em seguida (ou se quer aprofundar algum passo específico).

## Modo "Abrir Outro Fluxo"
Se o usuário responder escolhendo um dos fluxos secundários sugeridos:
- Leia as linhas reais daquele fluxo específico no código;
- Gere um novo HTML focado naquele fluxo (mantendo o mini-diagrama de contexto + passo a passo real no código + sugestão dos fluxos restantes) e abra no Chromium.
