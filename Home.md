<html><body>
<!--StartFragment--><h3>Identificar Ângulos de Construção Incorretos</h3>
<p>Identifica vértices de linhas ou polígonos cujos ângulos estão 
próximos (dentro da tolerância) de 90º, porém, não foram construídos 
como tal, apontando erro na construção.</p>
<p>Os parâmetros do processo são descritos na tabela abaixo, seguindo a ordem em que são apresentados na interface:</p>


Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Camada de entrada | Camada vetorial | Não | Camada a ser processada em busca de ângulos incorretos.
Processar apenas feições selecionadas | Booleano | Não | Indica se o algoritmo deve ser executado apenas para as feições selecionadas da camada de entrada.
Tolerância angular em graus decimais | Real | Não | Indica a diferença máxima, em relação a 90º, que um ângulo pode ter para ser considerado incorreto.
Flags | Camada vetorial | Sim | Camada na qual serão exibidos os flags do algoritmo e seu local.

<!--EndFragment-->
</body>
</html>


<html><body>
<!--StartFragment--><h3>Identificar ângulos fora de limites</h3>
<p>Identifica vértices de feições (polígonos ou linhas) que possuem 
ângulo com vértices consecutivos menores que um limite preestabelecido 
(tolerância).</p>
<p>Os parâmetros do processo são descritos na tabela abaixo, seguindo a ordem em que são apresentados na interface:</p>


Parâmetro | Tipo | Opcional | Descrição
-- | -- | -- | --
Camada de entrada | Camada vetorial | Não | Camada a ser processada em busca de ângulos pequenos.
Processar apenas feições selecionadas | Booleano | Não | Indica se o algoritmo deve ser executado apenas para as feições selecionadas da camada de entrada.
Ângulo mínimo | Real | Não | Indica o ângulo mínimo que pode ser formado por vértices consecutivos de uma feição para que não seja considerado inválido.
Flags | Camada vetorial | Sim | Camada na qual serão exibidos os flags do algoritmo e seu local.


<p><img src="https://raw.githubusercontent.com/wiki/dsgoficial/DsgTools/imagens/7-provedor_de_algoritmos/alg2.png" alt="flags indicadas pelo processo Identificar ângulos fora de limites."></p><!--EndFragment-->
</body>
</html>
