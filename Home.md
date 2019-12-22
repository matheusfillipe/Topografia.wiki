# Introdução

Essa Wiki representante uma breve tentativa de como instalar e usar o GeoRoad. Todas as possibilidades não foram exploradas, até porque ainda não foram nem testadas, mas essa é pelo menos uma visão básica de como usar o complemento. Apesar da maioria dos screenshots serem do Windows, esse plugin também foi testado para o Linux e provavelmente funciona no OSX (?). 

Se quiser saber mais detalhes do funcionamento do plugin esse [artigo]([GeoRoad.pdf](https://github.com/matheusfillipe/Topografia/files/3991135/GeoRoad.pdf)) pode ajudar: [GeoRoad.pdf](https://github.com/matheusfillipe/Topografia/files/3991135/GeoRoad.pdf). Essa wiki pode ser obtida como pdf aqui:
[GeoRoad_referenciado.pdf](https://github.com/matheusfillipe/Topografia/files/3991574/GeoRoad_referenciado.pdf)

Se quiser relatar algum erro use a página [issues](https://github.com/matheusfillipe/Topografia/issues). Envie o se arquivo de projeto (.zip), explique o que estava tentando fazer e envie as mensagens da aba de logs do GeoRoad no Qgis. Caso for um erro do python (com a aba amarela) copie o erro.

## Conteúdo

**[1. Instalação](https://github.com/matheusfillipe/Topografia/wiki/1.-Instala%C3%A7%C3%A3o)**

**[2. Criar Projeto e Configurar](https://github.com/matheusfillipe/Topografia/wiki/2.-Criar-Projeto-e-Configurar)**

  * [Criando arquivo de projeto](https://github.com/matheusfillipe/Topografia/wiki/2.-Criar-Projeto-e-Configurar#criando-arquivo-de-projeto)
  * [Configurações GeoRoad](https://github.com/matheusfillipe/Topografia/wiki/2.-Criar-Projeto-e-Configurar#configura%C3%A7%C3%B5es-georoad)


**[3. Traçado Horizontal](https://github.com/matheusfillipe/Topografia/wiki/3.-Tra%C3%A7ado-Horizontal)**

  * [Levantamento Topográfico](https://github.com/matheusfillipe/Topografia/wiki/3.-Tra%C3%A7ado-Horizontal#levantamento-topogr%C3%A1fico)
  * [Criando as tangentes](https://github.com/matheusfillipe/Topografia/wiki/3.-Tra%C3%A7ado-Horizontal#criando-as-tangentes)
  * [Estaqueamento](https://github.com/matheusfillipe/Topografia/wiki/3.-Tra%C3%A7ado-Horizontal#estaqueamento)
  * [Criando as tangentes](https://github.com/matheusfillipe/Topografia/wiki/3.-Tra%C3%A7ado-Horizontal#criando-as-tangentes)
  * [Curvas horizontais](https://github.com/matheusfillipe/Topografia/wiki/3.-Tra%C3%A7ado-Horizontal#curvas-horizontais)
  * [Ferramenta de Busca na tabela](https://github.com/matheusfillipe/Topografia/wiki/3.-Tra%C3%A7ado-Horizontal#ferramenta-de-busca-na-tabela)
  * [Sobre o arquivo .zip de projeto](https://github.com/matheusfillipe/Topografia/wiki/3.-Tra%C3%A7ado-Horizontal#sobre-o-arquivo-zip-de-projeto)


**[4. Traçado Vertical (Greide)](https://github.com/matheusfillipe/Topografia/wiki/4.-Tra%C3%A7ado-Vertical-(Greide))**

  * [Obtendo Cotas](https://github.com/matheusfillipe/Topografia/wiki/4.-Tra%C3%A7ado-Vertical-(Greide)#obtendo-cotas)
  * [Definido o Greide](https://github.com/matheusfillipe/Topografia/wiki/4.-Tra%C3%A7ado-Vertical-(Greide)#definido-o-greide)
  * [Tabela do Greide](https://github.com/matheusfillipe/Topografia/wiki/4.-Tra%C3%A7ado-Vertical-(Greide)#tabela-do-greide)
  * [Criando as tangentes](https://github.com/matheusfillipe/Topografia/wiki/3.-Tra%C3%A7ado-Horizontal#criando-as-tangentes)
  * [Tabela Final de Estacas](https://github.com/matheusfillipe/Topografia/wiki/4.-Tra%C3%A7ado-Vertical-(Greide)#tabela-final-de-estacas)

**[5. Seção Tipo](https://github.com/matheusfillipe/Topografia/wiki/5.-Se%C3%A7%C3%A3o-Tipo)**

  * [Definindo a Seção Tipo](https://github.com/matheusfillipe/Topografia/wiki/5.-Se%C3%A7%C3%A3o-Tipo#definindo-a-se%C3%A7%C3%A3o-tipo)
  * [Definido o Greide](https://github.com/matheusfillipe/Topografia/wiki/4.-Tra%C3%A7ado-Vertical-(Greide)#definido-o-greide)
  * [Cálculo de volumes](https://github.com/matheusfillipe/Topografia/wiki/5.-Se%C3%A7%C3%A3o-Tipo#c%C3%A1lculo-de-volumes)
  * [Criando as tangentes](https://github.com/matheusfillipe/Topografia/wiki/3.-Tra%C3%A7ado-Horizontal#criando-as-tangentes)
  * [Exportando Traçado Horizontal](https://github.com/matheusfillipe/Topografia/wiki/5.-Se%C3%A7%C3%A3o-Tipo#exportando-tra%C3%A7ado-horizontal)


**[6. Diagrama de Bruckner](https://github.com/matheusfillipe/Topografia/wiki/6.-Diagrama-de-Bruckner)**

  * [Selecionando o Intervalo de estacas](https://github.com/matheusfillipe/Topografia/wiki/6.-Diagrama-de-Bruckner#selecionando-o-intervalo-de-estacas)
  * [Editando o diagrama](https://github.com/matheusfillipe/Topografia/wiki/6.-Diagrama-de-Bruckner#editando-o-diagrama)

**[7. Modelo Tridimensional](https://github.com/matheusfillipe/Topografia/wiki/7.-Modelo-Tridimensional)**

  * [Visualizando modelo](https://github.com/matheusfillipe/Topografia/wiki/7.-Modelo-Tridimensional#visualizando-modelo)
  * [Extraindo o modelo](https://github.com/matheusfillipe/Topografia/wiki/7.-Modelo-Tridimensional#extraindo-o-modelo)
  * [Sobre o blender](https://github.com/matheusfillipe/Topografia/wiki/7.-Modelo-Tridimensional#sobre-o-blender)

----

