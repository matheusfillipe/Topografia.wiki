# Obtendo Cotas

As cotas do terreno ao longo do Traçado Horizontal definido serão obtidas a partir do arquivo GeoTiff. Esses valores preencherão a coluna Cota da tabela de horizontais e selecione a layer do tipo raster. Só aparecerão como opção as layers que estiverem visíveis.

![image](https://user-images.githubusercontent.com/24435787/71267459-58e11a00-2329-11ea-949a-cab1f967715f.png)

No fim desse processo a coluna de cotas estará preenchida. Caso você altere as curvas horizontais ou as tangentes, todo o processo deverá ser feito a partir desse ponto. Assim é uma boa hora de salvar um backup. Você pode sempre salvar uma nova cópia do arquivo de projeto com o terceiro botão:

![image](https://user-images.githubusercontent.com/24435787/71267611-cee58100-2329-11ea-81bf-9a74ad807d9a.png)

Basta escolher um nome e caminho e o GeoRoad vai passar a trabalhar a partir desse arquivo.

![image](https://user-images.githubusercontent.com/24435787/71267684-06542d80-232a-11ea-88de-ca92c0426af3.png)

![image](https://user-images.githubusercontent.com/24435787/71267719-1835d080-232a-11ea-8b44-85b8ae53b80c.png)

# Definido o Greide

Use o botão Perfil de trecho na janela da tabela de horizontais. Se suas cotas já estiverem preenchidas, uma janela como a seguinte irá aparecer:

![image](https://user-images.githubusercontent.com/24435787/71267887-6e0a7880-232a-11ea-84ff-1cb492e9fd6f.png)

A linha em vermelho indica a rampa de inclinação máxima, o que é calculado com o botão "Calcular Rampa máxima" na barra superior. Vértices indicados por círculos azuis são vértices salvos e tenderão a voltar para sua posição inicial. Vértices indicados por quadrados são novos. Ế possível alterar a escala do desenho arrastando sobre ele com o botão direito do mouse. Os pontos preenchidos com azul representam as estacas na cota do terreno. Para mover a visão arraste com o botão do meio do mouse. O eixo horizontal representa a distância progressiva e o vertical as cotas.

Por padrão estarão dois vertices posicionados nas extremidades e na cota do terreno e o desenho preencherá todo o espaço da janela. Você pode adicionar mais vértices clicando. Quando mais carregado o desenho ficar mais pode demorar para adicionar um novo vértice após o clique. Para remover um vértice clique com o botão direito sobre ele e escolha "remover vértice". Você pode definir as posições aproximadas dos vértices arrastando-os e verificando as distâncias de corte ou aterro com o botão "Distâncias" na barra superior. O segredo aqui é deixar os vértices das extremindades (ou os vértices salvos) a serem definidos por último.

![image](https://user-images.githubusercontent.com/24435787/71268455-c7bf7280-232b-11ea-81ac-e649c72b5c04.png)

Clicando com o botão direito sobre uma rampa você uma janela para definir o posicionamento dos vértices aparecerá:

![image](https://user-images.githubusercontent.com/24435787/71268644-271d8280-232c-11ea-9601-9b4f17e33179.png)

Nessa janela podem ser definidas as cotas dos vértices anterior ou posterior a rampa, a inclinação da rampa e seu comprimento. Isso é ultil para caso exista uma rampa com a inclinação maior que a desejada ou para colocar valores manualmente no greide. Quando estiver finalizado use o botão "Calcular rampa máxima" para verificar a velocidade recomendada para o tipo de projeto.

Para definir as curvas verticais (elementos de transição), clique com o botão direito sobre um vértice e escolha "Editar vértice":

![image](https://user-images.githubusercontent.com/24435787/71268911-bfb40280-232c-11ea-86a6-51714af47476.png)

Essa janela mostra os principais parâmetros para a criação de curva vertical no formato de uma parábola. Basicamente vocẽ deve alterar o valor do Lutilizado para mudar o comprimento da curva e salvar para armazenar essa informação. O valor mínimo já será adotado por padrão. Essa interface também detectará se existe a interseção de curvas verticais ou se a velocidade recomendada para a curva é menor que a de projeto.

![image](https://user-images.githubusercontent.com/24435787/71269229-9d6eb480-232d-11ea-9ed4-abc3c5cb91ab.png)

Repita esse processo para todas as curvas:

![image](https://user-images.githubusercontent.com/24435787/71269351-db6bd880-232d-11ea-83f4-156195ad2126.png)

Você poderá mudar de vértice usando as setas do teclado numérico ou diretamente pelo ComboBox na parte superior. O botão aproximar simplesmente dá um Zoom para o vértice selecionado, então se estiver perdido, tire o zoom com o botão escala -> restaurar zoom, na janela principal, de depois use a função aproximar da janela "Modificar Curva Vertical".

![image](https://user-images.githubusercontent.com/24435787/71269127-51237480-232d-11ea-989b-3df5460ef361.png)


Para armazenar essas informações, feche a janela do perfil vertical e clique em sim no diálogo que aparecer. Caso tiver mudado alguma curva horizontal ou trehco do traçado horizontal, o greide será ajustado automaticamente para caber dentro da distância definida, porém você deverá abrir a janela do perfil vertical para isso. Geralmente pode ser necessário redefinir todo o greide e isso pode ser feito com o botão apagar na parte superior.


# Tabela do Greide

Agora com o greide com curvas definido, é necessário calculara tabela do greide com curvas verticais. Feche a tabela Horizontal e abra o arquivo de estacas com o botão "Abrir Verticais":

![image](https://user-images.githubusercontent.com/24435787/71269647-9bf1bc00-232e-11ea-817f-9af953b68476.png)


A tabela de estacas com curvas verticais será gerada:

![image](https://user-images.githubusercontent.com/24435787/71269709-baf04e00-232e-11ea-8c05-9cbdf9823d1d.png)


Todas as tabelas no programa funcionam do mesmo geito com relação à busca. Outra coisa que pode ser interessante é a possibilidade de colar essa tabela diretamente em uma planilha do excel. Ctrl+A seleciona todos os valores, clique no nome de uma coluna ou linha para selecioná-la e para selecionar multiplos items segure o botão Ctrl. Para exportar um arquivo csv diretamente, use o botão "Exportar csv".

O botão recalcular serve para recalcular essa tabela caso houverem alterações no traçado ou no greide. Já é possível exportar o traçado vertical com o botão Exportar Greide. Isso irá gerar um arquivo dxf com as estacas da tabela de verticais:

![image](https://user-images.githubusercontent.com/24435787/71270310-07885900-2330-11ea-9c53-e316fa3fdfa3.png)

# Tabela Final de Estacas

A tabela de interseções, que é a junção da tabela horizontal com a tabela do greite, é gerada com o botão "Tabela De interseção". Isso irá juntar as duas tabelas em uma só:


![image](https://user-images.githubusercontent.com/24435787/71270401-3999bb00-2330-11ea-85de-2d2f7b90048c.png)


A coluna cota representa o terreno enquando greide o traçado vertical presente na tabela de verticais. Essa tabela também irá aproximar da estaca pelo visualizador do qgis se você clicar em uma linha.









 

