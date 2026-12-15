# AGENTS.md — Diretrizes para Agentes AutÃ´nomos de IA na Suíte de Tradução Multilíngue do PSBBN

Este documento define padrões arquiteturais, diretrizes técnicas e regras operacionais de segurança para agentes de IA autônomos (como Google Antigravity, Claude Code, Cursor e Codex) que modificam, executam ou estendem a **Suíte de Tradução Multilíngue do PSBBN**.

---

## 1. Visão Geral do Projeto e Arquitetura

* **Aplicação Alvo:** PlayStation 2 — Broadband Navigator (PSBBN Definitive Project por CosmicScale).
* **Desenvolvedor:** **Emerson Teles**.
* **Projeto Alvo e Modder do PSBBN:** **CosmicScale** (criador e mantenedor do PSBBN Definitive Project, responsável por montar, moddar e aprimorar o SO PSBBN).
* **Função do Repositório:** Suíte automatizada completa de localização, tradução, validação e empacotamento multilíngue desenvolvida por **Emerson Teles** especificamente para o projeto do **CosmicScale**, com suporte a 40 idiomas em 6 módulos de sistema.

### Os 6 Módulos do Sistema:
1. **System PSBBN (`System PSBBN/`):** Traduz todos os arquivos centrais do SO do PS2: diálogos XML, guias do usuário (`opt0/bn/script/guide/`), ajuda HTML do navegador ATOK/NetFront e itens de menu do `sysconf.xml`. Gera o pacote de distribuição `bnupdate.tar.gz`.
2. **Script PSBBN (`Script PSBBN/`):** Traduz as strings em `eng.txt` utilizadas pela interface do instalador Linux/WSL. Aplica limite rigoroso de caracteres no terminal ($\le 104$ caracteres).
3. **Launcher Windows (`Launcher_Windows/`):** Gera e mantém as configurações de interface multilíngue e detecção automática de localidade para o instalador do Windows em todos os 40 idiomas, com expansão dinâmica de chaves em tempo real.
4. **Changelog Main (`Changelog_Main/`):** Localiza as notas de lançamento e histórico de versões do instalador.
5. **Changelog Patch (`Changelog_Patch/`):** Localiza os históricos de atualização de canais e patches incrementais.
6. **Readme (`Readme/`):** Localiza a documentação técnica (`README.md`), preservando sintaxe markdown, blocos de comandos, badges, âncoras e URLs externas.

---

## 2. Invariantes Críticas de Segurança (REGRAS OBRIGATÃ“RIAS)

Agentes autônomos que operam neste repositório DEVEM respeitar rigorosamente as 19 invariantes a seguir:

### 1. ARQUITETURA DUAL DE CODIFICAÇÃO: PS2 XML (SEM BOM) vs POWERSHELL PS1 (COM BOM)
* **Arquivos XML do PS2 (`.xml`, `.html`):** O parser C/C++ do PlayStation 2 exige `<?xml` exatamente no byte 0. Qualquer Byte Order Mark (BOM) faz o kernel do console travar ou entrar em loop infinito. Arquivos XML do sistema DEVEM SEMPRE ser salvos sem BOM:
  ```powershell
  $utf8NoBom = New-Object System.Text.UTF8Encoding($false)
  [System.IO.File]::WriteAllText($targetPath, $content, $utf8NoBom)
  ```
* **Scripts Windows PowerShell (`.ps1`) e Markdown (`.md`):** O Windows PowerShell 5.1 interpreta scripts sem BOM como ANSI/Windows-1252. Em scripts que contêm dicionários multilíngues (tagalo, árabe, russo, japonês, etc.), a ausência de BOM corrompe strings e causa centenas de erros de sintaxe no AST. Todos os arquivos `.ps1` e `.md` DEVEM SEMPRE ser salvos em UTF-8 **COM BOM**:
  ```powershell
  $utf8Bom = New-Object System.Text.UTF8Encoding($true)
  [System.IO.File]::WriteAllText($scriptPath, $content, $utf8Bom)
  ```

### 2. REPARO DIRECIONADO DE XML E INTEGRIDADE DE ATRIBUTOS
* Pacotes upstream possuem falhas conhecidas de sintaxe em arquivos específicos (ex: aspas literais não escapadas em `error.xml:13`: `value="...from "Check/Change"..."`).
* Os agentes NUNCA devem rodar regex genéricos que substituam aspas globais dentro de tags, pois isso destrói atributos XML válidos (como `subgroup="info_item"`).
* Os reparos devem ser cirúrgicos e direcionados:
  ```powershell
  $line = $line -replace 'value="([^"]*?)"Check/Change"([^"]*?)"', 'value="$1&quot;Check/Change&quot;$2"'
  ```
* Assegurar entidades XML válidas: `&amp;`, `&lt;`, `&gt;`, `&quot;` e `&apos;`.

### 3. RECONSTRUÇÃO DE TEXTAREA EM GUIAS DO USUÃRIO E QUEBRA BALANCEADA
* Nos arquivos XML de guias do usuário (`opt0/bn/script/guide/*.xml`), o texto dentro de `<TEXTAREA>` frequentemente está dividido no meio de frases entre várias tags `<LINE>`.
* Traduzir linhas individuais gera frases sem sentido. Os agentes DEVEM:
  1. Concatenar tags `<LINE>` quebradas em parágrafos completos.
  2. Traduzir o parágrafo contínuo.
  3. Reformatar o texto traduzido com quebra de linha balanceada ($\le 52$ caracteres por linha) e indentação de 2 espaços.
  4. Recalcular cabeçalhos de `<TEXTAREA>`:
     * Se total de linhas $\le 14$: `visible="N"` e `scrollbar="false"`.
     * Se total de linhas $> 14$: `visible="14"` e `scrollbar="true"`.
* Ã‰ expressamente proibido deixar preposições isoladas ou palavras órfãs no final de linhas.

### 4. INJEÇÃO DE PERMISSÃO BINÁRIA POSIX 0755 EM TAR.GZ NO WINDOWS
* Quando a origem incluir `./opt0/bn/bin/bn`, o `bnupdate.tar.gz` gerado deve preservar a permissão POSIX executável (`-rwxr-xr-x` / octal `0755`). A sobreposição atual `eng/` do repositório Language Packs pode não conter esse binário; não o adicione nem o fabrique.
* O `tar.exe` nativo do Windows não preserva bits executáveis POSIX. Aplique o patch somente às entradas executáveis que realmente existirem no arquivo.
* Para cada entrada executável existente:
  1. Extraia ou crie o arquivo `.tar` descompactado.
  2. Procure o cabeçalho de 512 bytes da entrada executável, incluindo `./opt0/bn/bin/bn` quando fornecida.
  3. Sobrescreva o campo de modo octal (bytes 100–107) com `0000755\0`.
  4. Limpe o campo de checksum (bytes 148–155) com espaços ASCII (`0x20`).
  5. Calcule a soma não assinada dos 512 bytes do cabeçalho.
  6. Grave o checksum recalculado nos bytes 148–155 como octal de 6 dígitos seguido por null e espaço.
  7. Comprima para `.tar.gz` com .NET `System.IO.Compression.GZipStream`.

### 5. BLINDAGEM DE TOKENS MARKDOWN E VARREDURA FINAL DE SEGURANÇA
* Ao processar documentação Markdown (`README.md`), os agentes DEVEM proteger a formatação antes de chamar APIs de tradução:
  * Código inline (`` `code` ``) $\rightarrow$ `XYZICODE_{n}_XYZ` (armazenado diretamente em memória para manter o texto 100% idêntico)
  * Links Markdown (`[texto](url)`) $\rightarrow$ `[texto](https://u{n}.link)`
  * URLs brutas $\rightarrow$ `https://r{n}.link`
  * Tags HTML $\rightarrow$ `XYZHTMLTAG_{n}_XYZ` (restauradas por regex estritamente delimitados)
* Expressões de restauração DEVEM tolerar espaçamento inserido pelos tradutores (ex: `XYZICODE _ 0 _ XYZ`).
* Uma **Varredura Final de Segurança** obrigatória deve ser executada em 100% das linhas traduzidas para garantir 0 tokens `XYZ_` restantes.

### 6. ISOLAMENTO ABSOLUTO DE BLOCOS DE CÃ“DIGO (NENHUMA TRADUÇÃO DE COMANDOS)
* Linhas dentro de cercas de código (``` ou ~~~) representam comandos de terminal, scripts bash e caminhos do sistema (ex: `cd PSBBN-Definitive-Project`, `sudo apt update`, `./PSBBN-Definitive-Patch.sh`).
* Os agentes DEVEM manter controle de estado `$inCodeFence`: todas as linhas dentro de blocos de código DEVEM permanecer 100% intocadas em inglês. Traduzir comandos bash quebra os scripts de instalação e é estritamente proibido.

### 7. CONTEXTUALIZAÇÃO DE CABEÇALHOS E IMUNIDADE A FALSOS COGNATOS
* O Google Tradutor confunde frequentemente a palavra inglesa "Main" com a palavra malaia/austronésia "main" (que significa "jogar"). Em versões antigas, `## Main Menu` foi corrompido para `## Play Menu`.
* Os agentes DEVEM blindar `Main Menu` e aplicar mapeamentos contextuais de dicionário:
  * Filipino/Tagalo: `## Pangunahing Menu` (nunca `## Play Menu`)
  * Português (BR e PT): `## Menu Principal`
  * Espanhol: `## Menú Principal`
  * Francês: `## Menu Principal`
  * Alemão: `## Hauptmenü`
  * Italiano: `## Menu Principale`
  * Russo: `## Ð“Ð»Ð°Ð²Ð½Ð¾Ðµ Ð¼ÐµÐ½ÑŽ`
  * Japonês: `## ãƒ¡ã‚¤ãƒ³ãƒ¡ãƒ‹ãƒ¥ãƒ¼`

### 8. SINCRONIZAÇÃO DE Ã‚NCORAS E REFERÃŠNCIAS CRUZADAS
* Ã‚ncoras de cabeçalhos no Markdown (`#slug`) dependem de hífens ASCII minúsculos no GitHub. Ao localizar títulos, referências internas (`[Coleção de Jogos](#game-collection)`) devem sincronizar perfeitamente com o sumário.
* Os agentes devem garantir que todos os links internos de âncora funcionem sem links quebrados.

### 9. LIMITES RIGOROSOS DE LINHA NO SCRIPT PSBBN ($\le 104$ CARACTERES)
* O terminal do instalador Linux renderiza diálogos com largura de tela de 104 caracteres. Linhas com mais de 104 caracteres quebram e corrompem o menu do instalador.
* Agentes que modificam ou executam o `Script PSBBN` devem passar todas as strings traduzidas por `Fit-ScriptLineLength $str 104`, aplicando hifenização inteligente e quebra de espaços.

### 10. EXPANSÃO DINÃ‚MICA AUTÃ”NOMA NO LAUNCHER WINDOWS
* O `Launcher_Windows/` deve ser capaz de operar de forma autÃ´noma. Caso o script upstream adicione novas strings, o `Translate-Launcher-Windows.ps1` detecta automaticamente as chaves ausentes, traduz dinamicamente em tempo real para os 40 idiomas e integra ao arquivo final sem corromper blocos existentes.

### 11. DOWNLOAD AUTOMÁTICO DAS FONTES OFICIAIS MAIS RECENTES DO GITHUB
* Antes da tradução do System PSBBN, baixe o arquivo público do branch `main` de `CosmicScale/PSBBN-Definitive-Project-Language-Packs`, use somente o diretório `eng/` e mapeie seus arquivos para `opt0/bn/`.
* Rastreie a árvore inglesa com uma impressão SHA-256 dos caminhos relativos e do conteúdo dos arquivos. Para esse download, use o arquivo público do codeload e evite a API REST anônima do GitHub.
* Mantenha os arquivos ingleses baixados em uma área temporária de `input/` e remova-os após a tradução ou o cancelamento. Se o GitHub estiver indisponível, use uma fonte local de fallback em `input/`; não mantenha cache baixado entre execuções.

### 12. GERAÇÃO LIMPA DE ARQUIVO ÃšNICO E SEPARAÇÃO ESTRITA (PT-BR vs PT-PT)
* Traduzir para Português (Brasil) gera exclusivamente `README-PT-BR.md`.
* Traduzir para Português (Portugal) gera exclusivamente `README-PT-PT.md`.
* Nomes antigos legados (`README-POR.md`, `README-PTT.md`) foram completamente eliminados. Vocabulário específico europeu (`ficheiros`, `aplicações`, `ecrã`) é aplicado estritamente ao `PT-PT`.

### 13. LIMPEZA AUTOMÃTICA DE CACHE TEMPORÃRIO E PRESERVAÇÃO DO BANCO MESTRE
* Ao concluir a tradução de lotes, os arquivos de cache de trabalho (`cache_*.json`) são excluídos automaticamente.
* Bancos de dados permanentes como `Launcher_Windows/data/launcher_text_40langs.json` são preservados de forma rigorosa e protegidos contra exclusão.

### 14. PASTA INDIVIDUAL SEPARADA NO LAUNCHER WINDOWS
* A subpasta `individual/` dentro de `Launcher_Windows/output/individual/` gera blocos de scripts isolados por idioma (`01_ara.txt`, `25_por.txt`, etc.). Essa organização é mandatória para integração e revisão manual pelo CosmicScale.

### 15. LIMPEZA AUTOMÁTICA DAS FONTES BAIXADAS EM INPUT
* Registre somente os artefatos de origem baixados pela operação atual. Exclua esses arquivos após a tradução ou o cancelamento e remova as subpastas temporárias vazias.
* Nunca exclua a pasta `input/` inteira nem fontes locais de fallback. Preserve os resultados de tradução em `output/`.

### 16. AVISO DE TEXTURAS BALANCEADO EM DUAS LINHAS
* O aviso de texturas alertando que arquivos `.tm2` / `.png` requerem edição manual de imagem deve ser exibido em 2 linhas balanceadas ($\le 84$ caracteres por linha) e centralizado na cor DarkYellow.

### 17. MATRIZ DE CONFIRMAÇÃO NATIVA EM 40 IDIOMAS (LangAppliedSuccess)
* A confirmação exibida ao trocar o idioma da interface deve utilizar traduções nativas em todos os 40 idiomas contidos em `$Global:UI_Translations40`. Os agentes nunca devem recorrer ao inglês quando um idioma for selecionado.

### 18. PROGRESSO DE DOWNLOAD E CANCELAMENTO COM ESC
* Todo download deve mostrar barra percentual quando o servidor informar o tamanho total, tamanho recebido e total em KB e velocidade em tempo real em KB/s. Não exiba o tamanho dos arquivos baixados em bytes.
* Implementado via `PSBBNCancelMonitor` (Win32 `GetAsyncKeyState(0x1B)` / tecla `ESC`), `HttpWebRequest.Abort()`, `Throw-IfPSBBNCancelRequested`, `Write-DownloadProgress`, `Set-CurrentTranslationSourceSize` e `Register-DownloadedInputArtifact`: pressionar `ESC` interrompe o download ou a solicitação de tradução ativa, exclui arquivos parciais e fontes baixadas registradas e retorna ao menu principal. Uma nova tentativa inicia outro download do começo.

### 19. NORMALIZAÇÃO UNIVERSAL DE ASPAS EM ATRIBUTOS XML E IMUNIDADE A APÃ“STROFOS/ELISÃ•ES
* Em arquivos XML do PS2, atributos podem ser definidos com aspas simples (`value='...'`) ou aspas duplas (`value="..."`).
* Em idiomas românicos (italiano, francês, catalão) e contrações em inglês, palavras contêm naturalmente apóstrofos e elisões (*d'accordo*, *l'avvio*, *dell'unità*, *c'è*, *l'album*, *d'autenticazione*, *l'élaboration*, *don't*).
* Se um atributo delimitado por aspas simples contiver um apóstrofo não escapado (`value='D'accordo'`), o parser XML trata 'D' como o valor do atributo e dispara exceção: `"XmlException: 'accordo' is an unexpected token. Expecting white space"`.
* **Regra:** Todos os atributos XML DEVEM ser normalizados para aspas duplas padrão (`name="..."`) durante a etapa de pré-reparo (`Repair-PsbbnXml` Regra 4) e durante as substituições de tradução por regex (`label=`, `value=`, `cross=`, etc.).
* Dentro de atributos com aspas duplas, aspas duplas internas são escapadas como `&quot;`, colchetes angulares `<` como `&lt;`, e e-comerciais como `&amp;`, enquanto apóstrofos (`'`) permanecem caracteres nativos 100% válidos sem necessidade de fechamento prematuro ou poluição de entidades.

### 19. PROTEÇÃO DOS BOTÃ•ES DO CONTROLE PLAYSTATION E NOME DO DESENVOLVEDOR (CosmicScale)
* **Proteção do Nome do Desenvolvedor (`CosmicScale`):** `CosmicScale` (e `Cosmic Scale`) é o pseudÃ´nimo do desenvolvedor e engenheiro reverso que modou, montou e mantém o PSBBN Definitive Project. Ele NUNCA deve ser traduzido em nenhum idioma (evitando corrupções automáticas de motores de tradução como "Escala Cósmica", "Kosmische Skala", "Ã‰chelle Cosmique", "Scala Cosmica", etc.).
* **Botões Físicos do Controle PlayStation (`START` e `SELECT`):** Os controles físicos de PlayStation possuem `START` e `SELECT` gravados em inglês no hardware em todas as regiões do mundo. Em textos localizados e instruções de jogos, os botões NUNCA devem ser traduzidos para o espanhol (`INICIO`, `SELECCIONAR`), português (`INICIAR`, `SELECIONAR`), francês (`DÃ‰MARRER`, `SÃ‰LECTIONNER`), alemão, italiano, etc.
* **Diferenciação Inteligente (Botão vs Verbos/Menus em Frases Normais):** Verbos e termos de texto natural (`Select which titles appear...` -> `Selecione quais títulos...`, `To start a graphical interface...` -> `Para iniciar uma interface gráfica...`, `Start menu` -> `menu Iniciar` / `menú Inicio`, `Start Mode` -> `Modo de Inicialização`) devem ser traduzidos naturalmente. O isolamento de caixa alta (`-creplace '\bSTART\b'`, `-creplace '\bSELECT\b'`) protege os botões enquanto permite a tradução fluida de verbos em minúsculas/TitleCase, complementado por varreduras pós-tradução para combinações de botões (`SELECT + START`, `L1 + ... + START`) e qualificadores explícitos (`botón START`, `botão SELECT`).
* **Código Inline (`XYZICODE`) e Linhas Espaçadoras HTML Puras:** Crases inline (`` `script.py` ``) devem ser armazenadas em memória sem marcação HTML (`<code>` / `<código>`), garantindo preservação literal do código e letras maiúsculas/minúsculas. Linhas espaçadoras puramente HTML (`<p></p>`, `<div></div>`) são ignoradas antes da tradução, prevenindo corrupção de tokens e erros de ganância em expressões regulares.

---

## 3. Padrões Terminológicos Oficiais (Matriz de 40 Idiomas)

Cada arquivo traduzido deve seguir a terminologia padrão do ecossistema PlayStation 2:

| Original em Inglês | Comportamento Obrigatório / Protegido | Erros Literais Proibidos |
| :--- | :--- | :--- |
| **PSBBN Definitive Project** | Preservado em todos os 40 idiomas | *Projeto Definitivo PSBBN*, *Depinitibo Proyekto* |
| **PSBBN Launcher for Windows** | Preservado em todos os 40 idiomas | *PSBBN Launcher para Windows* |
| **CosmicScale** | Preservado sem tradução em todos os 40 idiomas | *Escala Cósmica*, *Kosmische Skala*, *Ã‰chelle Cosmique* |
| **START (Botão do Controle)** | Preservado em inglês em combinações e controles | *INICIO*, *COMENZAR*, *INICIAR*, *DÃ‰MARRER* |
| **SELECT (Botão do Controle)** | Preservado em inglês em combinações e controles | *SELECCIONAR*, *SELECIONAR*, *SÃ‰LECTIONNER* |
| **Open PS2 Loader (OPL)** | Manter sem tradução em todos os idiomas | *Buksan ang PS2 Loader*, *Abrir PS2 Loader* |
| **APA-Jail** | Manter sem tradução em todos os idiomas | *Kulungan ng APA*, *Cárcel APA*, *Prisão APA* |
| **Ember** | Manter sem tradução em todos os idiomas | *Ascua*, *Brasa* |
| **RetroAchievements** | Manter sem tradução em todos os idiomas | *RetroLogros*, *RetroConquistas* |
| **RiptOPL** | Manter sem tradução em todos os idiomas | Variações traduzidas do nome do núcleo |
| **Save Application System** | Termo técnico do console | *I-save ang Application System*, *Salvar Sistema de Aplicativo* |
| **In-Game Reset (IGR)** | Termo técnico padronizado do PS2 | Traduções literais de "resetar dentro do jogo" |
| **Virtual Memory Cards (VMC)** | Padrão da comunidade PS2 | *Virtual Memory Card* / *Cartão de Memória Virtual* |
| **MAIN POWER** | Interruptor traseiro físico do PS2 | Traduções literais de "power" como força |
| **ON/STANDBY/RESET** | Botão frontal do console PS2 | *NAKA-ON/STANDBY/I-RESET*, *LIGAR/ESPERA/REINICIAR* |
| **Main Menu** | Mapeamento contextual (`Pangunahing Menu`, `Menu Principal`) | *Play Menu*, *Menu Play* |
| **Enable / Disable (PT)** | Padronizado rigorosamente para *Ative / Desative* | *Habilite / Desabilite*, *Habilitado* |

---

## 4. Fluxo de Validação e Testes

Antes de enviar ou marcar qualquer versão, execute a rotina automatizada de verificação:

```powershell
# 1. Verificar erros de sintaxe AST em todos os scripts ps1 (deve retornar 0 erros)
Get-ChildItem -Path . -Recurse -Filter "*.ps1" | ForEach-Object {
    $errs = $null
    [System.Management.Automation.Language.Parser]::ParseFile($_.FullName, [ref]$null, [ref]$errs) | Out-Null
    [PSCustomObject]@{ File = $_.Name; Errors = $errs.Count }
}

# 2. Verificar presença do UTF-8 BOM em todos os arquivos .ps1 e .md
Get-ChildItem -Path . -Recurse -Include "*.ps1","*.md" | ForEach-Object {
    $bytes = [System.IO.File]::ReadAllBytes($_.FullName)
    $hasBom = ($bytes.Length -ge 3 -and $bytes[0] -eq 0xEF -and $bytes[1] -eq 0xBB -and $bytes[2] -eq 0xBF)
    if (-not $hasBom) { Write-Warning "$($_.Name) não possui UTF-8 BOM!" }
}

# 3. Teste de execução do script batch e CLI mestre
.\PSBBN-Translator.bat
```
