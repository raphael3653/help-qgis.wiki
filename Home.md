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

<h4>Exemplos de uso : </h4>

<h5>Modelagem EDGV213 na escalada de 1:50000
<p>
<ol>
      <li><b>Input contour layer &rarr; </b>rel_curva_nivel_l</span>
      <li><b>Campo de valor da cota &rarr; </b>cota</span>
      <li><b>Tolerância &rarr; </b>20</span>
      <li><b>Camada de limite geográfico &rarr; </b>aux_moldura_a</span>
</ol>

<h4>Exemplos de Flags : </h4>

![teste]("C:\Users\ensino\Desktop\tutorial\identify-flag\identifyTerrainModelErrorsAlgorithm-point-exemple1-errado.png")

<!--EndFragment-->
</body>
</html>