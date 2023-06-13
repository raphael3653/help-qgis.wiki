<html>
<body>
<!--StartFragment--><h2>Processos de Identificação</h2>
<h3><a id="user-content-identificar-erros-na-modelagem-do-terreno" class="anchor" aria-hidden="true" href="https://github.com/dsgoficial/DsgTools/wiki/DSGTools-Provedor-de-Algoritmos#identificar-erros-na-modelagem-do-terreno"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h3>
<!--Processo1--><h3>Identificar Erros na Modelagem do Terreno</h3>
<p>Identifica erros nas curvas de nível da região, como cotas 
incorretas, curvas de nível faltando, interseção de curvas.</p>
<p>Os parâmetros do processo são descritos na tabela abaixo, seguindo a ordem em que são apresentados na interface:</p>


Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Camada de entrada | Camada vetorial | Não | Camada da curva de nível a ser processada em busca de ângulos incorretos.
Processar apenas feições selecionadas | Booleano | Não | Indica se o algoritmo deve ser executado apenas para as feições selecionadas da camada de entrada.
Campo de valor da cota | Atributo | Não | Atributo da camada contendo os valores das cotas. 
Tolerância | Real | Não | Equidistância entre as curvas de nível.
Camada de limite geográfico | Camada vetorial | Não | Camada a ser usada como limite da área de analise do algoritmo.
Flags do tipo linha | Camada vetorial | Sim | Camada na qual serão exibidos os flags do algoritmo do tipo linha e seu local.
Flags do tipo ponto | Camada vetorial | Sim | Camada na qual serão exibidos os flags do algoritmo do tipo ponto e seu local.


Utilizando a ferramenta:
![identifyTerrainModelErrorsAlgorithm](https://github.com/raphael3653/help-qgis/blob/main/tutorial/identify-flag-gif/identifyTerrainModelErrorsAlgorithm.gif)


<!--StartFragment--><h3>Aplicar regras espaciais</h3><p>Este algoritmo provê uma interface de modo que o usuário consiga verificar se uma coleção de camadas respeita um conjunto de regras espaciais (e.g. feições da Camada A intersecta 1 ou mais feições da Camada B). Neste algoritmo, pode-se verificar, por exemplo, se as camadas de um banco ET-EDGV seguem as regras de relacionamento espacial proposta pela ET-ADGV.</p>
<p>Os parâmetros do processo são descritos na tabela abaixo, seguindo a ordem em que são apresentados na interface:</p>

Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Spatial Rules Set | Real | Não | Tabela de criação de regras. Cada linha é uma regra espacial que será aplicada.
Spatial Rules Set (Rule name) | Text | Não | Coluna que apresenta um nome amigável que representa a regra espacial aplicada. Não podem haver mais de uma regra com um mesmo nome.
Spatial Rules Set (Layer A) | Camada vetorial | Não | Camada referência sob a qual será aplicado predicado espacial selecionado.
Spatial Rules Set (Filter A) | Text | Sim | Filtro de feições aplicado na camada A, de modo a restringir as feições que serão utilizadas na regra espacial.
Spatial Rules Set (Predicate) | Lista de opções | Não | Coluna que apresenta um nome amigável que representa a regra espacial aplicada.
Spatial Rules Set (Layer B) | Text | Não | Camada que será relacionada à camada referência quando aplicado o predicado espacial selecionado (pode ser a mesma camada que A).
Spatial Rules Set (Filter B) | Text | Sim | Filtro de feições aplicado na camada B, de modo a restringir as feições que serão utilizadas na regra espacial.
Spatial Rules Set (Cardinality) | Text | Sim | Representa a multiplicade dos eventos observados ao se utilizar o predicado selecionado entre feições de A e B. Segue o padrão "Nmin..Nmax", onde "Nmin" é o número de mínimo de feições de B que se relacionam com uma feição de A, e "Nmax", o máximo de feições de B. Por default, é "1..", em que "" indica "qualquer valor" (e.g. leia-se 1 ou mais, neste caso).
Point Flags | Camada Vetorial | Sim | Camada que receberá as flags de primitiva do tipo ponto observada por quaisquer das regras preenchidas.
Linestring Flags | Camada Vetorial | Sim | Camada que receberá as flags de primitiva do tipo linha observada por quaisquer das regras preenchidas.
Polygon Flags | Camada Vetorial | Sim | Camada que receberá as flags de primitiva do tipo polígono observada por quaisquer das regras preenchidas.


<!--StartFragment--><h3>Aplicar regras de atributos</h3><p>Este algoritmo provê uma interface de modo que o usuário consiga verificar se uma camada respeita um conjunto de regras para o preenchimento correto de atributos ou conjunto de atributos.</p>
<p>Os parâmetros do processo são descritos na tabela abaixo, seguindo a ordem em que são apresentados na interface:</p>

Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Description | Texto | Não | Descrição da regra a ser aplicada ao atributo.
Layer and field | Camada vetorial | Não | Camada referência sob a qual será aplicada a regra de atributo.
Expression | Texto | Não | Expressão no formato QgsExpression que será aplicada ao atributo em questão.
Error type | Lista de opções | Não | Tipo do erro a ser atribuído à feição no arquivo de flags.
Color | Cor nomeada/notação HTML | Não | Cor que será aplicada ao atributo na tabela de atributos da camada em questão.
Process only selected features | Booleano | Sim | Indica se o algoritmo deve ser executado apenas para as feições selecionadas da camada de entrada.
Point Flags | Camada Vetorial | Sim | Camada que receberá as flags de primitiva do tipo ponto observada por quaisquer das regras preenchidas.
Linestring Flags | Camada Vetorial | Sim | Camada que receberá as flags de primitiva do tipo linha observada por quaisquer das regras preenchidas.
Polygon Flags | Camada Vetorial | Sim | Camada que receberá as flags de primitiva do tipo polígono observada por quaisquer das regras preenchidas.


<!--StartFragment--><h3>Identifica ângulos Z entre feições</h2><p>Este algoritmo permite identificar feições com a primitiva geométrica tipo linha e polígono que possuem ângulos consecutivos (Z) menores que um valor mínimo especificado pelo usuário.</p>
<p>Os parâmetros do processo são descritos na tabela abaixo, seguindo a ordem em que são apresentados na interface:</p>

Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Input | Lista de camadas vetoriais | Não | Camada de geometria tipo linha ou polígono a ser processada em busca de ângulos Z minimo.
Processar apenas feições selecionadas | Booleano | Não | Indica se o algoritmo deve ser executado apenas para as feições selecionadas da camada de entrada.
Ângulo mínimo | Camada vetorial | Sim | Indica a o Ângulo mínimo consecutivo considerado para ser identificado.
Flags do tipo ponto | Camada vetorial | Sim | Camada na qual serão exibidos os flags do algoritmo do tipo ponto e seu local.

<!--StartFragment--><h3>Identifica interseções entre curvas de nível e linhas de drenagem</h2><p>Este algoritmo permite identificar os pontos onde o trecho de drenagem intersecta uma mesma curva de nível, subindo e descendo a cota.</p>
<p>Os parâmetros do processo são descritos na tabela abaixo, seguindo a ordem em que são apresentados na interface:</p>

Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Layer de trecho drenagem | Lista de camadas vetoriais | Não |  Camada vetorial de linhas representando uma rede de drenagem.
Layer de curva de nível | Lista de camadas vetoriais | Não |   Camada vetorial de linhas representando as curvas de nível.
Process is running inside model | Booleano | Não |  Indica se o algoritmo está sendo executado dentro de um model do QGIS.
Flags do tipo ponto | Camada vetorial | Sim | Camada na qual serão exibidos os flags do algoritmo do tipo ponto e seu local.

Utilizando a ferramenta:
![identifiesintersectionsbetweencontourlinesanddrainagelines](https://github-com.translate.goog/raphael3653/help-qgis/blob/main/tutorial/identify-flag-gif/identifiesintersectionsbetweencontourlinesanddrainagelines.gif?_x_tr_sl=auto&_x_tr_tl=pt&_x_tr_hl=pt-BR)

<!--StartFragment--><h3>Identifica pequenos buracos
</h3><p>Este algoritmo permite identifica buracos (anéis interiores) nos polígonos, cuja área é menor que o tamanho máximo especificado pelo usuário.</p>
<p>Os parâmetros do processo são descritos na tabela abaixo, seguindo a ordem em que são apresentados na interface:</p>

Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Camada(s) de entrada | Camada vetorial | Não | Uma ou mais camadas do tipo polígono a serem utilizadas.
Tolerância | Real | Não |  Tamanho máximo da feição a ser considerada burraco especificado pelo usuário.
Flags do tipo área | Camada vetorial | Sim | Camada na qual serão exibidos os flags do algoritmo e seu local.

Utilizando a ferramenta:
![identifysmallholes](https://github.com/raphael3653/help-qgis/blob/main/tutorial/identify-flag-gif/identifysmallholes.gif)


<!--StartFragment--><h3>Identificar Ângulos de Construção Incorretos</h3><p>Este algoritmo permite identificar vértices de linhas ou polígonos cujos ângulos estão próximos (dentro da tolerância) de 90º, porém, não foram construídos como tal, apontando erro na construção.</p><p>Os parâmetros do processo são descritos na tabela abaixo, seguindo a ordem em que são apresentados na interface:</p>

Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Camada de entrada | Camada vetorial | Não | Camada a ser processada em busca de ângulos incorretos.
Processar apenas feições selecionadas | Booleano | Não | Indica se o algoritmo deve ser executado apenas para as feições selecionadas da camada de entrada.
Tolerância angular em graus decimais | Real | Não | Indica a diferença máxima, em relação a 90º, que um ângulo pode ter para ser considerado incorreto.
Flags do tipo ponto | Camada vetorial | Sim | Camada na qual serão exibidos os flags do algoritmo do tipo ponto e seu local.

<!--StartFragment--><h3>Identificar ângulos em um intervalo inválido</h3>
<p>Similar ao Identificar ângulos fora de limites, este processo identifica feições (polígonos ou linhas) que possuem vértices consecutivos que formam ângulos no intervalo especificado.</p>
<p>Os parâmetros do processo são descritos na tabela abaixo, seguindo a ordem em que são apresentados na interface:</p>

Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Camada de entrada | Camada vetorial | Não | Camada a ser processada em busca de ângulos pequenos(polígonos ou linhas).
Processar apenas feições selecionadas | Booleano | Não | Indica se o algoritmo deve ser executado apenas para as feições selecionadas da camada de entrada.
Ângulo mínimo | Real | Não | Indica o ângulo mínimo que pode ser formado por vértices consecutivos de uma feição para que seja identificado.
Ângulo máximo | Real | Não | Indica o ângulo máximo que pode ser formado por vértices consecutivos de uma feição para que seja identificado.
Flags do tipo ponto | Camada vetorial | Sim | Camada na qual serão exibidos os flags do algoritmo do tipo ponto e seu local.


<!--StartFragment--><h3>Identificar ângulos fora de limites</h3><p>Este algoritmo permite identificar vértices de feições (polígonos ou linhas) que possuem ângulos com vértices consecutivos menores do que um limite preestabelecido (tolerância).</p>
<p>Os parâmetros do processo são descritos na tabela abaixo, seguindo a ordem em que são apresentados na interface:</p>

Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Camada de entrada | Camada vetorial | Não | Camada a ser processada em busca de ângulos pequenos.
Processar apenas feições selecionadas | Booleano | Não | Indica se o algoritmo deve ser executado apenas para as feições selecionadas da camada de entrada.
Ângulo mínimo | Real | Não | Indica o ângulo mínimo que pode ser formado por vértices consecutivos de uma feição para não ser considerado inválido.
Flags | Camada vetorial | Sim | Camada na qual serão exibidos os flags do algoritmo e seu local.


<!--StartFragment--><h3>Identificar ângulos fora de limites na cobertura terrestre</h2><p>Este algoritmo permite identificar feições (polígonos ou linhas) na cobertura terrestre (CT) que possuem vértices consecutivos que formam ângulos menores do que um limite preestabelecido (tolerância). Neste processo, uma lista de camadas que compõem a CT é unificada, de modo a se comportarem como uma única camada, chamada de camada de cobertura terrestre.</p><p>Os parâmetros do processo são descritos na tabela abaixo, seguindo a ordem em que são apresentados na interface:</p>

Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Camada de entrada | Lista de camadas vetoriais | Não | Camadas componentes da CT a serem processadas em busca de ângulos pequenos.
Processar apenas feições selecionadas | Booleano | Não | Indica se o algoritmo deve ser executado apenas para as feições selecionadas da camada de entrada.
Ângulo mínimo | Real | Não | Indica o ângulo mínimo que pode ser formado por vértices consecutivos de uma feição para não ser considerado inválido.
Flags | Camada vetorial | Sim | Camada na qual serão exibidos os flags do algoritmo e seu local.

<!--StartFragment--><h3>Identificar buracos e sobreposições na camada de cobertura terrestre</h3><p>Este algoritmo tem como objetivo identificar feições (polígonos ou linhas) na camada de cobertura terrestre que possuam buracos ou sobreposições entre elas. Para isso, uma lista de camadas que compõem a cobertura terrestre é unificada, tratando-as como uma única camada chamada "camada de cobertura terrestre".</p><p>Os parâmetros do processo são os seguintes:</p>

Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Camadas do tipo polígono da CT | Lista de camadas vetoriais | Não | Camadas componentes da cobertura terrestre do tipo polígono a serem processadas em busca de buracos e sobreposições.
Processar apenas feições selecionadas | Booleano | Não | Indica se o algoritmo deve ser executado apenas para as feições selecionadas da camada de entrada.
Camada de referência | Camada vetorial | Sim | Camada que define os limites da região a ser analisada. Se especificada, apenas as feições que intersectam essa camada serão consideradas na análise.
Flags | Camada vetorial | Sim | Camada na qual serão exibidos os flags do algoritmo e sua localização.

<!--StartFragment--><h3>Identificar buracos na camada</h3><p>Este algoritmo tem como objetivo identificar feições de uma camada do tipo polígono que possuem buracos em sua composição.</p><p>Os parâmetros do processo são os seguintes:</p>

Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Camada de polígono de entrada | Camada vetorial | Não | Camada a ser processada em busca de buracos em suas feições.
Processar apenas feições selecionadas | Booleano | Não | Indica se o algoritmo deve ser executado apenas para as feições selecionadas da camada de entrada.
Flags | Camada vetorial | Sim | Camada na qual serão exibidos os flags do algoritmo e sua localização.


<!--StartFragment--><h3>Identificar e consertar geometrias inválidas</h3><p>Este algoritmo tem como objetivo identificar e, opcionalmente, consertar feições que possuem geometrias inválidas, como autointerseção, geometria vazia, nós sobrepostos/duplicados, entre outros.</p><p>Os parâmetros do processo são os seguintes:</p>

Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Camada de entrada | Camada vetorial | Não | Camada a ser processada em busca de geometrias inválidas.
Processar apenas feições selecionadas | Booleano | Não | Indica se o algoritmo deve ser executado apenas para as feições selecionadas da camada de entrada.
Ignorar flags no início/fim de linhas fechadas | Booleano | Não | Indica se o algoritmo deve ignorar flags no início/fim de linhas fechadas. Essa opção é útil para evitar falsos positivos em casos onde linhas fechadas possuem flags no início/fim.
Consertar geometrias da camada de entrada | Booleano | Não | Indica se o algoritmo deve ser executado em modo de correção ou se deve apenas indicar as geometrias inválidas presentes.
Flags | Camada vetorial | Sim | Camada na qual serão exibidos os flags do algoritmo e sua localização.


<!--StartFragment--><h3>Identificar feições duplicadas</h3><p>Esse processo tem como objetivo identificar feições que possuem o mesmo conjunto de atributos e geometrias idênticas.</p><p>Os parâmetros do processo são os seguintes:</p>

Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Camada de entrada | Camada vetorial | Não | Camada a ser processada em busca de feições duplicadas.
Processar apenas feições selecionadas | Booleano | Não | Indica se o algoritmo deve ser executado apenas para as feições selecionadas da camada de entrada.
Campos a ignorar | Lista de atributos | Sim | Atributos que devem ser ignorados pelo algoritmo ao comparar as feições. Isso significa que se duas feições possuírem os mesmos valores nesses atributos ignorados, elas não serão consideradas duplicadas.
Ignorar campos virtuais | Booleano | Não | Indica se o algoritmo deve levar em consideração os atributos virtuais gerados pelo usuário ao comparar as feições.
Ignorar campos de chaves primárias | Booleano | Não | Indica se o algoritmo deve levar em consideração os atributos usados como chaves primárias (por exemplo, ID) gerados pelo usuário ao comparar as feições.
Flags | Camada vetorial | Sim | Camada na qual os flags do algoritmo e sua localização serão exibidos.

<h3>Identificar geometrias duplicadas</h3><p>Esse processo tem como objetivo identificar feições com geometrias idênticas, sem considerar o conjunto de atributos das feições.</p><p>Os parâmetros do processo são os seguintes:</p>

Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Camada de entrada | Camada vetorial | Não | Camada a ser processada em busca de geometrias duplicadas.
Processar apenas feições selecionadas | Booleano | Não | Indica se o algoritmo deve ser executado apenas para as feições selecionadas da camada de entrada.
Flags | Camada vetorial | Sim | Camada na qual os flags do algoritmo e sua localização serão exibidos.

<!--StartFragment--><h3>Identificar linhas duplicadas intercamadas</h3><p>Esse processo busca por linhas de mesma geometria, considerando todas as camadas selecionadas como uma única camada. Ou seja, geometrias idênticas em camadas diferentes serão identificadas como duplicadas.</p><p>Os parâmetros do processo são os seguintes:</p>

Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Camadas do tipo linha da cobertura terrestre | Lista de camadas vetoriais | Não | Camadas que serão processadas em busca de linhas duplicadas, considerando apenas a geometria das feições como se fossem uma única camada.
Processar apenas feições selecionadas | Booleano | Não | Indica se o algoritmo deve ser executado apenas para as feições selecionadas das camadas de entrada.
Flags | Camada vetorial | Sim | Camada na qual os flags do algoritmo e sua localização serão exibidos.

Utilizando a ferramenta:
![identifyduplicatedlinesbetweenlayers](https://github.com/raphael3653/help-qgis/blob/main/tutorial/identify-flag-gif/identifyduplicatedlinesbetweenlayers.gif)


<h3>Identificar linhas pequenas</h3><p>Esse processo tem como objetivo identificar feições de primitiva do tipo linha que possuem comprimentos menores do que uma tolerância predefinida.</p><p>Os parâmetros do processo são os seguintes:</p>

Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Camada de entrada | Camada vetorial | Não | A camada que será processada em busca de linhas pequenas.
Processar apenas feições selecionadas | Booleano | Não | Indica se o algoritmo deve ser executado apenas para as feições selecionadas da camada de entrada.
Tolerância de comprimento de linha | Real | Não | O comprimento mínimo que uma linha pode ter para não ser considerada pequena.
Flags | Camada vetorial | Sim | A camada onde os flags do algoritmo e sua localização serão exibidos.

Utilizando a ferramenta:
![identifysmalllines](https://github.com/raphael3653/help-qgis/blob/main/tutorial/identify-flag-gif/identifysmalllines.gif)


<h3>Identificar polígonos alongados</h3><p>Esse processo tem como objetivo buscar por polígonos cuja proporção entre área e perímetro seja menor do que uma determinada proporção pré-definida. O objetivo é identificar polígonos que sejam considerados muito alongados.</p><p>Ao executar o processo, os seguintes parâmetros devem ser fornecidos:</p>

Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Polígonos a serem verificados | Lista de camadas vetoriais | Não | As camadas que serão processadas em busca de polígonos considerados alongados.
Processar apenas feições selecionadas | Booleano | Não | Indica se o algoritmo deve ser executado apenas para as feições selecionadas das camadas de entrada.
Ignorar geometrias vazias e inválidas | Booleano | Não | Indica se o algoritmo deve desconsiderar feições cuja geometria seja inválida ou vazia. Se houver uma feição inválida ou vazia e esse parâmetro estiver desativado, o algoritmo será encerrado com erro.
Tolerância para a razão área-perímetro | Real | Não | O valor mínimo tolerável para a razão entre a área e o perímetro de uma feição, de modo que a feição seja considerada "OK". Se a razão for menor do que esse valor, o polígono será marcado como uma flag.
Identificar polígonos alongados flags | Camada vetorial | Sim | A camada na qual as flags do algoritmo e sua localização serão exibidas.




<h3>Identificar polígonos duplicados intercamadas</h3><p>Esse processo tem como objetivo buscar por polígonos de mesma geometria, ignorando a tupla de atributos das feições. Isso significa que ele considerará todas as camadas selecionadas como uma única camada, identificando geometrias iguais de camadas diferentes como flags.</p><p>Ao executar o processo, os seguintes parâmetros devem ser fornecidos:</p>

Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Camadas do tipo polígono da cobertura terrestre | Lista de camadas vetoriais | Não | As camadas que serão processadas em busca de polígonos duplicados, considerando apenas a geometria das feições como se fossem uma camada única.
Processar apenas feições selecionadas | Booleano | Não | Indica se o algoritmo deve ser executado apenas para as feições selecionadas das camadas de entrada.
Flags | Camada vetorial | Sim | A camada na qual as flags do algoritmo e sua localização serão exibidas.

Utilizando a ferramenta:
![identifyduplicatedpolygonsbetweenlayers](https://github.com/raphael3653/help-qgis/blob/main/tutorial/identify-flag-gif/identifyduplicatedpolygonsbetweenlayers.gif)




<h3>Identificar polígonos pequenos</h3><p>Esse processo tem como objetivo identificar feições de primitiva do tipo polígono com áreas menores que uma determinada tolerância. Ele verifica a camada de entrada em busca de polígonos pequenos e marca essas feições com uma flag na camada de flags especificada.</p><p>Ao executar o processo, os seguintes parâmetros devem ser fornecidos:</p>

Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Camada de entrada | Camada vetorial | Não | A camada que será processada em busca de polígonos pequenos.
Processar apenas feições selecionadas | Booleano | Não | Indica se o algoritmo deve ser executado apenas para as feições selecionadas da camada de entrada.
Tolerância de área | Real | Não | A área mínima que um polígono pode ter para não ser considerado pequeno.
Flags | Camada vetorial | Sim | A camada na qual as flags do algoritmo e sua localização serão exibidas.

Utilizando a ferramenta:
![identifysmallpolygons](https://github.com/raphael3653/help-qgis/blob/main/tutorial/identify-flag-gif/identifysmallpolygons.gif)


<h3>Identificar pontas soltas</h3><p>Esse processo tem como objetivo identificar as extremidades de feições de primitiva do tipo linha que estão a uma distância menor de outra feição à qual deveriam estar conectadas. Ele verifica a camada de entrada em busca de linhas desconectadas e marca as pontas soltas com uma flag na camada de flags especificada.</p><p>Ao executar o processo, os seguintes parâmetros devem ser fornecidos:</p>

Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Camada de entrada | Camada vetorial | Não | A camada que será processada em busca de linhas desconectadas.
Processar apenas feições selecionadas | Booleano | Não | Indica se o algoritmo deve ser executado apenas para as feições selecionadas da camada de entrada.
Raio de busca | Real | Não | A distância mínima entre duas feições para que não sejam consideradas desconectadas (ponta solta).
Camada de filtro do tipo linha | Lista de camadas vetoriais | Sim | Camadas do tipo linha a serem adicionadas à regra de verificação de proximidade ao buscar feições próximas àquelas que estão sendo analisadas.
Camada de filtro do tipo polígono | Lista de camadas vetoriais | Sim | Camadas do tipo polígono a serem adicionadas à regra de verificação de proximidade ao buscar feições próximas àquelas que estão sendo analisadas.
Ignorar pontas soltas em linhas não segmentadas | Booleano | Não | Indica se o algoritmo deve ignorar as extremidades de linhas que tocam um segmento de reta sem haver ponto de interseção.
Ignorar raio de busca na própria camada | Booleano | Não | Indica se o algoritmo deve ignorar as linhas próximas na mesma camada.
Flags | Camada vetorial | Sim | A camada na qual as flags do algoritmo e sua localização serão exibidas.

Utilizando a ferramenta:
![pontassoltas](https://github.com/raphael3653/help-qgis/blob/main/tutorial/identify-flag-gif/pontassoltas.gif)


<h3>Identificar pontos duplicados intercamadas</h3><p>Esse processo busca por pontos de mesma geometria em diferentes camadas, considerando apenas a geometria das feições e ignorando a tupla de atributos. Os parâmetros necessários para executar o processo são os seguintes:</p>

Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Camadas do tipo ponto | Lista de camadas vetoriais | Não | Camadas que serão processadas em busca de pontos duplicados, considerando apenas a geometria das feições, como se fossem uma camada única.
Processar apenas feições selecionadas | Booleano | Não | Indica se o algoritmo deve ser executado apenas para as feições selecionadas das camadas de entrada.
Flags | Camada vetorial | Sim | A camada na qual as flags do algoritmo e sua localização serão exibidas.

Utilizando a ferramenta:
![identifyduplicatedpointsbetweenlayers](https://github.com/raphael3653/help-qgis/blob/main/tutorial/identify-flag-gif/identifyduplicatedpointsbetweenlayers.gif)

<h3>Identificar sobreposições</h3><p>Esse processo identifica feições de camadas do tipo polígono que se sobrepõem a outras feições dentro da mesma camada. Os parâmetros necessários para executar o processo são os seguintes:</p>

Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Camada de polígonos de entrada | Camada vetorial | Não | A camada que será processada em busca de sobreposições entre suas feições.
Processar apenas feições selecionadas | Booleano | Não | Indica se o algoritmo deve ser executado apenas para as feições selecionadas da camada de entrada.
Flags | Camada vetorial | Sim | A camada na qual as flags do algoritmo e sua localização serão exibidas.


<h3>Identificar Vértices Não Compartilhados em Bordas Compartilhadas</h3><p>Esse processo tem como objetivo identificar vértices não compartilhados em arestas compartilhadas entre feições. Ele verifica se feições que compartilham uma aresta (tanto na mesma camada quanto em camadas diferentes) também compartilham os vértices dessa aresta. Caso algum vértice não seja compartilhado por todas as feições que compartilham a aresta, flags são apontadas nos vértices correspondentes.</p><p>Os parâmetros necessários para executar o processo são os seguintes:</p>

Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Linestring Layers | Lista de camadas vetoriais | Sim | Camadas do tipo linha (linestring) que serão verificadas por vértices não compartilhados em interseções, incluindo feições de camadas distintas selecionadas.
Polygon Layers | Lista de camadas vetoriais | Sim | Camadas do tipo polígono que serão verificadas por vértices não compartilhados em interseções, incluindo feições de camadas distintas selecionadas.
Process only selected features | Booleano | Não | Indica se o algoritmo deve ser executado apenas para as feições selecionadas das camadas de entrada.
Flags | Camada vetorial | Sim | A camada na qual as flags do algoritmo e sua localização serão exibidas.

Utilizando a ferramenta:

![identificarvérticesnãocompartilhadosembordascompartilhadas](https://github-com.translate.goog/raphael3653/help-qgis/blob/main/tutorial/identify-flag-gif/identificarv%C3%A9rticesn%C3%A3ocompartilhadosembordascompartilhadas.gif?_x_tr_sl=auto&_x_tr_tl=pt&_x_tr_hl=pt-BR)

<h3>Identificar Vértices Não Compartilhados em Interseções</h3><p>Esse algoritmo tem como objetivo identificar interseções entre feições, tanto na mesma camada quanto em camadas diferentes, que não possuem um vértice compartilhado por todas as feições envolvidas. Ele considera que cada interseção deve ter um vértice correspondente em cada feição que se intersecta.</p><p>Os parâmetros necessários para executar o processo são os seguintes:</p>

Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Linestring Layers | Lista de camadas vetoriais | Sim | Camadas do tipo linha (linestring) que serão verificadas por vértices não compartilhados em interseções, incluindo feições de camadas distintas selecionadas.
Polygon Layers | Lista de camadas vetoriais | Sim | Camadas do tipo polígono que serão verificadas por vértices não compartilhados em interseções, incluindo feições de camadas distintas selecionadas.
Process only selected features | Booleano | Não | Indica se o algoritmo deve ser executado apenas para as feições selecionadas das camadas de entrada.
Search radius | Real | Não | Distância máxima que define quando um vértice é considerado próximo o suficiente de uma aresta para ser considerado "dividido" pelas feições.
Flags | Camada vetorial | Sim | A camada na qual as flags do algoritmo e sua localização serão exibidas.

Utilizando a ferramenta:
![identificarvérticesnãocompartilhadoseminterseções](https://github-com.translate.goog/raphael3653/help-qgis/blob/main/tutorial/identify-flag-gif/identificarv%C3%A9rticesn%C3%A3ocompartilhadoseminterse%C3%A7%C3%B5es.gif?_x_tr_sl=auto&_x_tr_tl=pt&_x_tr_hl=pt-BR)

<h3>Identificar Vértices Próximos a Bordas</h3><p>Esse algoritmo tem como objetivo identificar vértices de um mesmo polígono que estejam próximos a uma aresta do próprio polígono. Ele busca detectar situações em que o polígono "afina" demais, ou seja, possui vértices muito próximos às arestas, o que pode indicar problemas na geometria.</p><p>Os parâmetros necessários para executar o processo são os seguintes:</p>

Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Input layer | Camada vetorial | Não | Camada de linhas ou polígonos que terá os nós de suas feições avaliados.
Process only selected features | Booleano | Não | Indica se serão processadas apenas as feições selecionadas da camada de entrada.
Search radius | Real | Não | Distância máxima que define quando um vértice é considerado próximo o suficiente de uma aresta.
Identify Vertex Near Edges Flags | Camada vetorial | Não | Camada vetorial que receberá as flags apontadas pelo algoritmo.


<h3>Identify Drainage Angle Issues</h3><p>Este algoritmo tem como objetivo identificar possíveis problemas nos ângulos de drenagem em pontos de confluência, sendo capaz de detectar pontos onde o ângulo de drenagem está incorreto.</p><p>Os parâmetros necessários para executar o processo são os seguintes:</p>

Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Input | Camada vetorial | Não | Camada vetorial dos segmentos de drenagem a serem processados.
Identify Drainage Angle Issues Flags | Camada vetorial | Não | A camada na qual as flags do algoritmo e sua localização serão exibidas.


Utilizando a ferramenta:
![identifydrainageangleissues](https://github.com/raphael3653/help-qgis/blob/main/tutorial/identify-flag-gif/identifydrainageangleissues.gif)

<h3>Identify Drainage Flow Issues</h3><p>Este algoritmo tem como objetivo identificar pontos que possam ter problemas de fluxo de drenagem, como sentidos diferentes.</p><p>Os parâmetros necessários para executar o processo são os seguintes:</p>

Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Input | Camada vetorial | Não | Camada vetorial dos segmentos de drenagem a serem processados.
Identify Drainage Flow Issues Flags | Camada vetorial | Não | A camada na qual as flags do algoritmo e sua localização serão exibidas.

Utilizando a ferramenta:
![identifydrainageflowissues](https://github.com/raphael3653/help-qgis/blob/main/tutorial/identify-flag-gif/identifydrainageflowissues.gif)

<h3>Identify Drainage Loops</h3><p>Este algoritmo tem como objetivo identificar loops em uma camada vetorial, onde um loop é definido como um vetor que se conecta novamente em si mesmo após algum percurso.</p><p>Os parâmetros necessários para executar o processo são os seguintes:</p>

Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Input | Camada vetorial | Não | Camada vetorial dos segmentos de drenagem a serem processados.
Build local cache of the input layer | Booleano | Não | Permite que a camada de entrada seja armazenada localmente.
Identify Drainage Loops Flags | Camada vetorial | Não | A camada na qual as flags do algoritmo e sua localização serão exibidas.

<h3>Identify Duplicated Vertexes</h3><p>Este algoritmo tem como objetivo identificar vértices duplicados em camadas vetoriais do tipo polígono ou linha.</p><p>Os parâmetros necessários para executar o processo são os seguintes:</p>

Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Input Layer| Camada vetorial | Não | Camada vetorial do tipo linha ou polígono a ser processada.
Identify Duplicated Vertexes Flags | Camada vetorial | Não | A camada na qual as flags do algoritmo e sua localização serão exibidas.

<h3>Identify Geometries With Large Vertex Density</h3><p>Este algoritmo tem como objetivo identificar geometrias com alta densidade de vértices.</p><p>Os parâmetros necessários para executar o processo são os seguintes:</p>

Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Input Layer| Camada vetorial | Não | Camadas a serem processadas em busca de vértices próximos.
Processar apenas feições selecionadas | Booleano | Não | Indica se o algoritmo deve ser executado apenas para as feições selecionadas da camada de entrada.
Search Radius| Real | Não | Distância utilizada para determinar a densidade dos vértices.
Identify Geometries With Large Vertex Density Flags | Camada vetorial | Não | A camada na qual as flags do algoritmo e sua localização serão exibidas.

<h3>Identify Multipart Geometries</h3><p>Este algoritmo tem como objetivo identificar geometrias multipartes(agregações ou composições de várias partes geométricas menores) em uma camada vetorial.</p><p>Os parâmetros necessários para executar o processo são os seguintes:</p>

Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Input Layer| Camada vetorial | Não | CCamada de entrada que contém as geometrias a serem verificadas.
Processar apenas feições selecionadas | Booleano | Não | Indica se o algoritmo deve ser executado apenas para as feições selecionadas da camada de entrada.
Identify Multipart Geometries Flags | Camada vetorial | Não | A camada na qual as flags do algoritmo e sua localização serão exibidas.

<h3>Identify Network's Geometry Construction Issues</h3><p>Este algoritmo tem como objetivo identificar seguimentos de linhas em uma rede que possuem pontas soltas, linhas nao segmentadas e linhas desconectadas da rede.</p><p>Os parâmetros necessários para executar o processo são os seguintes:</p>

Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Input layer | Camada vetorial | Não | Camadas do tipo linha a serem processadas em busca de identificar os erros em comparação com os filtros.
Input is a boundary layer | Booleano | Sim | Cria os limites da camada de entrada quando forem usados os filtros opcionais e o parâmetro Geographic Boundary.
Processar apenas feições selecionadas | Booleano | Não | Indica se o algoritmo deve ser executado apenas para as feições selecionadas da camada de entrada.
Search radius | Real | Não | Define a distância que os segmentos de linhas devem estar conectados. Se a camada estiver no sistema de coordenadas geográficas, a unidade de medida será em graus decimais, onde 0.00001 graus decimais ≅ 1 metro.
Linestring Filter Layer | Camada vetorial | Sim | Camada opcional do tipo linha para filtragem em comparação com a camada de entrada.
Polygon Filter Layer | Camada vetorial | Sim | Camada opcional do tipo polígono para filtragem em comparação com a camada de entrada.
Ignore dangle on unsegmented lines | Booleano | Sim | Define se as linhas não segmentadas devem ser ignoradas.
Geographic Boundary | Camada vetorial | Sim | Fronteira geográfica da região (moldura) que servirá como limite.
Identify Network's Geometry Construction Issues Flags | Camada vetorial | Não | A camada na qual as flags do algoritmo e sua localização serão exibidas.

<h3>Identify Polygon Undershoots</h3><p>Este algoritmo tem como objetivo identificar os vértices dos polígonos que estão próximos à camada de referência.
</p><p>Os parâmetros necessários para executar o processo são os seguintes:</p>

Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Input | Camada vetorial | Não | Camada de geometria do tipo polígono a ser processada em busca de vértices próximos à camada de referência.
Processar apenas feições selecionadas | Booleano | Não | Indica se o algoritmo deve ser executado apenas para as feições selecionadas da camada de entrada.
Reference Polygons | Camada vetorial | Não | Camada do tipo polígono que será usada como referência.
Processar apenas feições selecionadas | Booleano | Não | Indica se o algoritmo deve ser executado apenas para as feições selecionadas da camada de reference polygons.
Search radius | Real | Não | Raio de busca para considerar vértices próximo a camada de referência.
Identify Polygon Undershoots Flags | Camada vetorial | Não | A camada na qual as flags do algoritmo e sua localização serão exibidas.

<h3>Identify Small First Order Dangles</h3><p>Este algoritmo tem como objetivo identificar seguimentos de linhas em uma rede, onde o seguimento é um trecho de linha que não está conectado a nenhum outro trecho.
</p><p>Os parâmetros necessários para executar o processo são os seguintes:</p>

Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Input Layer | Camada vetorial | Não | Camadas do tipo linha a serem processadas em busca de identificar segmentos de linhas não conectados a nenhum outro trecho.
Processar apenas feições selecionadas | Booleano | Não | Indica se o algoritmo deve ser executado apenas para as feições selecionadas da camada de entrada.
Minimum size | Real | Sim | Parâmetro onde se define o tamanho mínimo dos segmentos de linhas que serão identificados.
Search radius | Real | Não | Parâmetro onde se define a distância que os segmentos de linhas estão em relação a onde deveriam estar conectados. Onde 0.00001 graus decimais ≅ 1 metro.
Linestring Filter Layers | Camada vetorial | Sim | Camada opcional do tipo linha para filtragem em comparação com a camada de entrada.
Polygon Filter Layers | Camada vetorial | Sim | Camada opcional do tipo polígono para filtragem em comparação com a camada de entrada.
Geographic Boundary | Camada vetorial | Sim | Fronteira geográfica da região (moldura) que servirá como limite.
Identify Small First Order Dangles Flags | Camada vetorial | Não | A camada na qual as flags do algoritmo e sua localização serão exibidas.

<h3>Identify Unmerged Lines With Same Attribute Set</h3><p>Este algoritmo tem como objetivo Identificar linhas que possuam os mesmos atributos em comum, permitindo que elas sejam mescladas em uma única linha.
</p><p>Os parâmetros necessários para executar o processo são os seguintes:</p>

Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Input Layer | Camada vetorial | Não | Camada a ser processada em busca de polígonos pequenos.
Processar apenas feições selecionadas | Booleano | Não | Indica se o algoritmo deve ser executado apenas para as feições selecionadas da camada de entrada.
Fields to ignore | Lista de campos | Sim | Parâmetro onde podem ser selecionados atributos a serem ignorados no processamento.
Ignore virtual fields | Booleano | Sim | Ignora campos dinamicamente existentes na tabela de atributos.
Ignore primary key fields | Booleano | Sim | Ignorar campos de chave primária.
Point Filter Layers | Camada vetorial | Sim | Filtra camadas do tipo ponto que estão conectados às feições selecionadas para evitar a identificação.
Line Filter Layers | Camada vetorial | Sim | Filtra camadas do tipo linha que estão conectados às feições selecionadas para evitar a identificação.
Identify Unmerged Lines With Same Attribute Set Flags | Camada vetorial | Não | A camada na qual as flags do algoritmo e sua localização serão exibidas.


<h3>Verifica a sobreposição de curvas de nível</h3><p>Este algoritmo tem como objetivo identificar curvas de nível que estão sobrepostas.
</p><p>Os parâmetros necessários para executar o processo são os seguintes:</p>

Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Selecionar | Camada vetorial | Não | Camada de curva de nível a ser processada.
Layer com curva de nível | String | Não | Atributo da camada que contém os valores das cotas das curvas de nível.
Atributo que informa a depressão | String | Não | Atributo da camada que indica o tipo de curva de nível (se é uma depressão).
Equidistância | Real | Não | Equidistância entre as curvas de nível em metros.
Process is running inside model | Booleano | Sim | Um parâmetro que indica se o algoritmo está sendo executado dentro de um modelo do QGIS.
Flags | Camada vetorial | Não | A camada na qual as flags do algoritmo e sua localização serão exibidas.

<h3>Verifica o UUID das feições</h3><p>Este algoritmo tem como objetivo identificar e consertar atributos das camadas que contém uuid inválido.
</p><p>Os parâmetros necessários para executar o processo são os seguintes:</p>

Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Camada(s) de entrada | Camada vetorial | Não | Camada(s) a ser(em) processada(s) em busca de UUID inválido.
Nome do atributo | String | Não | Nome do atributo a ser verificado.
Consertar? | Booleano | Sim | Conserta automaticamente o atributo da camada.
Compare only within same layer | Booleano | Sim | Compara o atributo apenas dentro da mesma camada.
Flags | Camada vetorial | Não | A camada na qual as flags do algoritmo e sua localização serão exibidas.

