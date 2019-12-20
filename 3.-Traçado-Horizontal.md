# Levantamento Topográfico

Crie um novo arquivo do GeoRoad com esse botão:

![image](https://user-images.githubusercontent.com/24435787/71232552-2a375500-22d1-11ea-89b6-5b50ffa3ce6f.png)

É aconselhável que você crie um pasta específica para ir salvando diverços backups para cada etapa de seu projeto. 

![image](https://user-images.githubusercontent.com/24435787/71232595-54891280-22d1-11ea-9d34-a48b37330a3e.png)
![image](https://user-images.githubusercontent.com/24435787/71232655-8f8b4600-22d1-11ea-91a5-828f11194820.png)

Caso você queira abrir um desses arquivos, use esse botão:

![image](https://user-images.githubusercontent.com/24435787/71232749-f872be00-22d1-11ea-98b0-f5a6a1d25a64.png)

Importe o seu levantamento geográfico (*tiff) para o qgis, lembrando sempre que o projeto do Qgis (*.qgz) e o Projeto do GeoRoad (*zip) são arquivos differentes, portando quando for importado um arquivo novo ao qgis você deve salvar seu projeto. Com relação ao GeoRoad tudo é salvo automaticamente no arquivo zip em uso. Para importar o raster você pode arrastá-lo até o canto direito "layers" do qgis. 

![image](https://user-images.githubusercontent.com/24435787/71233004-f3623e80-22d2-11ea-9ab2-b570c782316c.png)

Para ver o arquivo que você importou, clique com o direito e selecione "aproximar para a camada":

![image](https://user-images.githubusercontent.com/24435787/71233057-273d6400-22d3-11ea-87c7-db20ee9e3baa.png)

Você pode ter a visão de imagens de satélite do Google, que servirá como uma boa referência, com o botão:

![image](https://user-images.githubusercontent.com/24435787/71233172-7d120c00-22d3-11ea-852c-98a5fbee871f.png)

Note que isso carregará uma layer de relevo e uma layer de imagem de satélite. Uma dica para verificar o alinhamento é colocar uma transparência no raster. Para isso dê um duplo clique sobre a layer do raster e na janela que aparecer vá até a aba transparência:

![image](https://user-images.githubusercontent.com/24435787/71233273-e003a300-22d3-11ea-82e3-a5d8c2b200d1.png)

Selecione o valor que achar melhor e clique OK. 

Com o plugin Value tool habilitado, você pode ver os valores das cotas, lembrando que quando mais claro (branco) maior a altitude:

![Screenshot_20191220_025653](https://user-images.githubusercontent.com/24435787/71233456-628c6280-22d4-11ea-8b17-4912df4e26c0.png)

# Criando as tangentes

Qualquer layer vetorial dentro do Qgis pode ser utilizada para definir o traçado horizontal. Isso pode ser um arquivo dxf, shapefile, GeoPackage, postGis, etc... Se esse arquivo possui atributos, como por exemplo um shapfile, e possui a coluna (field, attributo) "Tipo", os valores dessa coluna serão utilizados no estaqueamento do traçado. Tudo que importa é o primeiro caractere desse campo. Se for "T" o elemento geométrico correspondente será considerado como uma tangente. "C" para curva circular e "E" ou "S" para espiral. Letras minúsculas também serão consideradas.

Porém esse arquivo também pode ser criado dentro do próprio qgis e dentro do plugin foi adicionado um atalho para criar esse arquivo. Use o botão indicado:

![image](https://user-images.githubusercontent.com/24435787/71233817-75536700-22d5-11ea-863a-79a8b2902e9f.png)

Nessa serão apresentados todos os traçados que existirem nesse arquivo de projeto (o .zip do GeoRoad). Essa função é útil para dividir o trabalho em partes, porêm não é recomendado mais de 10 traçados por arquivo de projeto já que isso faz com que o plugin demore mais para carregar dados desse arquivo.

Para criar o shapefile de traçado use o botão "Gerar Traçado":

![image](https://user-images.githubusercontent.com/24435787/71233933-da0ec180-22d5-11ea-9f4e-37452c57fb4f.png)

Uma janela para escolher onde salvar esse arquivo aparecerá. Escolha o local e nome que preferir, uma cópia desse arquivo será salva dentro do próprio zip de projeto do GeoRoad quando forem criadas as curvas. Agora você pode definir as tangentes do traçado horizontal. Use o botão indicado, com a layer no modo de edição para criar linhas:

![image](https://user-images.githubusercontent.com/24435787/71234099-789b2280-22d6-11ea-9894-3d79178f7fb2.png)

Clique em um ponto inicial e depois clique no próximo vertice até o fim definindo todas as tangentes. Quando estiver pronto, clique on o botão direito e OK na janela que aparecer. Salve sua Layer e saia do modo de edição:

![image](https://user-images.githubusercontent.com/24435787/71234271-0d9e1b80-22d7-11ea-8151-48998e1f37b7.png)

para melhorar a visibilidade da layer você pode dar duplo clique sobre ela no painel de layers, acessar a aba simbologia e definir a espessura e cor.

Caso pretenda mudar os vertices numericamente, entrando com as coordenadas, ou editando-as, basta habilidar o modo de edição de uma layer e usar a ferramente de edição de vertices:

![image](https://user-images.githubusercontent.com/24435787/71234453-acc31300-22d7-11ea-9d97-09411daadbc0.png)

Com isso pasta clicar sobre o vértice de interesse e colocar os valores desejados no painel "Editor de Vértice" que aparecerá do lado direito. Com isso salve as mudaças e saia do modo de edição.

# Estaqueamento

Volte à janela de edição e use a opção "Novo arquivo de estacas", com layer de traçado estando visível:

![image](https://user-images.githubusercontent.com/24435787/71234538-1b07d580-22d8-11ea-9ea9-bbe54a888b97.png)

As opções padrão deverão servir para um caso inicial. Você deverá escolher um nome para o arquivo de estacas, a layer e uma estaca inicial. Se sua layer possui multiplos atributos, aparecerá uma janela para você escolher qual atributo usar ou se deseja usar todos na sequência mostrada. 

Uma janela de com a tabela aparecerá como a seguir:

![image](https://user-images.githubusercontent.com/24435787/71234686-88b40180-22d8-11ea-96d3-484bd5681253.png)

Ao clicar em uma linha dessa tabela será criada uma layer do tipo ponto e o Qgis aproximará para o ponto correspondente no seu traçado. O botão recalcular serve para recriar essa tabela a partir de outra layer. O botão plotar serve para criar uma layer no com o traçado da tabela. 

Observe que esse poderia ser importada diretamente a partir de um arquivo csv (planilha) assim como o que pode ser extraído a partir do botão Salvar em csv. Para fazer isso, na janela de lista de arquivos de estacas, use o botão Abrir Csv:

![image](https://user-images.githubusercontent.com/24435787/71234915-4939e500-22d9-11ea-931b-282b9b873695.png)

Observe também que, após fechar a janela com a tabela já existe o seu arquivo na lista.

# Curvas horizontais

Dentro da tabela de horizontais, as curvas são definidas com o botão curvas. Com ele uma nova janela irá abrir e a layer será armazenada no arquivo de projeto.

![image](https://user-images.githubusercontent.com/24435787/71235379-c4e86180-22da-11ea-9322-8fa09269a31c.png)

Nessa janela você poderá escolher o vértice (PI) para adicionar a curva, o tipo de curva, o raio e o comprimento. 
O botão desenhar serve para criar uma layer com a curva para visualizar o que está sendo calculado. O botão salvar aplica a curva ao desenho/layer do traçado. 

O botão gerar todas irá usar os mínimos recomendados para o tipo de curva escolhido e aplicar para todos os vértices, arrendodando o comprimento para cima sendo multiplo do espaçamento entre as estacas escolhido nas configurações. Isso só será salvo nos vertices que ainda não possuem curvas salvas. Se quiser recomeçar use o botão apagar todas. Essa layer é salva dentro do arquivo zip de projeto do GeoRoad como "id"+".zip". 

Depois que todas as curvas estiverem adicionadas, use o botão calcular para recalcular o estaqueamento na tabela de horizontais. O botão visualizar mostra o vértice em questão na tabela.

![image](https://user-images.githubusercontent.com/24435787/71235725-bcdcf180-22db-11ea-856f-c2f84ab622c4.png)


# Ferramenta de Busca na tabela

![image](https://user-images.githubusercontent.com/24435787/71235779-eeee5380-22db-11ea-8238-003e09252616.png)

A ferramenta de busca indicada funciona como um ComboBox e entrada de texto ao mesmo tempo que já vem com os pontos de interesse por padrão. O texto que você escrever nela será busca na coluna que estiver selecionada na tabela. Assim, para navegar pelas estacas intermediárias clique em qualquer linha na coluna de descrições (segunda coluna) e use o scrool para baixo nesse ferramenta:

![image](https://user-images.githubusercontent.com/24435787/71235932-56a49e80-22dc-11ea-84ed-3c4ab4b6e708.png)

Se quiser buscar por algum número de estaca, qualquer valor, clique na coluna onde esse valor estará (por exemplo em qualquer célula da primeira coluna se for uma estaca), apague tudo que estiver e digite a busca nessa caixa.

# Sobre o arquivo .zip de projeto

Você pode descompactar o arquivo zip de projeto para obter o traçado horizontal no formato geoPackage e o banco de dados que o programa usa. O banco de dados pode ser visualizado e alterado facilmente com esse programa: [https://sqlitebrowser.org/dl/](https://sqlitebrowser.org/dl/)

Outros arquivos contidos nesse projeto são um config.json, que é serve como um failback para salvar as configurações do projeto, o arquivo .bruck que também é um json com a tabela do diagrama de bruckner e os diversos intervalos criados, e o arquivo .prism que é um python pickle contendo todo o prismoide de projeto. Esse ultimo é o mais pesado desses arquivos. 

Pode ser perigoso aceitar projetos zip de estranhos já que o formato pickle é inseguro e pode permitir a execução arbritária de código se for maliciosamente modificado. A intenção de utilizar esse formato nesse complemento é para não ter que recalcular o prismoide toda vez que precisar abri-lo, já que não seria fácil de implementar a estrutura de dados em um banco de dados convencional.




















