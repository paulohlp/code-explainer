---
name: code-explainer
description: Explica o propósito real, a arquitetura, a estrutura de pastas e os fluxos de qualquer projeto de software de forma didática para quem está aprendendo, gerando uma página HTML autocontida a partir de um template base com visão geral clara ("O que é e para que serve"), navegação lateral fixa (TOC), explicação das pastas (com analogia do mundo real), diagrama visual SVG interativo (rastreamento de caminhos/camadas, zoom, pan e tela cheia), alternância de tema escuro/claro, passo a passo do fluxo principal no código real (com fact-check automático de arquivos e linhas), glossário didático com tooltips, modo opcional Crítica/Raio-X e convite para explorar outros fluxos do sistema, abrindo automaticamente no navegador.
version: "2.0.0"
created_at: "2026-12-13"
---

# Code Explainer

Skill didática para explicar qualquer projeto ou base de código de forma visual, interativa, acessível para quem está aprendendo e 100% fundamentada no código real.

## Quando usar

Ative esta skill sempre que o usuário pedir para:
- Entender o propósito, a arquitetura, a estrutura de pastas ou a organização de um projeto ("explique esse código", "me explica as pastas", "como esse projeto funciona", "use code-explainer").
- Visualizar um diagrama interativo das camadas/pastas e acompanhar um fluxo real passo a passo no código.
- Fazer uma análise crítica/técnica dos riscos e acoplamentos do projeto ("explique em modo crítica", "faça um raio-x arquitetural").
- Explorar um fluxo secundário específico de um projeto já explicado anteriormente.

## Dois Modos de Profundidade

1. **Modo Didático (padrão):** foco em clareza, analogias do mundo real, tradução de jargões (glossário + tooltips) e leitura acessível para quem está aprendendo. Deixe `{{MODE_BADGE}}` como `Modo Didático` e `{{CRITIC_SECTION_HTML}}` vazio (`""`).
2. **Modo Crítica / Raio-X (opcional):** ativado quando o usuário pede *"modo crítica"*, *"raio-x"*, *"riscos"*, *"acoplamentos"* ou *"pontos de melhoria"*. Mantém toda a base didática e adiciona a seção `<section id="raio-x">` (`{{CRITIC_SECTION_HTML}}`) apontando acoplamentos, riscos arquiteturais, pontos frágeis e melhorias concretas — sempre com `arquivo:linhas` reais verificados no fact-check. Defina `{{MODE_BADGE}}` como `Modo Didático + Raio-X`.

## Regras de Ouro

1. **Zero chute — leia o código real primeiro:** antes de escrever qualquer explicação ou diagrama, leia `README.md`/manifestos, inspecione a árvore real de diretórios, o ponto de entrada (`main`/`app`/`index`) e as linhas exatas dos arquivos envolvidos no fluxo principal.
2. **Linguagem didática e sem jargão solto:** escreva em **português claro**, como para alguém que está aprendendo programação/arquitetura. Sempre que usar um termo técnico (ex.: *callback*, *snapshot*, *adapter*, *event loop*, *lease*, `.venv`), envolva-o em `<span class="term" tabindex="0" data-def="Explicação simples...">termo</span>` para ativar o tooltip interativo e registre-o no Glossário do Projeto.
3. **Use o template base (`assets/template.html`):** parta sempre do esqueleto autocontido em `assets/template.html` (CSS/JS inline, navegação lateral fixa com *scroll-spy*, toggle tema escuro/claro + impressão amigável, classes semânticas por camada, rastreamento interativo, zoom/pan/tela cheia no SVG, tooltips/glossário pesquisável e zero CDN externa) para economizar tokens e garantir consistência visual.
4. **Tudo dentro do HTML:** o texto didático completo (visão geral de propósito, analogia do mundo real, o que cada pasta faz, por que existe, como as pastas são criadas, regra das ligações e glossário) **DEVE estar dentro do próprio HTML gerado**, junto com o diagrama SVG interativo e o passo a passo no código — nunca deixe a explicação só no chat.
5. **Fact-check obrigatório antes de abrir:** valide **100% dos `arquivo:linhas`** citados no HTML (incluindo os da seção Raio-X, quando ativa), a integridade do `<svg>` em `#svg-stage` e o casamento dos `data-layer` entre diagrama e passos antes de finalizar e abrir o arquivo no navegador.
6. **Sempre abra no navegador corretamente (multiplataforma):**
   - **Linux:** `setsid -f chromium <caminho_absoluto_do_html> >/dev/null 2>&1` (ou `setsid -f xdg-open <caminho_absoluto_do_html> >/dev/null 2>&1`). **Nunca** use `xdg-open ... &` em subshell (o processo morre ao encerrar a subshell).
   - **macOS:** `open "<caminho_absoluto_do_html>"`
   - **Windows (PowerShell):** `Start-Process "<caminho_absoluto_do_html>"` (ou `cmd /c start "" "<caminho_absoluto_do_html>"`)
7. **Sempre indique outros fluxos:** ao concluir, mostre (tanto no rodapé do HTML quanto na resposta do chat) outros **3 a 5 fluxos reais** que existem naquele projeto e pergunte se o usuário quer abrir algum deles da mesma forma.

## Procedimento Passo a Passo

### Passo 1 — Inspecionar o projeto real
1. **Leia primeiro o contexto e o propósito do projeto:** inspecione `README.md`, arquivos de manifesto (`pyproject.toml`, `package.json`, `Cargo.toml`, etc.) e a docstring do ponto de entrada para entender com precisão **o que o projeto é**, **qual problema real ele resolve**, **como uma pessoa usa no dia a dia** e quais são seus **recursos concretos**.
2. Liste a árvore de pastas do projeto (ignorando `.git`, `node_modules`, `.venv`, `__pycache__`, `dist`, `build`).
3. Identifique:
   - O **ponto de entrada** (onde o app liga e conecta as peças).
   - As **pastas/camadas principais** e a direção real das importações/dependências.
   - As **pastas auxiliares/automáticas** (ex.: `tests/`, `docs/`, `.venv/`, `node_modules/`, caches).
   - O **fluxo principal** (a jornada mais representativa do sistema, de ponta a ponta — ex.: "usuário aperta botão físico → ação executa → tela atualiza", ou "requisição HTTP chega → valida → salva no banco → responde").
   - **5 a 10 termos técnicos reais** presentes no código/documentação para compor o Glossário + tooltips.
   - **3 a 5 fluxos secundários reais** que o usuário pode querer explorar depois (ex.: salvar configuração, autenticação, tratamento de erro/reconexão, tarefas em segundo plano, integrações externas).
   - *(Somente no Modo Crítica / Raio-X)* **3 a 5 pontos críticos reais** (acoplamentos, arquivos monolíticos, riscos de concorrência/erro, gargalos ou débitos técnicos) com `arquivo:linhas`.
4. Leia os trechos exatos do código (anotando `arquivo:linha_inicial-linha_final`) para cada passo do fluxo escolhido.

### Passo 2 — Gerar a página HTML autocontida a partir do template base
1. Leia o template base em `assets/template.html` (no mesmo diretório desta skill).
2. Substitua todos os placeholders `{{...}}` (não deixe nenhum `{{...}}` sobrando no arquivo final) e salve o HTML em `<artifactDir>/code_explainer_<nome_do_projeto>.html` (ou, se não houver diretório de artefatos, em `/tmp/code_explainer_<nome_do_projeto>.html`).
3. Use as classes semânticas de camada já definidas no template (`layer-entry`, `layer-core`, `layer-modules`, `layer-adapters`, `layer-ui`, `layer-aux`) e os spans de destaque de código (`.kw`, `.fn`, `.str`, `.num`, `.cm`, `.var`) para manter consistência visual sem reescrever o CSS.

O HTML final **deve continuar 100% autocontido** (zero CDN externa) e conter **obrigatoriamente a abertura de propósito + estas seções nesta ordem**:

0. **Abertura — O que é este projeto e para que serve (`{{PROJECT_SUBTITLE}}` e `{{PROJECT_OVERVIEW_HTML}}`):**
   - **Nunca use descrições genéricas de 1 frase** (como *"sistema modular em Python que gerencia eventos"*). Quem nunca viu o projeto precisa entender imediatamente o que ele faz na vida real antes de ver qualquer pasta.
   - Preencha `{{PROJECT_OVERVIEW_HTML}}` usando `.overview-grid` + `.overview-block` + `.feature-pills` cobrindo 3 pontos concretos baseados no `README`/código real:
     - **O que é e para que serve:** qual problema resolve na prática e por que existe (2–3 frases claras e diretas);
     - **Como funciona no dia a dia:** como o usuário interage com ele (ex.: teclas/dials físicos + painel web, linha de comando, extensão de navegador, API);
     - **O que ele já faz na prática (`.feature-pills`):** lista curta e fiel dos principais recursos/módulos reais encontrados no projeto.

1. **Seção 1 — Como a casa é dividida (`{{ANALOGY_HTML}}`, `{{FOLDER_CARDS_HTML}}`, `{{FOLDER_ORIGIN_HTML}}`):**
   - **Analogia do mundo real** que encaixe perfeitamente no projeto (ex.: smartphone + apps, restaurante + cozinha, empresa + setores).
   - **Card `.folder-card` para cada pasta principal** explicando:
     - O que mora ali;
     - **Por que** fica separado (`.folder-why`);
     - O papel do ponto de entrada ("Botão de Ligar").
   - **Como essas pastas são criadas:** deixar explícito o que foi organizado manualmente pelos desenvolvedores vs. o que é gerado automaticamente por ferramentas (`.venv`, `node_modules`, caches, `tests/`).

2. **Seção 2 — Diagrama Visual Interativo (`{{SVG_DIAGRAM_HTML}}`, `{{GOLDEN_RULE_HTML}}`):**
   - SVG inline com caixas coloridas representando o ponto de entrada, as pastas/camadas e o núcleo/base.
   - **Marcação para rastreamento interativo (obrigatória):**
     - Envolva cada caixa de camada em `<g class="svg-node" data-layer="<id_da_camada>">...</g>` (ex.: `entry`, `adapters`, `core`, `modules`, `web`, `infra`).
     - Envolva cada seta/rótulo de ligação em `<g class="svg-edge" data-from="<camada_origem>" data-to="<camada_destino>" data-steps="1,2">...</g>` (use `data-steps` com os números dos passos do fluxo que passam por aquela seta; deixe omitido ou vazio para ligações estruturais fora do fluxo aberto).
     - Ao passar o mouse/clicar em uma camada ou clicar em um passo do fluxo, o script do template destaca aquele caminho/setas e esmaece o restante automaticamente; os controles de zoom (`− / 100% / +`), pan (arrastar quando ampliado), tela cheia (`⛶ Expandir`) e o toggle de tema claro/escuro também já vêm prontos no template.
   - Um banner `.golden-rule` explicando a **regra de ouro das ligações** daquele projeto e por que ela facilita manutenção e testes.

3. **Seção 3 — Fluxo Principal Aberto Passo a Passo no Código Real (`{{FLOW_TITLE}}`, `{{FLOW_STEPS_HTML}}`):**
   - Título concreto descrevendo a ação do usuário (ex.: *"O que acontece quando você aperta a Tecla 1 (Pomodoro)?"*).
   - De **4 a 6 passos `.step-card` sequenciais** ligados por `<div class="step-arrow">▼</div>`, cada um com:
     - Atributos **`data-step="<numero>"`**, **`data-layer="<id_da_camada>"`** (mesmo ID usado no `.svg-node`) e, opcionalmente, **`data-targets="<camadas_vizinhas>"`** (separadas por vírgula) para destacar a camada de destino no SVG ao clicar no passo;
     - Classe de camada correspondente à pasta onde o código roda (borda esquerda colorida);
     - Título curto em linguagem simples;
     - Badge `.file-badge` com **`caminho/relativo/do/arquivo.ext:linha_inicial-linha_final`** (ou `:linha`);
     - Explicação clara em 1–2 frases do que acontece ali;
     - Bloco `<pre><code>` com o **trecho real e enxuto do código** (com comentários didáticos curtos).

4. **Seção 4 — Glossário Didático do Projeto (`{{GLOSSARY_HTML}}` + tooltips `.term`):**
   - De **5 a 10 itens `.glossary-item`** (`.glossary-term` + `.glossary-def`) traduzindo termos técnicos reais do projeto para português simples e explicando onde aparecem naquele repositório.
   - Ao longo do texto das seções anteriores, envolva menções-chave desses termos em `<span class="term" tabindex="0" data-def="Definição curta...">termo</span>` para o leitor consultar o significado sem sair do parágrafo.

5. **Seção Opcional — Modo Crítica / Raio-X (`{{CRITIC_SECTION_HTML}}`):**
   - No **Modo Didático (padrão)**, substitua por string vazia `""` (o link no TOC some automaticamente).
   - No **Modo Crítica / Raio-X**, preencha com `<section id="raio-x">` contendo 3 a 5 cards `.critic-card` com severidade `.sev-high` (Alto), `.sev-med` (Médio) ou `.sev-low` (Sugestão), badge `.file-badge` real (validado pelo fact-check!), explicação do risco/acoplamento e ação recomendada.

6. **Seção 5 — Outros Fluxos que Você Pode Explorar (`{{OTHER_FLOWS_HTML}}`):**
   - Lista de **3 a 5 outros fluxos reais** (`.other-flow-item`) identificados no projeto, cada um com título e descrição de 1 linha.

### Passo 3 — Fact-check obrigatório (antes de abrir no navegador)
Antes de abrir o HTML ou responder ao usuário, valide o arquivo gerado contra o repositório real:

1. **Verifique todos os badges `.file-badge` (`arquivo:linha` ou `arquivo:inicio-fim`), a integridade do `<svg>` e o casamento interativo das camadas:**
   Execute uma checagem rápida a partir da raiz do projeto analisado para confirmar que cada arquivo existe, que o intervalo de linhas é válido, que nenhum `{{PLACEHOLDER}}` restou sem preencher, que o SVG está íntegro em `#svg-stage` e que todo `data-layer` usado nos passos existe no SVG:

   ```bash
   python3 -c '
   import pathlib, re, sys
   root = pathlib.Path(sys.argv[1])
   html = pathlib.Path(sys.argv[2]).read_text(encoding="utf-8")
   leftovers = re.findall(r"\{\{[A-Z0-9_]+\}\}", html)
   assert not leftovers, f"Placeholders sobrando: {leftovers}"
   refs = re.findall(r"class=\"file-badge\">([^<]+)</span>", html)
   assert refs, "Nenhum .file-badge encontrado"
   errors = []
   for ref in refs:
       m = re.match(r"^(.+):(\d+)(?:-(\d+))?$", ref.strip())
       if not m:
           errors.append(f"Formato inválido: {ref}")
           continue
       rel, start, end = m.group(1), int(m.group(2)), int(m.group(3) or m.group(2))
       p = root / rel
       if not p.is_file():
           errors.append(f"Arquivo inexistente: {rel}")
           continue
       total = len(p.read_text(encoding="utf-8", errors="ignore").splitlines())
       if start < 1 or end < start or end > total:
           errors.append(f"Linhas fora do intervalo ({total} linhas): {ref}")
   svg_match = re.search(r"id=\"svg-stage\">\s*(<svg[\s\S]*?</svg>)", html)
   if not svg_match or "<style>" in svg_match.group(1) or "<body>" in svg_match.group(1):
       errors.append("SVG ausente ou corrompido dentro de #svg-stage")
   svg_layers = set(re.findall(r"class=\"svg-node\"[^>]*data-layer=\"([^\"]+)\"", svg_match.group(1) if svg_match else ""))
   step_layers = set(re.findall(r"class=\"step-card[^\"]*\"[^>]*data-layer=\"([^\"]+)\"", html))
   if not svg_layers:
       errors.append("Nenhum .svg-node[data-layer] encontrado no diagrama SVG")
   missing_layers = step_layers - svg_layers
   if missing_layers:
       errors.append(f"Camadas nos passos ausentes no SVG: {sorted(missing_layers)}")
   assert not errors, "Fact-check falhou:\n" + "\n".join(errors)
   print(f"OK: {len(refs)}/{len(refs)} referências válidas | {len(svg_layers)} camadas interativas no SVG")
   ' "<RAIZ_DO_PROJETO>" "<CAMINHO_DO_HTML>"
   ```

2. **Confira a fidelidade do conteúdo:**
   - Confirme que cada `<pre><code>` corresponde de fato às linhas citadas naquele badge (sem inventar funções, rotas ou variáveis).
   - Confirme que todas as pastas exibidas nos cards e no diagrama SVG existem de fato no projeto e que a direção das setas reflete os imports/chamadas reais.
3. **Corrija qualquer divergência imediatamente** e rode a validação novamente até obter `OK: N/N referências válidas`. Preencha `{{FACT_CHECK_BADGE}}` com o resultado real (ex.: `Fact-check OK · 5/5 referências`).

### Passo 4 — Abrir no navegador e responder ao usuário
1. Abra o arquivo HTML no navegador conforme o sistema operacional do usuário (Linux: `setsid -f chromium ... >/dev/null 2>&1`, macOS: `open ...`, Windows: `Start-Process ...`).
2. Na resposta do chat:
   - Forneça o link clicável `file://` para o HTML gerado e para os arquivos reais do fluxo aberto.
   - Faça um resumo super conciso (3–5 linhas) do fluxo principal aberto e informe o resultado do `fact-check` (`N/N referências válidas`).
   - Liste os **outros fluxos disponíveis** do projeto e pergunte qual deles o usuário quer abrir em seguida (ou se quer rodar o **Modo Crítica / Raio-X**).

## Modo "Abrir Outro Fluxo"
Se o usuário responder escolhendo um dos fluxos secundários sugeridos:
- Leia as linhas reais daquele fluxo específico no código;
- Gere um novo HTML usando o mesmo `assets/template.html` focado naquele fluxo (mini-diagrama interativo de contexto + passo a passo real no código + glossário dos termos do fluxo + sugestão dos fluxos restantes);
- Execute o **Passo 3 (Fact-check obrigatório)** e abra no navegador.
