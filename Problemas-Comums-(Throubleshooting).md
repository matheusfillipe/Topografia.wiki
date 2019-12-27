# Não consigo adicionar as layers no GeoRoad

Garanta que a layer está visível no Qgis, com o ícone do olho em branco:

![image](https://user-images.githubusercontent.com/24435787/71494718-f8217800-2827-11ea-88af-58626204d7e5.png)

# O Georoad está muito lento

* O recomendável para maior eficiência é que se o projeto em traçados com até 20 ou 30 Km de comprimento.

* A opção de interpolar rasters pode fazer a extração de cotas para formar o perfil vertical e seção tipo ligeiramente mais lenta. O ideal é reduzir o número de pontos para a formação do terreno da seção tipo. A largura do terreno não afeta o desempenho.

* Nas interfaces e perfil vertical, seção tipo e diagrama de bruckner quanto mais carregadas as interfaces, ou seja, mas vértices existirem, mais curvas e indicadores, mais lento fica o processamento.


# Malha com Nó

![Screenshot_20191226_030948](https://user-images.githubusercontent.com/24435787/71461050-2d2cbc80-278d-11ea-9d3b-037bbd73c0e9.png)

Esse problema pode acontecer quando você usou a função de gerar as curvas horizontais com transição automaticamente. Provavelmente uma das curvas tem parte circular com comprimento 0 (2*Ls>D). Neste caso os azimutes do trecho circular estão incorretos nessa estaca. De qualquer forma, a causa desse problema sempre será azimutes calculados incorretamente devido a um trecho incorreto.

# Cotas e Greides zerados na tabela de interseção

Isso geralmente ocorre quando existem estacas intermediárias consecultivas:

![image](https://user-images.githubusercontent.com/24435787/71494444-1dad8200-2826-11ea-87bb-bbf4fe0805f8.png)

Como isso não é ideal em um projeto não foi considerado na construção do programa. A solução é reduzir o espaçamento entre as estacas ou modificar as curvas de modo que haja pelo menos uma estaca inteira entre elas:

![image](https://user-images.githubusercontent.com/24435787/71494510-7a10a180-2826-11ea-88e0-0e625ebd7c64.png)

# O traçado horizontal em dxf possue espaços vazios

Aumente a profundidade na hora de extraí-lo. Esse valor deve ser maior que a diferença entre a menor e maior cota do seu greide.

![image](https://user-images.githubusercontent.com/24435787/71495921-1179f280-282f-11ea-9374-7b5342bbee64.png)

# O visualizador 3D não mostra nada além de uma tela escura

Tente afastar o zoom com o scrool do mouse ou rodar a visão arrastando o botão esquerdo para ver o modelo. Isso pode acontecer dependendo da orientação de seu traçado. Caso não funcionar tente reiniciar o Qgis.

