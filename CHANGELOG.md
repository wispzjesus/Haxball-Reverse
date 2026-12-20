# Haxball Reverse · histórico de versões

## 1.6.0 — Public Release | 19/12/2026

Preparação para distribuição controlada. O nome da versão identifica a etapa do projeto. A publicação do executável continua pendente.

- **Duas edições.** O seletor oferece Haxball Reverse e Haxball Reverse Security Version. O acesso exige licença. Vincular o Discord é opcional. A tela de entrada informa como solicitar uma chave.
- **Sessões simultâneas.** Abra outra sessão com Ctrl+T, alterne com Ctrl+Tab e feche a selecionada com Ctrl+W. O botão numerado oferece os mesmos comandos. É possível manter até seis janelas do cliente oficial. A janela em segundo plano fica oculta e sem áudio. Cada sala mantém suas regras de inatividade.
- **Futsal x3.** Administradores podem aplicar o estádio de Bazinga diretamente nas configurações, quando o jogo permite trocar o mapa.
- **Interface.** O menu e a lista de salas recebem avisos ocasionais com botão de fechar. O login tem seus próprios avisos. Eles ficam fora das partidas.
- **Inicialização.** Correção para a janela da Security Version que podia iniciar oculta. O assistente orienta a configuração de rede quando faltam requisitos.
- **Distribuição.** O launcher passa a informar a versão instalada e a disponibilidade de atualizações. A edição portátil preserva a versão anterior durante a troca.
- **Limpeza.** Saíram o painel Reverse de partida, a prática privada, o laboratório, Ball Prediction, Ball Tracers, AI Shot Bot, macros, FakePing, OpMode experimental e os controles exclusivos desses recursos. Para treinar, abra outra sessão e crie uma sala oficial.
- **Continuidade visual.** Permanecem os modelos e acessórios locais, as animações de avatar, as comemorações, os temas, o compositor compartilhado e as rotinas Rust/WebAssembly de áudio e gráficos. Não há uma nova medição comparável de desempenho para esta edição.

## Como ler os resultados

O histórico segue as versões arquivadas, das mais recentes às mais antigas. Quando faltou uma nota de lançamento, usamos os registros de validação disponíveis. Uma função de laboratório identificada abaixo pertence àquela versão histórica.

Os testes usaram cenários diferentes. **Desenhos/s** conta chamadas de desenho do jogo. O monitor pode apresentar bem menos quadros. **p99** é o intervalo abaixo do qual ficaram 99% das amostras. Um p99 menor indica menos esperas longas nessa série. Os resultados locais não garantem o mesmo comportamento em salas pela internet.

## 1.5 · Composição gráfica e ciclo experimental

### 1.5.8 — AI Shot Bot | 19/12/2026

- Os dois destinos de chute passaram a ter alvos e atalhos independentes. A mira passou a considerar as traves e a orientação do campo, com ajuste manual para mapas diferentes.
- O experimento reuniu aproximação, contato e finalização. Esc passou a interromper a execução. Os testes locais não estabelecem precisão universal em partidas.

### 1.5.7 — Macros de partida | 19/12/2026

- O painel RV recebeu ações experimentais de passe, finalização, finta, corrida e defesa. O recurso, antes restrito ao treino, passou a estar disponível em partida.
- A geometria do estádio passou a orientar os alvos. A confirmação dos contatos do Rocket passou pelo motor. Foram revistos a fila de comandos e o salvamento das preferências.

### 1.5.6 — Treino solo | 19/12/2026

- O treino incorporou chutes diretos, Rocket Shoot por contato, atraso local simulado e traçados baseados na física da partida.
- Nessa etapa, a automação era restrita ao treino solo. O catálogo separou os recursos disponíveis dos pedidos ainda em avaliação.

### 1.5.5 — Treino no campo | 19/12/2026

- O RV ficou dedicado à partida. A prática solo recebeu dois destinos de chute com atalhos e uma previsão de chute à distância.
- A prioridade de entrada passou para Vídeo, separando uma preferência de desempenho dos controles de treino.

### 1.5.4 — Partida experimental | 18/12/2026

- Traçados no campo, indicação de mira e controles experimentais de direção, suavização e intervalo entre chutes.
- O ensaio solo comparou previsão e trajetória observada em um ricochete. A validação de anfitrião e convidado em sala pela internet ficou pendente.

### 1.5.3 — Integração com o cliente | 18/12/2026

- O painel RV passou a acompanhar a tela da partida. Perfis do HUD e atalhos ficaram disponíveis durante o jogo. O treino solo passou a usar o controlador do cliente oficial.
- Ball Prediction e Tracers foram experimentados nesse ambiente. O laboratório separado continuou disponível. A interface reaproveitou o compositor e o agendamento de desenho já existentes.

### 1.5.2 — Prática integrada | 18/12/2026

- O launcher e as configurações passaram a abrir a prática privada, com opções solo e 3 contra 3, bots, dois alvos de chute, exercícios de rebote e controle de cadência.
- A comparação local dos controladores de anfitrião e convidado usou transporte em memória. Com alvo de 480 no anfitrião, o modo clássico registrou 459 desenhos/s e p99 de 6,20 ms. O cooperativo registrou 471 e 3,60 ms. A mediana da resposta de entrada passou de 29,6 para 30,8 ms.

### 1.5.1 — Perfis de desempenho | 18/12/2026

- O perfil híbrido somou-se às opções de agendamento. O HUD passou a distinguir os perfis de ping visual da medição de ida e volta da conexão.
- O laboratório separado recebeu treino solo, personalização dos traçados e atalhos independentes.
- Numa cópia de desenvolvimento com personagem em movimento e alvo de 480, os quatro perfis produziram entre 447,8 e 462,5 desenhos/s. Uma coleta separada registrou cerca de 145 apresentações/s em todos eles.

### 1.5.0 — Revisão do motor gráfico | 18/12/2026

- O compositor passou a reutilizar camadas de acessórios e malhas 3D. Cinco materiais passaram a usar Rust/WebAssembly. O Christmas Freeze passou a preparar o campo antes do gol. Houve ajustes nos sons e na suavização opcional da câmera.
- Surgiram perfis experimentais de agendamento e um indicador local de ping identificado no HUD. Um laboratório 3 contra 3 separado reuniu exercícios de previsão, chutes e rebotes.
- O laboratório comparou cenas de 2,5 segundos com seis jogadores em movimento e conexões locais. Na visão do convidado, com alvo de 480, a evolução da 1.4.2 para a 1.5.0 dependeu da cena.

| Cena | Desenhos/s na 1.4.2 | Desenhos/s na 1.5.0 | p99 na 1.4.2 | p99 na 1.5.0 |
| --- | ---: | ---: | ---: | ---: |
| Sem efeitos | 470,5 | 470,0 | 5,0 ms | 4,6 ms |
| Geodo, coroa e órbita | 323,9 | 467,5 | 12,5 ms | 4,4 ms |
| Conjunto completo | 135,7 | 414,8 | 34,6 ms | 7,9 ms |

A diferença mais importante apareceu ao combinar efeitos. A taxa de desenho da cena sem acessórios permaneceu praticamente igual.

## 1.4 · Acessórios, temas e gols

### 1.4.2 — Otimização visual | 18/12/2026

- O Simbionte recebeu oito extensões radiais com movimento suave e contato simultâneo no canto. Asas e filamentos passaram a guardar partes já desenhadas para reaproveitamento.
- A projeção e a iluminação de quatro malhas migraram para Rust/WebAssembly. O áudio ganhou volumes separados para congelamento, quebra do gelo e comemoração.
- Frente à 1.4.1, com alvo de 480, as asas de anjo passaram de 307,7 para 447,9 desenhos/s e o Simbionte em movimento passou de 384,3 para 455,4. Sem cosméticos, em movimento, houve uma queda de 455,0 para 446,8. O primeiro gol com Freeze ainda podia causar uma pausa perceptível.

### 1.4.1 — Refinamento visual | 18/12/2026

- Redesenho do Simbionte, do Ouroboros e das asas. Oito novos corpos, espessura ajustável da auréola e seções recolhíveis facilitaram a montagem do visual.
- O Christmas Freeze ganhou uma área própria nos efeitos de gol, com áudio separado. A sobreposição natalina ficou mais leve.

### 1.4.0 — Expansão de cosméticos e Natal | 18/12/2026

- Dezenove acessórios e efeitos, incluindo a coleção de Natal de 2026. Tema e decoração passaram a ter controles independentes de intensidade.
- A prévia passou a mostrar melhor a composição dos acessórios sobre o disco. O Christmas Freeze e os sons originais de gol introduziram uma comemoração reproduzida localmente.
- A comparação do desenho anterior em Canvas registrou 144 casos idênticos à referência 1.2.0. Essa verificação avaliou compatibilidade visual.

## 1.3 · Modularização e aceleração

### 1.3.5 — Áudio em Rust e agendamento | 17/12/2026

- A conversão de sons personalizados passou a trabalhar em lotes. A opção Rust/WebAssembly SIMD processa várias amostras de uma vez. A versão JavaScript otimizada continua atendendo a reprodução imediata e ambientes sem aceleração.
- Em 240 mil amostras, a mediana da conversão foi de 18,4718 ms na rotina anterior, 0,4458 ms no JavaScript revisado e 0,3530 ms com SIMD. A medição cobre a conversão de áudio.
- A fila de desenhos extras passou a ceder tempo ao desenho normal do navegador. Em um teste de 60 segundos com Geodo, a maior pausa ficou em 40,3 ms na revisão final. A taxa desse trecho caiu de 392,52 para 331,13 desenhos/s entre o ensaio intermediário e o final, que também perdeu o foco.
- Alternativas em WebGL, WebGPU e Canvas fora da tela foram avaliadas em bancada. O custo de composição e as diferenças visuais favoreceram a manutenção do Canvas 2D no jogo. Houve atualização do Electron e ajustes na retomada após suspensão do Windows.

### 1.3.0 — Núcleo do cliente | 17/12/2026

- Desenho, entrada e recursos de sessão ganharam responsabilidades separadas. A troca de limite e a saída de uma pausa passaram a reativar o agendamento. Teclado e mouse passaram a compartilhar o estado de comandos simultâneos.
- A projeção 3D passou a reutilizar memória. Cada sessão passou a liberar seus recursos ao terminar. O HUD passou a descartar amostras antigas ao ocultar a partida.
- A abertura do seletor foi antecipada em média em 3,08 segundos frente à 1.2.0, embora a primeira janela aparecesse 1,27 segundo mais tarde. O pacote final reduziu a espera entre o painel e o fim da tela de abertura para 85,75 ms em média.
- Na primeira série local sem VSync e sem limite, o p99 de desenho caiu de 7,3 para 3,2 ms. A média de desenhos caiu em três das quatro séries livres, o que impede generalizar o ganho.

## 1.0 a 1.2 · Personalização do jogador

### 1.2.0 — Aparência local | 16/12/2026

- A aba Reverse recebeu foto, quatro modelos 3D, coroas, emojis, buraco negro, auras e combinações de até três órbitas, com prévia animada.
- O cliente passou a projetar modelos tridimensionais no Canvas 2D da partida. O recorte preservou os discos dos outros jogadores nas aproximações. As configurações locais ficaram separadas do animador de avatar.

### 1.1.2 — Ensaio de sala local | Data de lançamento não confirmada

- O arquivo preserva um executável e registros de participante e observador. O teste mostrou leituras identificadas como simuladas e o retorno à medição de eco local nas duas telas.
- A evidência se limita ao ensaio local. Não há nota de lançamento que confirme outras mudanças ou o comportamento em salas públicas.

### 1.1.1.0 — Organização das configurações | 16/12/2026

- Barra superior, Discord, histórico de versões, atalhos de chat e acesso à identidade foram agrupados no fim da aba Misc. Os atalhos configurados acompanharam a mudança.
- Avatar Animator e Goal Reaction permaneceram em Reverse. A reorganização preservou as preferências anteriores.

### 1.1.0 — Avatar Animator | 16/12/2026

- Seis sequências prontas, editor, ajustes de velocidade e suavização. Reprodução em ciclo, ida e volta ou uma única vez.
- O Goal Reaction passou a considerar o último contato com a bola e a equipe que marcou. O avatar original ficou preservado no perfil.

### 1.0.0 — Interface e som | 16/12/2026

- Gráfico de largura completa, sons por evento, cor livre, mensagens ocasionais no terminal, tamanho do chat e placares Sport e Premium Glass.
- A janela de configurações ficou mais alta, com opções de vídeo agrupadas. A arte e o menu passaram a ter opacidades independentes. O HUD recebeu margem inferior.
- A presença no Discord ganhou identidade própria e identificação automática da sala. O histórico passou a reunir as versões desde a 0.5.0.

## 0.9 · Identidade e interface de partida

### 0.9.4 | 16/12/2026

- Histórico compartilhado pelo launcher e jogo. Quatro estilos de chat e placar, opacidade da pausa, abas mais largas, ajustes de contraste e densidade de partículas.
- As edições de vídeo passaram a sobreviver às atualizações do formulário. Alt deixou de revelar a barra do Electron. A cadência de desenho do campo foi separada da sincronização vertical do compositor.

### 0.9.3 | 16/12/2026

- Chegaram o HUD de desempenho, gráficos de rede, efeitos no campo, fonte Minecraft e arte nos menus de partida.
- Os modos Native, Stretched e Black Bars separaram resolução interna e tamanho da janela. O cliente passou a consultar os modos do monitor e a restaurar o vídeo em caso de falha de aplicação.

### 0.9.2 | 16/12/2026

- Terminal durante a extração do portátil, fonte de jogo, três fundos ASCII, tema Light Glass em cinco abas e ajuste de opacidade do chat.
- As alterações de vídeo passaram a ser aplicadas ao salvar. A presença no Discord ganhou reconexão. A tela de abertura passou a acompanhar a extração e a chegada do painel.

### 0.9.1 | 16/12/2026

- Nova identidade visual, ícones, cores de menu e realce de jogadores ao passar o mouse.
- Filtros de exclusão por país e região, com ajustes de alinhamento e validação dos limites de seleção.

### 0.9.0 | 16/12/2026

- Seletor translúcido com duas edições e seções expansíveis. A lista de salas ganhou linhas alternadas, busca compacta e abas com mais contraste.
- Correção da ordenação para incluir salas sem nome. A geração de ícones passou a contemplar várias resoluções.

## 0.8 · Salas, vídeo e entrada

### 0.8.4 | 15/12/2026

- Revisão da marca, do ícone e do carregamento. A edição protegida recebeu o ícone com escudo.
- Distância e ping estimado passaram a dividir uma linha. Foram ajustados os alinhamentos da barra, dos filtros e das configurações.

### 0.8.3 | 15/12/2026

- Estimativa de tempo de ida e volta calibrada por sala e modo. A lista ganhou colunas proporcionais. A entrada do jogo passou a aceitar o chute nos cinco botões do mouse.
- No teste local com um jogador em Classic, janela de 1280 × 800, monitor de 144 Hz e VSync desligado, o uso de CPU dos processos do cliente passou de 12,66% na 0.8.2 para 2,65% na 0.8.3 com alvo de 144. A taxa ficou perto de 144 desenhos/s nas duas versões. O p95 do intervalo aumentou de 7,1 para 8,8 ms. Houve uma rodada por cenário.

### 0.8.2 | 15/12/2026

- Após a interrupção da 0.8.1, as configurações voltaram a funcionar dentro do jogo. O launcher concentrou a administração do cliente.
- Ajustes de vídeo, barra e filtros foram testados nas duas edições.

### 0.8.1 — Intermediária | Data não documentada

- A compilação ficou arquivada. O ensaio de interface terminou com erro. Os registros disponíveis não identificam uma lista de funcionalidades concluídas nesta etapa.

### 0.8.0 | 15/12/2026

- Um portátil x64 passou a reunir o seletor das duas edições. Foram incluídos histórico de salas, silenciamento e persistência dos controles, do vídeo e do zoom.
- Fechar a janela passou a encerrar o cliente.

## 0.5 a 0.7 · Origem do projeto

### 0.7.0 | 15/12/2026

- As duas edições foram distribuídas em portáteis independentes para x64 e ARM64. O perfil compartilhado ficou limitado a uma instância por vez.
- Correções no salvamento automático e na resposta da identidade durante a inicialização.

### 0.6.0 | 15/12/2026

- A edição HaxBall Security introduziu utilitários de rede e armazenamento protegido do perfil.
- A base migrou para Electron 45.7.0, com atualização de dependências e compilações Windows x64 e ARM64.

### 0.5.0 recompilada | 15/12/2026

- O launcher foi recompilado com NSIS para as arquiteturas x86, x64 e ARM64. A aplicação de referência foi preservada. Não há correção funcional documentada nessa recompilação.

### 0.5.0 original | Referência anterior ao Reverse

- O cliente de referência usava Electron 18.2.0, a extensão All-in-one e integração com Discord. A data de 05/07/2025 corresponde ao carimbo do arquivo preservado. A data de lançamento não foi confirmada.

## Do cliente original à edição pública

O trabalho começou pela reprodução do pacote de referência. As primeiras versões separaram o launcher das configurações que o jogador precisa acessar no campo. A evolução seguinte isolou a entrada, a cadência de desenho e os recursos de cada sessão. Essa divisão permitiu conservar os controles manuais e os efeitos visuais ao retirar as ferramentas experimentais.

A equipe manteve o Canvas 2D como destino do desenho. O ganho veio de reutilizar a geometria, guardar camadas prontas e mover operações repetitivas de áudio, projeção e materiais para Rust compilado em WebAssembly. A comparação de cenas sem acessórios e com vários efeitos orientou onde aplicar essas mudanças. Na 1.6.0, a prioridade passou a ser manter esse conjunto em sessões independentes e simplificar o uso cotidiano.
