# Histórico de versões

Todas as versões estão disponíveis como *tags* no GitHub (aba **Tags**, ou em
`https://github.com/rogerioConstante/analisador-de-contrapontos/tree/<tag>`).
Tags com sufixo `-ms2` são da linha para MuseScore 2; `v0.3-ms3` é a primeira para MuseScore 3.

## Após a v0.5.5 (ainda sem tag)

- **Pausas:** nova opção "Pausa de articulação até:" no painel Configurações
  (nenhuma, semicolcheia, colcheia — padrão —, semínima, mínima). Pausas
  seguidas somam a duração.
  - *Articulação* (até o limite): a nota anterior continua valendo em todas as
    análises, inclusive as verticais, e sua duração passa a incluir a pausa
    (colcheia + pausa de colcheia = semínima).
  - *Cesura* (acima do limite) e *pausa inicial*: a voz fica em silêncio. Não
    forma intervalos com as outras vozes, e as linhas melódicas e as comparações
    entre posições não atravessam o silêncio.
  - A posição inicial com pausa deixa de ser descartada. Deixam de ocorrer:
    falso cruzamento e falsas 5ªs/8ªs ocultas em entradas atrasadas; análise
    melódica interrompida na primeira pausa; dissonância acusada durante uma
    pausa; nota "fora do acorde" em voz em silêncio.
  - Intervalo inicial: só o 1º momento em que duas vozes soam juntas (entradas
    seguintes não contam). Intervalo final, alcance do intervalo final e
    sensível na cadência usam o último momento com notas atacadas (ignoram
    pausas no fim). Nota inicial e final: 1ª e última nota de cada voz.
- **Sensível na cadência:** a busca não dá mais erro ao recuar antes do início
  do trecho.

## v0.5.5 — 2026-12-08

*Instrumentos transpositores e análise com 3 ou mais vozes*

- **Instrumentos transpositores:** a grafia usada é a de concerto (`tpc1`),
  coerente com a altura real; consonâncias/dissonâncias, graus e cifras não
  mudam mais com o "Tom de concerto" ligado ou desligado.
- **3 ou mais vozes:** a leitura avança pela voz de menor duração entre todas;
  antes, comparando só vozes vizinhas, podia pular posições (ex.: a 2ª colcheia
  do soprano contra mínima no contralto e semínimas no baixo).
- **Análise por pares com 3 ou mais vozes:** cada par de vozes passa a ter só as
  posições em que uma das duas ataca uma nota ou pausa. Antes, os ataques das
  outras vozes (ex.: baixo em colcheias) criavam posições intermediárias, e a
  resolução, a preparação e as durações dos tratamentos de dissonância eram
  procuradas no lugar errado (ex.: no contratempo, e não no tempo seguinte). A
  coerência harmônica usa a mesma linha do tempo por par. A 2 vozes nada muda.
- **Relatório:** os tratamentos reconhecidos indicam o número real da voz (antes
  aparecia a posição dentro do par, sempre "voz 1" ou "voz 2").
- **Cambiata:** a opção "cambiata na mesma direção do CF" passa a ler a direção
  na voz do CF real, esteja ela ou não no par analisado.

## v0.5.4 — 2026-12-03

*Leitura dos textos da partitura, números romanos, coerência harmônica e modo debug*

- **Filtros da janela de resultados** (Condução Vozes, Dissonância, Melodia,
  Outros) atualizam a listagem na hora e voltam à 1ª página; a paginação
  (20 por página) conta só os itens filtrados, mantendo a numeração original.
- Mensagem "Nenhum item nos tipos selecionados." quando o filtro esvazia a lista.
- Corrige página extra vazia quando o total era múltiplo de 20 e remove avisos
  de componentes não mapeados no log.
- **Leitura de tonalidade, modo e voz do CF a partir dos textos da partitura:**
  - a escolha manual nas caixas Tônica, Acidente, Modo e Voz do CF volta a
    funcionar depois que um texto é lido (no MuseScore 4.6 a gravação direta
    do texto das caixas desligava a escolha); o texto da partitura continua
    valendo mais que a escolha manual e é mostrado nas caixas;
  - ♯ e ♭ escolhidos à mão passam a ser reconhecidos (antes a tônica ficava
    indefinida);
  - novos formatos aceitos: "Ré m", "Dó M", "Rém", "Mi bemol maior",
    "Fá sustenido menor", "Tonalidade: Sol maior", "Ré (dórico)",
    "Dórico em Ré", "Lá menor harmônica", "D minor", "Bb major", "Dm",
    textos com negrito/itálico, ♯/♭ digitados, espaços extras e texto de sistema;
  - textos que não são de tonalidade (ex.: "Simile") não interrompem mais a análise;
  - a tonalidade escrita antes do início da seleção passa a valer para a seleção;
  - o texto "CF" é procurado em toda a partitura e a voz é identificada pela
    trilha onde ele está (funciona com seleção que não começa na 1ª pauta e com
    mais de uma voz por pauta);
  - tipos de elemento identificados por nome (`Element.STAFF_TEXT`,
    `Element.SYSTEM_TEXT`, `Element.HARMONY`) em vez de números fixos.
- **Números romanos:** cifras feitas com "Análise por números romanos" do
  MuseScore 4 passam a ser lidas (antes só eram aceitas cifras no estilo de
  cifra comum); vale qualquer cifra cujo texto comece por um grau romano.
- **Coerência harmônica:**
  - corrigido o erro que interrompia a análise quando havia cifras (o relatório
    não abria e o botão "Ver análise" ficava desabilitado): as funções de
    tratamento eram chamadas sem o par de vozes montado;
  - notas fora do acorde que fazem parte de uma figura (cambiata, bordadura
    dupla, grupos de notas de passagem, suspensões etc.) não são mais marcadas:
    a voz é percorrida em sequência, como na verificação de dissonâncias, e as
    notas cobertas por cada figura reconhecida são consideradas tratadas;
  - cada figura aparece uma única vez no relatório.
- **Cambiata:** a nota de resolução pode ser mais longa que as demais (antes a
  figura era recusada se a resolução durasse mais de 2,1 vezes a 1ª nota).
- **Depuração:**
  - botão **Log**, que abre a janela de log a qualquer momento;
  - caixa **Modo debug**, que registra os passos da análise: resumo inicial
    (tipo, tonalidade, voz do CF, cifras), textos e cifras lidos, figuras
    reconhecidas, cambiatas recusadas (com o motivo) e dissonâncias ou notas
    fora do acorde sem tratamento;
  - um erro numa etapa da análise passa a ser mostrado no log, e o relatório
    abre com o que foi analisado;
  - o botão "Limpar" da janela de log apaga o registro de fato.

## v0.5.3 — 2026-11-19

*Correções de análise e da interface*

- **Trítono melódico** passa a ser verificado de forma independente, com as
  exceções "preparado por semitom", "resolvido por semitom" e
  "preparado/resolvido na direção contrária" (a exceção vale quando todas as
  condições marcadas são atendidas). Corrige o erro `saltTrit is not defined`,
  que interrompia a análise ao encontrar um trítono.
- **Outros intervalos aumentados e diminutos** deixam de incluir o trítono e
  passam a reconhecer todos os aumentados/diminutos (2ªA, 4ªd, 5ªA, 7ªd,
  uníssono aumentado etc.).
- **5ªs/8ªs consecutivas:** notas repetidas ou prolongadas nas duas vozes não
  são mais acusadas; a marcação inclui as notas do 1º intervalo.
- Vozes cruzadas: corrigida a comparação que identificava a voz superior em
  paralelas, ocultas, consecutivas e uníssonos.
- **Seleção de compassos:** quando a seleção ia até o fim da partitura, a
  análise começava no 1º compasso. As mensagens passam a usar a numeração de
  compassos da partitura.
- **Configuração por tipo de contraponto:** cinco opções que não podiam ser
  alteradas (exceções das intermitentes e quantidade máxima de movimentos
  similares) e três que não eram guardadas passam a funcionar; configurações e
  presets antigos são completados com as opções novas.
- **Configuração automática** é carregada ao abrir o plugin e gravada ao trocar
  de tipo e ao verificar, no arquivo `analisador_auto.cfA` da pasta do plugin
  (o MuseScore 4.6 bloqueia a gravação na pasta pessoal).
- **Marcação na partitura:** as notas voltam à cor original ao trocar de item,
  ao fechar a janela de resultados, ao verificar de novo e ao fechar o plugin.
- Novo botão **Ver análise**, que reabre a última lista de resultados.
- Log de depuração mais limpo (aviso único quando faltam cifras na coerência
  harmônica).

## v0.5.2 — 2026-02-26

*Revisão de fevereiro*

- Salvar e abrir configurações em arquivo (FileIO + diálogos do sistema).
- Configuração salva e carregada automaticamente.
- Caminho de presets configurável.
- Log de depuração.

## v0.5.1 — 2026-01-18

- Análise por pares de vozes (analisaPares).
- Janela de mensagens de erro.

## v0.5 — 2025-04-08

- Análise de contrapontos a 3 ou mais vozes.
- Reconhece a voz do CF pela indicação na partitura.
- Janela de resultado: filtros por categoria (Condução de Vozes, Melodia,
  Dissonâncias, Outros Aspectos) e paginação de 20 mensagens.
- Intermitentes e ocultas: opção "somente entre as vozes externas".
- Apojatura: resolução por movimento contrário; sem preparação.
- Novas verificações: resolução do trítono na melodia, priorizar
  movimentos contrários e oblíquos, quantidade máxima de movimentos
  similares.
- Dicas sobre os aspectos apontados na lista de verificações.

## v0.4.7 — 2024-09-18

*Portabilidade para MuseScore 4*

- Primeira versão compatível com o MuseScore 4.

## v0.4.6 — 2022-04-11

- Mensagem "intervalo melódico aumentado" passa a incluir "ou diminuto".

## v0.4.5.5 — 2022-03-15

- Ajustes e correções.

## v0.4.5.4 — 2021-08-10

- Leitura de cifras passa a usar o texto "Análise por números romanos".
- Coerência harmônica: opção "e tempo meio-forte"; mudança de acorde
  equiparada a tempo forte.

## v0.4.5.3 — 2021-04-20

- Ajustes e correções.

## v0.4.5.2 — 2020-10-28

- Ajustes e correções.

## v0.4.5.1 — 2020-10-15

- Ajustes e correções (versão publicada no GitHub).

## v0.4.5 — 2020-08-13

- Intermitentes: exceção "CF não move" no contraponto livre.
- Bordadura dupla: exceção de tempo F e mF.
- Suspensão em tempo mF-F ou F-c; suspensão com RI por dissonância.
- Relatório: nota não muda mais sem atualizar a verificação.
- Ponto focal: desconsidera 1º e 2 últimos compassos.
- Uníssono: exceção para tempo mF.
- Cifras para dominantes individuais; graus cromáticos nos modos maior
  e menor.

## v0.4.4.2 — 2020-08-06

- Ajustes e correções.

## v0.4.4.1 — 2020-08-06

- Ajustes e correções.

## v0.4.4 — 2020-08-06

- Análise métrica com diferenciação de tempos fortes e meio-fortes (F/mF)
  nos tratamentos de dissonância e nas intermitentes.
- Intermitentes: novos critérios (mesma posição métrica, separadas por N
  intervalos/tempos) e mais espaço na interface.
- Verificação de salto do tempo forte para o fraco.
- Correções na música ficta e na sugestão de nota.

## v0.4.3.1 — 2020-07-21

- Correção na detecção de cambiata seguida de outro tratamento.
- Reconhecimento da nota do acorde vii° no CF.

## v0.4.2 — 2020-07-17

- Exceção para repetição do ponto focal em bordaduras.

## v0.4.1 — 2020-07-03

- Verificações "priorizar movimentos contrários" e "quantidade máxima de
  movimentos similares".
- Alternativa "mais do que N saltos na mesma direção".
- Presets atualizados.

## v0.4.1-ms2 — 2020-06-10

- Ajustes e correções.

## v0.4.0-ms2 — 2020-05-26

- Ajustes e correções.

## v0.4.0 — 2020-05-21

- Verificação de coerência harmônica (leitura de cifras).
- Mudança automática de tonalidade.
- Novas opções para antecipação, apojatura, escapada e bordadura dupla.
- Nota pedal; padrões de alteração do 6º e 7º graus.
- Relatório para o professor com sugestão de nota.
- Leitura do arquivo de configuração na inicialização.

## v0.3.1 — 2019-10-25

Conversão da v0.3.1 para o MuseScore 3.2.3.

## v0.3.1-ms2 — 2019-10-23

- Presets de configuração (salvarCfg / carregarCfg).
- Contraponto livre: tratamento de dissonâncias (suspensão, suspensão com
  resolução interrompida, cambiata, bordadura, nota de passagem,
  apojatura, antecipação).
- Checkboxes separados para sextas maiores e menores.

## v0.3-ms3 — 2019-08-06

Unifica as versões 0.21-3 (adaptação ao MuseScore 3) e 0.3. A versão para
MuseScore 2 passa a ser mantida em musescore2/Contraponto.qml.

## v0.3 — 2019-06-17

- Botões de melodia e cantus firmus separados; configuração da voz do CF
  na aba "configurações gerais".
- Diferenciação de intervalos enarmônicos.
- Verificação de neutralização de alterações.
- Opção para detectar repetições de notas sem alteração da outra voz.

## v0.2.1 — 2019-04-02

- Correções de bugs e adaptação para Windows.

## v0.2 — 2019-03-22

*Interface remodelada*

- Espécies na parte superior da janela; verificações gerais fixas na parte
  inferior.
- Configuração de primeiro e último intervalos (3ª e 5ª individuais).
- Uníssono: opção "Exceto início/final".
- Distância entre as vozes: quantidade de intervalos > 10ª por espécie.

## v0.1.2.1 — 2019-03-20

- Correção de incompatibilidade com o MuseScore 2 no Windows (retorno ao
  QtQuick.Controls 1.3).

## v0.1.2 — 2019-03-18

- Correção: sem trecho selecionado e com uma só voz, a primeira nota do CF
  não era carregada.
- 5ª oculta: oculSalto = true passa a ser o padrão em todas as espécies.

## v0.1.1 — 2019-03-12

*Primeira versão do Analisador de Contrapontos*

Plugin para MuseScore 2 que verifica exercícios de contraponto por espécies
(cantus firmus, 1ª a 5ª espécies): condução de vozes, tratamento de
dissonâncias, construção melódica e textura.

