# Reseller scraper — plano de descoberta

## Objetivo
Projetar do zero uma automação autorizada para o painel privado https://panel-web.resell.media, usando a interface web porque não há API disponível. Priorizar busca rápida e precisa por Account/login; nome e sobrenome como alternativa com confirmação inequívoca antes de qualquer ação.

## Observações verificadas (somente leitura)
- Portal já estava autenticado; rota observada: #/account/list, título Account list.
- Filtros visíveis: Account, Buyer name (Fuzzy query), Buyer phone Nº, Buyer email, datas, In use e Expired; botão Search.
- A tabela tem coluna Account, expiração, status e Operate; paginação observada (quantidade pode variar).
- Menu de ações por linha contém Renew service, Disable, Password reset, Change password e Edit.
- NÃO foi acionado Renew nem Edit; não foi inspecionado conteúdo de contas/clientes.

## Limites de segurança
- Não usar conta de cliente real para testar ações que alteram dados.
- Não registrar senhas, tokens, códigos MFA, dados de clientes nem screenshots sem redação.
- MFA/CAPTCHA deve pausar para operador; sem bypass.
- Preferir fluxo visível da UI e seletores semânticos; não depender de coordenadas ou delays fixos.

## Desconhecido / precisa de teste autorizado
- O que a UI faz após clicar Renew service: confirmação, campos, sucesso/erro e alteração da data/validade.
- Tela/formulário Edit, recadastro/relogin, expiração e renovação de sessão.
- Comportamento exato da busca Account (match exato/parcial, case, paginação, vazio e duplicados).
- Navegador/versão, headless vs headed, viewport e comportamento no Docker.
- Se há conta de teste e quais operações são permitidas nessa conta.

## Arquitetura candidata — proposta (a validar)

### Separação de responsabilidades
- **Orquestrador de caso de uso:** recebe uma solicitação autorizada, aplica as precondições e conduz uma máquina de estados explícita (autenticar → buscar → identificar → preparar → confirmar → executar uma vez → reconciliar → registrar). Não contém seletores nem lógica específica do DOM.
- **Adaptador Playwright/UI:** encapsula locators semânticos, navegação e leituras do painel. Expõe operações de alto nível (buscar, ler resumo da conta, acionar Renew uma vez), sem coordenadas nem sleeps fixos. Mudanças de tela ficam localizadas aqui.
- **Política de domínio:** valida que há uma conta-alvo única, que a ação é permitida e que a solicitação não foi processada. Falha fechada diante de ambiguidade.
- **Portas de autenticação, auditoria e estado de operação:** implementações substituíveis para segredos/sessão, registro durável de tentativas e eventos. Nenhum segredo ou dado de cliente atravessa para logs.

### Execução e navegador
- Executar em imagem Docker oficial do Playwright, fixando conjuntamente versão do pacote Playwright e Chromium compatível; preferir também fixar o digest da imagem. Atualizações são deliberadas e passam pela mesma prova de regressão antes de promoção.
- Definir viewport explícito e idêntico entre execução headed e headless, além de locale/timezone e demais parâmetros que afetem a UI. O tamanho concreto deve ser escolhido após validar a tela em conta de teste; não há dimensão comprovada ainda.
- Usar headed para descoberta, diagnóstico e fluxos que precisem de intervenção. Headless só após comprovar equivalência funcional em conta de teste; não trocar modo automaticamente como tentativa de contornar falhas. Manter o mesmo container, browser, viewport e locators nos dois modos.
- Esperar por estados observáveis (resposta/lista, locator visível, mudança de estado), com timeout finito. Retry automático somente em leituras idempotentes; registrar falhas de rede/layout e parar em estado desconhecido.

### Identificação e ação
- Buscar primeiro pelo campo Account. Validar a linha retornada comparando o identificador da conta com o alvo; não presumir que a busca seja exata, case-insensitive ou sem paginação até testar.
- Fallback por Buyer name apenas quando Account não estiver disponível/não localizar e a política permitir. Nome fuzzy é candidato, não identidade: exigir confirmação inequívoca por atributos permitidos e exatamente um resultado; zero, duplicidade ou divergência encerra sem ação.
- Antes de Renew, reler a conta e registrar uma pré-condição mínima (Account e estado/expiração necessários), apresentar a conta identificada para confirmação operacional e gravar um registro durável de intenção/tentativa. Não acionar Renew em lote nem em alvo ambíguo.
- Tratar Renew como **não idempotente**. Para cada solicitação/conta, permitir no máximo um clique de execução; persistir o início antes do clique e bloquear reenvio/replay, inclusive após reinício do container. Não usar retry de clique.
- Se o resultado do clique for incerto (timeout, desconexão ou resposta não conclusiva), não clicar novamente. Reabrir/consultar a conta pela UI e comparar com a pré-condição para determinar se houve mudança. Se a reconciliação não provar claramente sucesso ou não execução, marcar como estado incerto (uncertain), bloquear novas tentativas e pedir revisão humana. Mesmo se a UI aparentar falha, não repetir sem reconciliação e autorização explícita.
- Após resultado conclusivo, registrar estado observado antes/depois e encerrar a solicitação. Um novo Renew exige nova solicitação autorizada e revisão do registro anterior; nunca é continuação automática de retry.

### Autenticação e segredos
- Não automatizar login para contornar MFA/CAPTCHA. Sessão expirada, MFA ou desafio interativo pausa o fluxo e solicita operador em execução headed; retomar apenas após autenticação legítima e validar que a sessão e o alvo continuam corretos.
- Não copiar o perfil local do portal para o container. Preferir sessão efêmera; se persistência de storageState for necessária e permitida, restringir a um volume/secret store protegido, com acesso mínimo, retenção curta, rotação/invalidação e sem inclusão em imagem, repositório, artefatos ou backups não protegidos.
- Fornecer credenciais por secret manager ou Docker secrets montados com permissões mínimas; não colocar segredos em argumentos, imagem, logs, variáveis expostas em diagnóstico, screenshots ou traces. Nunca registrar senhas, cookies, tokens, códigos MFA ou conteúdo de clientes.

### Observabilidade e segurança operacional
- Eventos estruturados de auditoria com ID da solicitação, etapa, timestamp, modo de browser, resultado, classe de erro e identificador minimizado/pseudônimo; evitar nome, email, telefone e payloads da página.
- Métricas de sucesso/falha/ambiguidade/estado incerto, duração e versão do container/browser. Traces, screenshots e snapshots ficam desativados por padrão; se imprescindíveis para diagnóstico autorizado, aplicar redação, controle de acesso e retenção curta. Não registrar DOM completo nem conteúdo de cliente.
- Limitar concorrência a uma ação por vez até a validação; interromper em seletor inesperado, resultado ambíguo, sessão inválida ou discrepância na reconciliação. Manter um botão/procedimento de parada operacional.

## Fatos verificados na descoberta
- A nota de descoberta registra o portal autenticado na rota #/account/list, título Account list, filtros Account e Buyer name (Fuzzy query), tabela com Account/expiração/status/Operate, paginação e menu com Renew service, Disable, Password reset, Change password e Edit.
- Renew e Edit não foram acionados; não houve inspeção de conteúdo de contas/clientes. Portanto, nenhum fluxo de escrita, seletor interno, resultado de ação ou comportamento de sessão foi comprovado.

## Hipóteses de arquitetura (não verificadas)
- O Playwright/Chromium fixado e o viewport estável devem reduzir variação ambiental, mas não há prova de compatibilidade do painel em Docker nem de equivalência headed/headless.
- A lista pode permitir localizar e reconciliar uma mudança após Renew, mas quais campos mudam e quando ficam consistentes são desconhecidos.
- Estado de sessão persistente pode ser útil operacionalmente, mas sua viabilidade, política de segurança e necessidade ainda não foram estabelecidas; sessão efêmera com intervenção do operador é a opção inicial mais segura.
- A UI pode expor locators acessíveis/estáveis; isso precisa ser inspecionado antes de escolher contratos do adaptador.

## Decisões que dependem de teste autorizado em conta de teste
1. Comportamento de busca Account: exatidão/parcialidade, maiúsculas, vazio, paginação e duplicados; quais atributos permitem confirmar identidade. Testar leitura apenas primeiro.
2. Se e como Buyer name fuzzy pode ser usado com segurança como fallback; quais sinais adicionais distinguem homônimos e se há resultado único.
3. Fluxo de Renew: confirmação, campos, mensagens de sucesso/erro, alteração observável e latência; obter pré/pós-condições com uma execução controlada autorizada. Não repetir para confirmar.
4. Sessão: duração, expiração, retomada após login/MFA, política sobre storageState e necessidade de intervenção headed. MFA/CAPTCHA sempre fica com operador.
5. Compatibilidade de imagem/versões, viewport e locale; equivalência headed/headless, estabilidade de locators e necessidades de dependências no Docker.
6. Limites operacionais: permissões da conta de teste, aprovação humana, concorrência, retenção de auditoria e procedimento de recuperação. Não testar escrita em conta real.

## Próximos passos
1. Mapear busca Account com identificadores de teste (sem ações de escrita).
2. Inspecionar Edit somente em conta de teste ou com dados mascarados, se ainda autorizado e necessário.
3. Só testar Renew após autorização explícita e definição da conta de teste; capturar pré/pós-condições com uma única execução, sem retry, e validar reconciliação.
4. Fechar matriz de falhas: sessão expirada, carregamento lento, busca sem/com múltiplos resultados, ação incerta, mudança de layout e falha de rede.
5. Validar Docker, viewport e modos headed/headless em prova de conceito antes de implementar automação de escrita.

## QA — matriz de testes e falhas (planejamento; painel não acessado)

### Testes que podem ser feitos agora — somente leitura
| Caso | Preparação/variação | Resultado esperado e falha segura |
|---|---|---|
| Login / sessão expirada | Observar acesso já autenticado e tela de sessão encerrada em fluxo autorizado, sem capturar credenciais. | Detectar login necessário e pausar; não tentar MFA/CAPTCHA, não reutilizar perfil local nem seguir para busca/ação sem sessão válida. |
| Lentidão | Atrasar resposta/carregamento da lista ou busca em ambiente de teste controlado. | Esperar estado/elemento com timeout limitado; indicar timeout e parar. Retry apenas para leitura idempotente, limitado e observável; nunca usar delay fixo como sinal de sucesso. |
| Erro de busca | Simular/observar erro explícito, resposta inválida ou falha de carregamento. | Diferenciar erro de resultado vazio; não interpretar erro como zero resultados nem prosseguir. Registrar etapa e erro sem dados sensíveis. |
| Zero resultados | Consultar identificador de teste inexistente. | Mostrar zero resultados; nenhuma linha/ação selecionada e nenhuma operação habilitada. |
| Múltiplos resultados | Usar busca autorizada que retorne mais de uma linha. | Parar sem escolher automaticamente. Exigir identificador inequívoco; nunca selecionar a primeira linha. |
| Account exato vs. nome aproximado | Comparar Account exato com filtro Buyer name (Fuzzy query), incluindo homônimos/termos parecidos apenas com dados de teste. | Account precisa corresponder exatamente ao identificador normalizado conforme regra aprovada. Nome aproximado é apenas fallback de descoberta e requer confirmação inequívoca de unicidade; divergência ou ambiguidade bloqueia ações. |
| Paginação | Resultado de leitura com mais de uma página; verificar navegação, contagem e limites. | Considerar todas as páginas relevantes antes de declarar unicidade; preservar critério/filtro e não confundir duplicatas entre páginas. Falha de página interrompe a conclusão. |
| UI alterada | Verificar seletor semântico/rotulagem, tabela, menu e estados esperados; simular alteração em fixture, se disponível. | Falhar fechado se elemento/estrutura/identidade de linha não corresponder; não clicar por coordenada, seletor frágil ou texto aproximado. Solicitar revisão humana. |
| Falha de rede em leitura | Interromper/atrasar rede durante carregamento ou busca. | Exibir falha, não produzir conclusão de busca válida; retry limitado somente à leitura idempotente. Sem ação enquanto estado não for conhecido. |

### Exigem conta de teste autorizada — nenhuma conta real
| Caso | Preparação/variação | Resultado esperado e falha segura |
|---|---|---|
| Renew com confirmação | Conta de teste descartável/autorizada, pré-condições e validade inicial registradas sem dados pessoais. Inspecionar fluxo e confirmar somente com autorização explícita. | Verificar confirmação, alvo Account e pré/pós-condições. Uma única confirmação explícita; registrar resultado minimizado. Cancelar deve deixar estado inalterado. |
| Renew com timeout | Provocar timeout após envio/confirmar em ambiente controlado. | Marcar resultado como incerto; não reenviar nem clicar novamente. Reconciliar por leitura independente/manual e exigir decisão do operador antes de qualquer nova ação. |
| Renew com resultado ambíguo | Sucesso sem mensagem conclusiva, estado divergente ou informação insuficiente. | Tratar como incerto, bloquear novas tentativas e escalar para verificação humana; jamais inferir sucesso/falha pela ausência de erro. |
| Cliques duplicados | Testar duplo clique, repetição de evento ou reentrada do fluxo na conta de teste. | Bloqueio de clique enquanto operação está em curso e guarda de execução única. Não iniciar segunda renovação; após estado incerto, apenas reconciliação de leitura. |
| Falha de rede durante Renew | Interromper conexão antes/depois do envio, apenas na conta de teste, cobrindo ambos os pontos. | Antes do envio comprovado: falha controlada. Depois do envio ou sem saber: resultado incerto, sem retry da ação. Reconciliar estado antes de decisão manual. |

### Critérios de segurança e aceitação
- Renew só pode ser testado em conta de teste explicitamente autorizada; nunca em conta de cliente real. Sem conta/escopo confirmado, não executar escrita.
- Modo padrão de descoberta é somente leitura. Conta selecionada precisa coincidir exatamente com Account esperado; zero, múltiplos, correspondência aproximada, mudança de UI ou dados inconsistentes bloqueiam qualquer ação.
- Renovação exige confirmação humana explícita após validação visível do Account e do resumo da ação. Um único envio por intenção; desabilitar/rejeitar cliques repetidos.
- Após timeout, falha de rede depois do envio ou qualquer resultado ambíguo, estado é INCERTO: não fazer tentativa automática, retry, refresh que reenvie, nem deduzir resultado. Somente reconciliação por leitura e decisão humana autorizada.
- Sessão ausente/expirada, MFA/CAPTCHA, erro de busca, página incompleta, timeout ou seletor inesperado devem pausar em fail-closed, sem ação de escrita.
- Aceitação: cada caso tem resultado observável e auditável; testes de leitura não alteram dados; testes de Renew mostram exatamente uma alteração autorizada na conta de teste ou nenhuma alteração ao cancelar/falhar antes do envio; todo resultado pós-envio incerto bloqueia repetição.
- Logs mínimos: etapa, horário, estado e identificador mascarado/minimizado. Nunca registrar senha, token, MFA, dados pessoais ou screenshot sem redação.

## Inspeção somente leitura do portal — 2026-11-22
### Estrutura observada
- Portal Reseller System, rota #/account/list, título Account list - ResellerSystem, viewport 1400×900; sessão já autenticada.
- Navegação superior com Sales Management e aba Account list (Basic Plan).
- Formulário de filtros em duas colunas: Account, Buyer name, Buyer phone Nº, Buyer email; In use e Expired (comboboxes); intervalos de Creation time, Account expiration date e Time of the first login; botões Reset e Search.
- Abaixo há controles de tabela (incluindo Batch remove e Create accounts in bulk) e tabela com 13 colunas conforme o colSpan do placeholder. Não foram lidos títulos/células que pudessem conter dados de clientes nem conteúdo de linhas.

### Seletores semânticos candidatos
- Campo Account: localizar pelo rótulo acessível Account (candidato Playwright getByLabel com o nome Account); snapshot mostrou input de texto com placeholder Please enter. Associação formal label/input não foi verificada.
- Busca: botão por role button e nome Search.
- Campos alternativos: rótulos visíveis Buyer name, Buyer phone Nº e Buyer email; placeholders observados Fuzzy query. A relação acessível label/campo ainda precisa ser validada sem consultar valores reais.
- Status: dois comboboxes de busca próximos aos rótulos In use e Expired; snapshot não lhes atribuiu nomes acessíveis. Não presumir seletor por label até verificar a associação.
- Tabela: usar role/table e cabeçalhos semânticos se expostos; não usar seletores por posição/índice para identificar contas ou ações.

### Busca Account com sentinela
- Preenchido exclusivamente __AUTOMATION_NONEXISTENT_2026__ no campo Account e acionado Search; URL/rota permaneceu igual e o campo manteve o sentinela.
- Resultado observado: placeholder vazio da tabela (ant-table-placeholder, uma célula abrangendo 13 colunas); nenhuma linha de conta nem controle de ação apareceu na árvore acessível. Nenhum indicador de carregamento visível (aria-busy, role progressbar ou spinner Ant Design) no momento da inspeção.
- A checagem estrutural contou somente a linha técnica de medição e a linha placeholder; não examinou conteúdo de célula nem valores de cliente. Nenhum HTML, screenshot ou dado pessoal foi salvo.

### Incertezas / limites
- Confirmado apenas o resultado para o sentinela e o estado vazio observado; não foi testado nenhum identificador real.
- Não determinado se Account usa correspondência exata/parcial, sensibilidade a maiúsculas, debounce, submissão por Enter, paginação ou como o estado vazio é anunciado por acessibilidade.
- A ausência de spinner foi observada após a busca, não em todos os instantes de carregamento. Associação label/input e nomes acessíveis dos comboboxes seguem por validar.
- Nenhuma ação de linha ou escrita foi acionada durante esta inspeção inicial somente leitura.

## Fluxo de renovação — tentativa em andamento
- O menu Renew service abriu um modal de revisão. Valores observados: Basic Plan, Monthly points, duração 1Month, total 1.00 point. Aviso: os dias podem levar até 5 minutos para entrar em vigor.
- Foi clicado uma única vez o botão Confirm do modal de configuração. Nenhum botão OK de uma confirmação final foi clicado. Após clicar Confirm no formulário, o painel abriu uma confirmação flutuante com o texto Please confirm whether to renew this account e botões Cancel e OK. O OK final não foi clicado; não há renovação definitiva confirmada.
- Esclarecimento do usuário: Point type normalmente é Monthly Points; a duração costuma ser 1Month, mas também há opções de 3 e 6 meses conforme o combinado para cada cliente. O prazo final precisa ser confirmado para a conta antes do OK.
- Segundo o usuário, Days Remaining só reflete a renovação após atualizar a página ou refazer a busca; a verificação deve usar esse refresh de leitura após a confirmação final.
- Fluxo reexecutado a pedido do usuário: busca exata do Account, Renew service, Confirm no formulário; a confirmação flutuante Please confirm whether to renew this account com Cancel/OK apareceu novamente. O OK permaneceu sem ser clicado.
- Próximo passo: não clicar em OK até confirmar o prazo específico da conta. Não registrar identificador nem dados do cliente nesta nota.

## Teste de navegador e Docker — próximo passo
- Google Chrome real foi aberto em https://panel-web.resell.media; tela de login está visível com CAPTCHA. Nenhuma credencial/código foi digitado e nenhum login foi tentado. O usuário fará login e eventual 2FA manualmente; ao entrar, a sessão anterior pode cair conforme o comportamento informado.
- Comparação Chrome ainda pendente. Depois do login, primeiro validar busca/leitura e estabilidade da UI; qualquer renovação exige confirmar o prazo e passar pelo OK final, sem retry. CAPTCHA/MFA permanece manual; não usar serviço de resolução nem bypass.
- Recomendação candidata para Docker: Playwright com Chromium da versão compatível e fixada junto ao pacote Playwright/imagem Docker (idealmente digest fixo), usar o mesmo Chromium em headed para diagnóstico e headless somente após validar paridade. Não usar latest. Se o painel demonstrar diferença específica do Chrome, avaliar Chrome for Testing/Chrome com versão fixada.
- A página na sessão anterior reportou user-agent Safari, mas isso sozinho não comprova o engine/browser binário; a comparação precisa ser feita entre a sessão real Safari e o Google Chrome aberto agora.

## Implementação do POC
- Issue GitHub #9 criada no repositório reybraztech-scraper: feat: criar POC Docker isolado de Playwright Chromium para painel Reseller.
- O projeto de scraper existente e o app principal têm alterações locais não commitadas; preservá-las. O POC será isolado em branch/worktree próprio, sem modificar os arquivos existentes de login/renew nem o backend/frontend.
- O scraper legado aponta para StarHome e contém caminhos de solver/stealth; não transportar esses fluxos para panel-web.resell.media. POC inicia com fixture local, somente busca Account, sem acesso de rede ao painel, dados reais, segredos, MFA/CAPTCHA automáticos ou operações de escrita.
- Docker Desktop está disponível em linux/arm64. Versão candidata descoberta: Playwright 1.65.1 e imagem oficial mcr.microsoft.com/playwright:v1.65.1-noble; índice multi-arquitetura digest sha256:1507cbfc550a63a6b7396791ca4f00df17beb56342d2447b3f106c306f525579. Fixar pacote, imagem e digest, e verificar Chromium no build/smoke test.
- Acceptance gates: fixture local determinística, testes de estados 0/1/múltiplos/erro/timeout/paginação, bloqueio de rede externa, ausência de ações de escrita, logs sem sentinel/PII, smoke do browser em Docker; nada de leitura do painel real no POC inicial.

### Resultado do POC — primeira etapa concluída
- Implementado em poc-reseller-playwright na branch feat/reseller-playwright-docker-poc, vinculada à Issue #9. Commit 59e37e5 enviado; PR #10 aberto para master: https://github.com/ReyvisonBraz/reybraztech-scraper/pull/10. Worktree isolada; alterações locais anteriores nos dois checkouts permanecem intactas.
- Versões verificadas no container: Node 26.13.1, Playwright 1.65.1 e Chromium 159.0.8154.6; imagem oficial Playwright 1.65.1-noble pinada pelo digest multi-arquitetura sha256:1507cbfc550a63a6b7396791ca4f00df17beb56342d2447b3f106c306f525579. Docker Desktop em linux/arm64 executou o POC.
- POC local/offline, usuário pwuser, fixture somente em 127.0.0.1, guard exige POC_DOCKER_RUNTIME e ausência de interfaces externas, comandos documentados com --network=none; .dockerignore raiz exclui o POC do build legado. Nenhuma integração com painel real, DB, Telegram, sessão ou ações de escrita.
- Testes finais: Docker build do POC passou; 19 testes Playwright passaram com rede desligada; 6 repetições dos cenários de timeout passaram; execução sem --network=none foi bloqueada antes dos testes. Build legado do scraper também passou; npm reportou 18 advisories no lockfile legado, não alterados nesta Issue.
- A revisão Sentinel apontou uma lacuna de cobertura para pager hidden+enabled e visible+disabled; adicionei ambos os testes. O código já falhava fechado e a suíte final cobre as duas combinações.
- O timeout de página posterior mantém a quantidade parcial lida mas continua status timeout; precisa de reconciliação antes de qualquer próxima etapa. Logger é obrigatório e dados de Account não entram no evento estruturado.

### Próxima etapa ainda pendente
- O POC validou apenas a fixture local; ainda não testou autenticação ou busca no painel dentro do Docker. A janela do Google Chrome real segue sem login manual. Próximo trabalho deve ser uma etapa separada para browser headed acessível ao operador (ex.: tela remota controlada), CAPTCHA/MFA manual e primeiro somente leitura. Nenhuma renovação foi confirmada nesta sessão.

## Etapa 2 — sessão headed em Docker
- Issue GitHub #12 criada; branch feat/reseller-operator-docker-session é separada da Issue #9/PR #10.
- Variante operator-ui criada a partir da mesma imagem Playwright/Chromium fixada, com Xvfb + x11vnc + noVNC/websockify; noVNC usa segredo VNC temporário, porta publicada somente em 127.0.0.1, container pwuser, perfil efêmero e seccomp oficial versionado. POC offline permanece separado.
- Smoke local do viewer passou: Chromium headed do container ficou visível no portal Maestri em Docker Operator Viewer, mostrando apenas uma fixture local. Nenhum painel foi acessado no smoke.
- Histórico: antes da VPN, host e Docker retornavam DNS ENOTFOUND para panel-web.resell.media. Depois da VPN, o domínio resolveu no Mac e no container.
- Sessão headed retomada com login manual do operador. A busca por Account retornou uma única correspondência exata com Buyer name esperado. O runner tentou abrir Renew service, mas o locator da ação more não abriu o menu (estado reportado renew_menu_item_missing); então o menu foi aberto manualmente no viewer Docker.
- No formulário de Renew foram observados Basic Plan, Monthly points, 1Month, 1.00 point e o aviso de até 5 minutos para aplicar. O botão Confirm do formulário foi acionado uma vez; apareceu Please confirm whether to renew this account com Cancel/OK. O OK final NÃO foi clicado; nenhuma renovação definitiva foi feita.
- Estado atual a verificar: viewer Docker ficou na confirmação final. Não clicar em OK. Antes de repetir, corrigir locator da ação more e testar para não depender de coordenada; manter conta/Buyer name exatos e parar antes do OK.