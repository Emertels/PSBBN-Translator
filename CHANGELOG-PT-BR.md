# Histórico de Alterações / Changelog (Português)

[English](CHANGELOG-EN.md) | [README](README.md)

---

## [v1.4.0]

* **Correção da blindagem de `RetroAchievements`:** Substituído o placeholder anterior (`XYZ_RETRO_ACHIEVEMENTS_XYZ`) pelo token opaco `QZXRETROACHVQZX` em todos os módulos (incluindo o script standalone `Script PSBBN`), evitando que o tradutor alterasse a grafia interna do token (como `XYZ_RETRO_ACHIEVMENTS_XYZ` em Russo nas chaves `GAME_INSTALLER_89` e `GAME_INSTALLER_97`). A restauração também passou a reconhecer variações com ou sem o segundo `E` (`ACHIEVE?MENTS`).
* **Uso contextual de artigos em Português (`pt` e `pt-pt`):** Aplicadas regras contextuais em `Apply-TermReplacements` para inserir o artigo definido onde melhora a naturalidade (`ativar/desativar/habilitar/configurar/usar o RetroAchievements`, `suporte ao RetroAchievements`, `selecionar/usar o OPL/Neutrino/Ember/RiptOPL`), mantendo mensagens curtas de ação (como `Instalando PS2 Linux...`) limpas sem artigo desnecessário.
* **Prompt de seleção de idiomas em duas linhas com marcadores (`•`):** A tela de seleção de idiomas nos 7 scripts agora exibe duas linhas organizadas com marcador à esquerda nos 40 idiomas (`• Escolha uma ou mais opções de idiomas e aperte ENTER` e `• Exemplo: 23,27`, sem espaço após a vírgula), além da atualização dos títulos e documentação para a versão `v1.4.0` (`V1.4`).
* **Avisos de cancelamento (`Esc` e `X`) e limpeza automática:** Durante downloads e traduções, os avisos com marcadores (`•`) aparecem sempre ao final do bloco com cores distintas — `Esc` em amarelo (`exclui o arquivo atual baixado`), `X` em vermelho (`exclui todos os arquivos de idiomas baixados desta execução`, sem afetar outras pastas ou execuções anteriores) e o aviso em azul ciano de que o arquivo original baixado será excluído automaticamente após a conclusão de 100% da tradução.

---

## [v1.3.0] — 15/12/2026

* **Fonte do System PSBBN:** A suíte baixa o arquivo público Codeload do repositório [PSBBN Definitive Project Language Packs](https://github.com/CosmicScale/PSBBN-Definitive-Project-Language-Packs), extrai somente `eng/` e usa esses arquivos como base em `opt0/bn/`. O Codeload evita depender da API REST anônima do GitHub, que pode responder com erro 403. Se o download falhar, uma fonte local compatível pode ser usada como fallback.
* **Correção do download do System PSBBN:** Removido o argumento duplicado da chamada que passava o idioma da interface para o download do pacote.
* **Rastreamento de versão da fonte:** A suíte calcula uma impressão SHA-256 da árvore inglesa e grava a revisão usada em `output/.source-version`. Quando a origem muda, a saída anterior é preservada em `output/.history`.
* **Pacote `bnupdate.tar.gz` opcional ao final e limpeza automática:** A geração do `bnupdate.tar.gz` deixou de ser uma etapa obrigatória durante a tradução do `System PSBBN` (que agora usa 4 etapas: `[1/4]` a `[4/4]`) e passou a ser oferecida como opção verde `[T]` na barra final (tanto na opção `[5]` quanto na opção `[7] — Traduzir Todas as Ferramentas`, que também exibe a confirmação final própria em todos os 40 idiomas). A pasta temporária `.source-version` deixou de ser gravada em `System PSBBN/output/` e é removida automaticamente ao concluir, cancelar com `Esc` ou fechar no `X`. No XML `top.xml`, nomes oficiais de marcas/serviços (`PlayStation®Now!`, `SCEJ Ch.`, `GAMECITY`, `BIGLOBE`, `So-Net`) são preservados em inglês nos 40 idiomas enquanto `CHANNEL` continua traduzido.
* **Termos protegidos:** `Ember` e `RetroAchievements` permanecem sem tradução durante o processamento dos arquivos do sistema.
* **Interface localizada:** O título e as descrições do System PSBBN acompanham o idioma da interface. As descrições do Script PSBBN foram atualizadas nos idiomas disponíveis e não dependem mais de um número fixo de linhas. Também foi corrigido o delimitador do bloco C# que causava mensagens vermelhas na inicialização.
* **Títulos das ferramentas:** Os rótulos do menu principal e os cabeçalhos dos módulos agora usam os títulos localizados no idioma da interface. O nome oficial `PSBBN Launcher for Windows` e a assinatura do autor são preservados.
* **Progresso dos downloads:** Os downloads mostram porcentagem, barra visual, tamanho recebido e total em KB e velocidade em tempo real em KB/s, sem exibir tamanhos em bytes.
* **Conclusão dos downloads:** Ao chegar a 100%, a velocidade sai da linha de progresso e o tamanho final permanece em KB. Uma mensagem verde localizada identifica o arquivo concluído antes de começar a tradução.
* **Progresso da tradução:** A barra de tradução também informa o tamanho da fonte em KB, sem mostrar velocidade de rede durante o processamento.
* **Cancelamento com Esc:** Esc interrompe downloads e chamadas de tradução em andamento, remove arquivos parciais e fontes baixadas, limpa os artefatos temporários registrados e retorna ao menu. Uma nova tentativa começa com um download novo.
* **Avisos durante a tradução:** A interface mostra em vermelho a tecla Esc para cancelar e voltar ao menu principal e, em amarelo, informa que a fonte baixada será removida automaticamente.
* **Avisos organizados e localizados:** Os avisos agora ficam logo abaixo da barra de progresso, com recuo e cores consistentes, e são exibidos no idioma selecionado para os 40 idiomas suportados.
* **Opções e saída:** Mensagens de opção inválida não pedem mais para pressionar Enter. A grade de idiomas do System PSBBN oferece `[0] Sair`, sem a indicação redundante de Enter.
* **Voltar da seleção de interface:** A opção de retorno da tela de seleção do idioma da interface usa `[B] Voltar` em vez de `[0]`, em todos os módulos e scripts independentes.
* **Etapas organizadas por ferramenta:** Cada módulo mostra seu cabeçalho localizado antes do trabalho e numera download, tradução e geração de saída em uma sequência própria. O System PSBBN usa cinco etapas (download, cópia, XML, ATOK e pacote); os demais módulos exibem somente as etapas que executam.
* **Resumo do download concluído:** A linha verde agora mostra o nome do arquivo seguido do tamanho final em KB. A velocidade continua visível durante a transferência e some ao concluir; o progresso final fica em 100% sem taxa.
* **Textos de andamento:** Removida uma confirmação redundante em inglês sobre a extração da fonte do System PSBBN; o aviso de cópia da saída anterior agora acompanha o idioma da interface. O prompt de escolha não repete os dois-pontos, e a saída não exibe mais “(Enter)”.
* **Textos de progresso do sistema:** Corrigidos os rótulos que ainda misturavam inglês com o idioma selecionado, incluindo Ajuda do ATOK e tradução de textos XML.
* **Textos localizados:** Corrigidos acentos nas mensagens de download mais recente do GitHub; a conclusão do download informa o nome do arquivo em vez do tamanho em bytes.
* **Limpeza das pastas de entrada:** Fontes baixadas são removidas depois da tradução ou do cancelamento. Arquivos locais fornecidos como fallback e resultados em `output` são preservados.
* **Documentação:** README em português e inglês, diretrizes AGENTS e os manuais em `_Docs/` (`MANUAL_PSBBN_TRANSLATOR.md`, `MANUAL_PSBBN_TRANSLATOR_PTBR.md` e `SCRIPT_LINE_FITTING_ALGORITHM.md`) foram atualizados com as novas regras da v1.3.0 (fonte `Language Packs`, cancelamento com `Esc`, progresso em `KB`/`KB/s`, limpeza automática de `input/`, termos protegidos e remoção de contagens fixas).
* **Imagem do repositório:** A imagem de destaque `assets/preview.png` foi atualizada no GitHub sem publicar um release.
* **Launcher para Windows:** Conferidos os textos do Launcher 1.3.2 com as traduções existentes; não foi necessária alteração nos dados de idioma.
* **Unificação da fonte inglesa (`System PSBBN`):** As rotinas de download, extração e verificação da pasta `eng/` foram incorporadas diretamente em `PSBBN-Translator.ps1` e `System PSBBN/Translate-System-PSBBN.ps1`, removendo o script auxiliar avulso `Get-PSBBNEnglishSource.ps1`.
* **Nomes das ferramentas e crédito no cabeçalho:** Os nomes das seis ferramentas no menu principal e nos banners internos permanecem em inglês e em formato limpo em todos os 40 idiomas (`Changelog Main`, `Changelog Patch`, `Readme`, `Script PSBBN`, `System PSBBN` e `Launcher for Windows`). O crédito `[ By Emerson Teles ]` é exibido exclusivamente no cabeçalho principal da suíte.
* **Padronização visual de barras e tamanhos:** Em todas as barras de progresso (download e tradução), a porcentagem agora fica à direita da barra (`[█████] 100%` / `( 100,0% )`). O tamanho do arquivo (`KB`/`MB`) passa a aparecer ao lado do nome/caminho do arquivo (`Fonte`, `Destino` e conclusão de download), e foram removidos prefixos duplicados nas etapas (ex.: `[3/3] [OK]`).
* **Padronização da documentação e invariantes:** Corrigida a codificação UTF-8 BOM dos arquivos `AGENTS` e `README`, removidas menções fixas à contagem de linhas/strings e adicionados `Ember`, `RetroAchievements` e `RiptOPL` à tabela oficial de termos protegidos.
* **Etapas visuais e idioma dos avisos:** Adicionada a função `Write-StepHeader` com separadores visuais e numeração limpa em 3 etapas (`[1/3]` download, `[2/3]` tradução e `[3/3]` geração do arquivo) nos módulos individuais e 5 etapas no `System PSBBN`, removendo prefixos duplicados (`[1/2] [i]`). Corrigida a detecção de idioma via `Get-ActiveUILangCode` para que os avisos de `Esc` e exclusão automática sigam o idioma do sistema ou da UI desde a abertura do programa.
* **Precisão do motor de tradução nos 40 idiomas:** Fixado o idioma de origem em inglês (`sl=en` em vez de `sl=auto`) nas chamadas de tradução para eliminar detecções erradas em termos curtos de menu, priorizado o endpoint JSON moderno (`gtx`) antes do fallback HTML (`/m`) em todos os módulos e ampliada a blindagem de tokens após varredura no repositório oficial do CosmicScale (`RiptOPL`, `Definitive Frankenstein PS2 Loader`, `ATA BDM Assault Driver`, `Neutrino`, `POPStarter`, `POPSLoader`, `MMCE`, `MX4SIO`, `xeRAbora`, `PS1VmodeNeg`, `PS1VModeNeg`, `wLaunchELF`, `wLaunchELF_R3Z`, `wLaunchELF-R3Z`, `LaunchELF`, `R3CONFIGURATOR`, `MemCard Pro`, `MemCard Pro 2`, `Retro GEM`, `OPL Manager`, `FreeHDBoot`, `FreeMcBoot`, `HDL Dump`, `PFS Shell`, `PFS Fuse`, `MechaPwn`, `SD2PSX`, `NHDDL`, `PS2BBL`, `PS2RD`, `OSDSYS`, `DNAS`, `NetMD`, `Ember`, `RetroAchievements`, `backend`/`back-end` e `frontend`/`front-end`). Em Português, adicionadas regras regionais e de fluidez em todos os scripts: preservação de `Memory Card` / `Memory Cards` e `Memory Card Virtual` / `Memory Cards Virtuais` no Português do Brasil (`pt`) e uso de `cartão de memória` / `cartões de memória` e `Cartão de Memória Virtual` / `Cartões de Memória Virtuais` no Português de Portugal (`pt-pt`), adaptação contextual de `Browser` para `Rotina de pesquisa` no contexto de sistema/`Coleção de Jogos` apenas em `pt`/`pt-pt`, correção de artigos, concordância e espaçamento (`Integração com o RetroAchievements`, `o ATA BDM Assault Driver`, `a inicialização`, `.vcd`, `substitui o OPL,`, `substitui o POPS e o POPStarter`, `em relação ao POPStarter`, `do POPS para o Ember`, `Jogos de PS1`/`Jogos de PS2`) e substituição de traduções literais (`Voltar-end` → `backend`, `para lançar jogos` → `para iniciar jogos`).
* **Opção `[7]` — Traduzir Todas as Ferramentas em lote:** Adicionada a sétima opção no menu principal (localizada em todos os 40 idiomas), permitindo escolher um ou mais idiomas uma única vez e executar automaticamente todas as 6 ferramentas em sequência, gravando cada resultado em sua respectiva pasta `output/`.
* **Interface final polida e consistente:** Etapas `[1/3]`–`[3/3]` e `[1/5]`–`[5/5]` (incluindo o `System PSBBN`) padronizadas em azul ciano com separadores uniformes, barras de progresso e percentuais inteiros em branco (`100%`), linha de conclusão unificada em verde (`[OK] Traduzido: [ X / Y ] <arquivo> (<tamanho>)`), etapa final unificando arquivo gerado e confirmação de conclusão sem caixas duplicadas, prompts dedicados `"Escolha uma ou mais opções de idiomas e aperte ENTER"` e `"Escolha uma opção de idioma da interface e aperte ENTER"` (sem `(00, 01 - 40, B)`) localizados nos 40 idiomas, etiqueta verde com número e código abreviado do idioma nos banners das ferramentas (ex.: `[ 27-PT-BR ]`), avisos de `Esc` e exclusão delimitados por linhas tracejadas cinza e ocultados ao concluir, remoção das linhas `Fonte:`/`Destino:`, divisórias tracejadas cinza na seleção de idiomas, na troca de idioma da interface e na navegação inferior com `[Esc]` em vermelho, inversão de cores no menu principal (aviso superior em amarelo claro; título principal com `[ By Emerson Teles ]` em verde e títulos `[1]`–`[7]` em amarelo escuro) acompanhado da linha *"Ferramenta para traduzir o PSBBN Definitive Project de CosmicScale."* nos 40 idiomas, ajustes específicos no `Launcher for Windows` (prefixo `DICA:` em maiúsculas nos 40 idiomas, etapa `[2/3]` exibindo os números dos idiomas selecionados na ordem e `[3/3]` com todas as linhas `[OK]` alinhadas sem linha duplicada na etapa 2) e limpeza automática de arquivos baixados e traduções incompletas tanto ao cancelar com `Esc` quanto ao fechar a janela no `X`.
* **Preservação de maiúsculas e proteção no `Script PSBBN`:** O módulo `Script PSBBN` agora utiliza `Protect-TermsBeforeTranslation` (protegendo `APA-Jail` e demais termos técnicos) e preserva a inicial maiúscula quando a string original em inglês começa com letra maiúscula.
* **Versão da suíte:** Os títulos da suíte e do módulo System PSBBN passam a exibir V1.3.

---

## [v1.2.0] — 28/11/2026

* **Proteção de Termos (Feedback do CosmicScale):** Adicionada proteção específica para impedir a tradução dos termos `Ember` (`XYZ_EMBER_XYZ`) e `RetroAchievements` (`XYZ_RETRO_ACHIEVEMENTS_XYZ`) em todos os idiomas no script principal (`PSBBN-Translator.ps1`) e no módulo `Readme`.
* **Pacote Portátil:** Publicado o release portátil `PSBBN-Translator-v1.2-Portable.zip` contendo exclusivamente os scripts da suíte.

---

## [v1.1.0] — 28/09/2026

* **Proteção dos Botões Físicos do Controle PlayStation (START e SELECT):**
  * Implementada diferenciação inteligente entre botões físicos de hardware e termos em linguagem natural em todos os 40 idiomas.
  * Botões em caixa alta (START, SELECT) e combinações de botões (SELECT + START + L1, L1 + ... + START) permanecem estritamente em inglês conforme gravados nos controles originais da Sony.
  * Frases e verbos em linguagem natural (To start a graphical interface..., Select which titles appear..., Start menu, Start Mode) continuam sendo traduzidos com total naturalidade e fluidez linguística.
  * Adicionadas varreduras de segurança pós-tradução para evitar que expressões como botón START ou combinações de controle sejam traduzidas indevidamente para INICIO ou SELECCIONAR.

* **Imunidade Absoluta ao Nome do Desenvolvedor (CosmicScale):**
  * O nome do desenvolvedor e engenheiro reverso upstream **CosmicScale** (ou **Cosmic Scale**) foi blindado em todos os 6 submódulos e na suíte mestre, impedindo qualquer tradução literal inadequada (ex.: *"Escala Cósmica"*, *"Kosmische Skala"*, *"Échelle Cosmique"*).

* **Preservação Literal de Código Inline (XYZICODE):**
  * O código inline com crases (`list-builder.py`) agora é armazenado diretamente em memória durante a tokenização Markdown, sem o uso de tags HTML.
  * Elimina a tradução errônea de tags para `<código>` pelo Google Tradutor e impede a capitalização ou alteração indesejada de nomes de arquivos e comandos.

* **Correção de Linhas Espaçadoras de HTML Puro:**
  * Linhas contendo exclusivamente elementos HTML (como `<p></p>`, `<div></div>` ou tags de layout) agora são detectadas e preservadas integralmente antes do envio ao motor de tradução.
  * Corrigida a expressão regular de restauração que causava ganância de caracteres (`\D*`), prevenindo o surgimento de anomalias como `<p>1_XYZ`.

* **Atualização da Identidade Visual e Versão da Suíte (v1.1.0 / V1.1):**
  * Versão da suíte atualizada para **v1.1.0** (V1.1 no executável batch e nos títulos de console de todos os 40 idiomas).
  * Atualização completa das diretrizes para agentes autônomos (`AGENTS.md` e `AGENTS-PT-BR.md`) com a inclusão formal da Invariante 19.

---

## [v1.0.0] — 25/09/2026

* **Lançamento Oficial:** Lançamento público da Suíte de Tradução Multilíngue do PSBBN com suporte a 40 idiomas e 6 módulos integrados.
* **Injeção de Permissões POSIX:** Injeção binária direta de permissões POSIX 0755 no pacote `bnupdate.tar.gz` diretamente no ambiente Windows.
* **Normalização XML:** Normalização universal de aspas em atributos XML com imunidade a apóstrofos e elisões em idiomas românicos.
