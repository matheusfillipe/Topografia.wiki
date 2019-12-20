# Criando arquivo de projeto

Quando tiver o plugin instalado, será necessário criar dois arquivos para iniciar o projeto. O promeiro é o arquivo de projeto do Qgis (.qgz). Esse armazenará as diversas layers de interece. Use Ctrl+N ou o botão novo:

![image](https://user-images.githubusercontent.com/24435787/71231471-e2aeca00-22cc-11ea-89cd-5ca3cc79228e.png)

Isso criará um projeto vazio do Qgis. É uma boa ideia salvá-lo em um caminho que você lembre (Ctr+S ou Projeto -> Salvar). O primeiro passo agora é configurar a CRS do projeto. Você deve usar a mesma CRS que o seu levantamento topográfico possui. No meu caso vou escolher SIRGAS 2000:

![image](https://user-images.githubusercontent.com/24435787/71231542-273a6580-22cd-11ea-9fd4-056e1b5a13da.png)

![image](https://user-images.githubusercontent.com/24435787/71231760-fdce0980-22cd-11ea-9253-b116a0ecc753.png)

# Configurações GeoRoad

Você já pode entrar com os dados gerais do projéto geométrico de Estradas a partir do botão indicado:

![image](https://user-images.githubusercontent.com/24435787/71231892-7f259c00-22ce-11ea-9057-f9c0ba346b9c.png)

Essas configurações serão salvas no arquivo do Qgis e serão as mesmas para todo arquivo de projeto do GeoRoad que for aberto nesse arquivo do Qgis. 

![image](https://user-images.githubusercontent.com/24435787/71231912-995f7a00-22ce-11ea-9dd1-1d4240d60160.png)

Nessa janela a primeira Coisa a ser escolhida é a classe do projeto. Com isso a velocidade será ajustada para pista ondulada, mas esse valor pode ser alterado. Ele será utilizado no cálculo das curvas horizontais. Os intervalos de inclinações serão utilizados na parte do perfil vertical. 

O espaçamento horizontal é a largura de terreno a ser considerada de cada lado a partir do eixo. Esse valor não afeta na performance do programa, porém qualto maior o número de pontos a serem considerados ao longo dessa largura mais lento ficará o processo de definir a seção transversal, calcular volumes, exportar o projeto e calcular o Diagrama de Bruckner. O Nº de pontos define essa resolução do terreno, que nada mais é que o número de pontos igualmente espaçados e incluindo um ponto no eixo para extrair e, ou, interpolar os valores das cotas do terreno na seção transversal. 

O CheckBox "Interpolar rasters" está ativado por padrão é recomendado para levantamentos topográficos (arquivos geotiff (*.tiff)) com baixa resolução, ou seja, um número muito grande de metros por pixel. Com essa opção ativada os valores das cotas são sempre interpolados com base na distância ao centro dos 4 pixels mais próximos do ponto de interesse. Com essa opção desabilidata é utilizado o valor do pixel sob o ponto.

Outros dado de importância é a distância entre as estacas, que é por padrão 20. Caso houverem pontos de transição, inicio ou fim de curvas verticais ou horizontais, ou qualquer estaca intermediário nas tabelas do GeoRoad que tenha menos de uma estaca de distância uma da outra, o calculo de progressivas e a numeração das estacas pode dar errado. Nesse caso esse valor deve ser reduzido com o custo de performance com tabelas maiores e mais estacas.

O EMAX é a máxima taxa de superelevação admissível em m/m.

Quando estiver tudo configurado, clique no botão save.

