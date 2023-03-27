## Processos de Identificação

### Identificar Erros na Modelagem do Terreno

Identifica erros nas curvas de nível da região, como cotas incorretas, curvas de nível faltando, interseção de curvas, entre outros.

Os parâmetros do processo são descritos na tabela abaixo, seguindo a ordem em que são apresentados na interface:

## Identificar Ângulos de Construção Incorretos
Identifica vértices de linhas ou polígonos cujos ângulos estão próximos (dentro da tolerância) de 90º, porém, não foram construídos como tal, apontando erro na construção.

Os parâmetros do processo são descritos na tabela abaixo, seguindo a ordem em que são apresentados na interface:

Parâmetro  |Tipo|Opcional|Descrição|
--------- | ------|------|---------|Não|Camada a ser processada em busca de ângulos incorretos.|
Camada de entrada | Camada vetorial|
Processar apenas feições selecionadas | Booleano|
Tolerância angular em graus decimais| Real|
Flags | Camada vetorial|