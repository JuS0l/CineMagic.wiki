## Tela Inicial

<img src = "https://github.com/user-attachments/assets/fdee056d-6c23-48a5-8233-0712afb1bc8e" width = "360px" height = "800px"/>

- Aqui temos a tela inicial, que será uma tela de abertura com as cores e logo da aplicação, que durará alguns segundos até transitar para a tela de menu da aplicação.

- **Widgets utilizados**:

**Image:** Para representar o logotipo no centro da tela (Obs: o logotipo e o nome do aplicativo serão imagens)

## Tela de Menu

<img src = "https://github.com/user-attachments/assets/b20c7a77-aa58-4102-97cf-dfdc56edbf61" width = "360px" height = "800px"/>    

- Já aqui, temos a tela de menu que aparecerá logo após a tela inicial, sendo a tela que fala sobre o gênero principal da aplicação, podendo ser acessada também pelo primeiro ícone da barra de navegação superior, essa tela contém o título do gênero, sendo ele “Fantasia”, junto com uma descrição sobre o gênero dentro do cinema. Logo abaixo da descrição, temos os principais atores e atrizes do gênero Fantasia, e os diretores que dirigiram filmes marcantes, juntos dos respectivos filmes, englobando caraterísticas gerais nessa página, sobre todo este gênero cinematográfico.

- **Widgets utilizados**:

**Column:** para alinhar as informações, de maneira vertical.

**Text:** Utilizada em elementos como a descrição e os autores e diretores gerais.

**Button:** utilizado nos botões presentes na barra de navegação superior. 

**AppBar:** Utilizado para a barra de navegação superior, como  botões para a navegação de tela. 

**SingleChildScrollView:** Utilizado para permitir que a tela seja rolável e haja mais texto verticalmente.

**Icon:** Utilizados na appbar e outros elementos visuais da página.

## Tela Cinema Nacional

<img src = "https://github.com/user-attachments/assets/2acc03a1-1de1-4eac-bf79-6d80bb1235d8" width = "360px" height = "800px"/>

- Essa tela fala sobre o gênero fantasia e seus filmes dentro do cinema Nacional, sendo acessada pelo segundo ícone da barra de navegação superior, com uma descrição geral sobre o cinema nacional em relação aos filmes de fantasia e suas características, uma breve descrição da linha do tempo desses filmes nacionais do gênero, com fases e produções típicas por período, além de uma fileira de filmes nacionais com o tema do app, abaixo da linha do tempo, que ao serem clicados, irão redirecionar para a página de descrição dos filmes.

- **Widgets utilizados**

**Column:** para alinhar as informações, de maneira vertical. 

**Text:** Utilizada em elementos como a descrição do cinema nacional e linha do tempo. 

**Button:** utilizado nos botões presentes na barra de navegação superior.  

**AppBar:** Utilizado para a barra de navegação superior, como  botões para a navegação de tela.  

**SingleChildScrollView:** Utilizado para permitir que a tela seja rolável e haja mais texto verticalmente. 

**Icon:** Utilizados na appbar e outros elementos visuais da página. 

**Row:** Para alinhar os filmeshorizontalmente em fileiras.  

**listView:** permite que o arquivo seja mais longo, permitindo a rolagem do arquivo de filmes. 

**Image:** utilizada para definir a imagem que será utilizada no carrossel e na capa dos filmes. 

**Button:** Utilizados para clicar nos filmes em destaque.

## Tela Filmes

<img src = "https://github.com/user-attachments/assets/aa5bc2ca-bb68-468f-9d3a-1600a7421960" width = "360px" height = "800px"/>

- Essa é a tela dos filmes, que exibirá os filmes alinhados horizontalmente, em fileiras que estarão alinhadas em colunas, com o título de cada fileira de exibição acima, e duas setas de ida e volta para controlar o movimento das fileiras. Acima da grade de filmes, temos uma barra de pesquisa que servirá para encontrar filmes que estão no app, além de uma barra de navegação superior que possui 3 ícones, presente em todas as telas além da tela de abertura, sendo o primeiro para a tela descritiva do gênero Fantasia como tema do app, o segundo ícone direciona para uma tela sobre o gênero escolhido dentro do mercado nacional, e o terceiro que expõe os filmes do app em formato de grade, com barra de pesquisa. Sendo que a página serve como exposição dos filmes disponíveis, e é acessada ao clicar no último ícone da barra. Ao clicar em qualquer filme, iremos para a página de descrição do filme específico.

- **Widgets utilizados**

**Container:** Para agrupar elementos visuais, como os filmes e outros elementos. 

**Row:** Para alinhar os filmes horizontalmente em fileiras. 

**listView:** permite que o arquivo seja mais longo, permitindo a rolagem do arquivo de filmes. 

**Coluna:** para alinhar as fileiras de filmes uma em cima da outra, de maneira vertical. 

**gridView:** para organizar os filmes em formato de grade, comum em aplicativos e streamings. 

**Image:** utilizada para definir a imagem que será utilizada na capa dos filmes em destaque. 

**Text:** Utilizado em elementos como o nome dos filmes. 

**Button:** utilizado nos botões presentes na barra de navegação superior. 

**AppBar:** Utilizado para a barra de navegação superior, como o nome do aplicativo, barra de pesquisa e botões para a navegação de tela. 

**SingleChildScrollView:** Utilizado para permitir que a tela seja rolável e haja mais arquivos de filmes verticalmente. 

**TextField:** Utiliza um campo para inserir o texto, usado no elemento da barra de pesquisa. 

**Icon:** Utilizados em ícones como a lupa da barra de pesquisa, setas usadas e outros elementos visuais da página.

## Tela DescriçãoFilme

<img src = "https://github.com/user-attachments/assets/0b7f5b8d-8c34-40c5-8294-3db0a57f5e49" width = "360px" height = "800px"/>

- Essa página é da descrição dos filmes selecionados, que será acessada quando clicado em qualquer filme disponível na tela de filmes ou na tela do cinema nacional, mostrando a barra de navegação superior presente nas telas, o nome do filme e o ano de lançamento, a imagem/capa logo abaixo, a sinopse do filme de fantasia, um link redirecionando para um trailer do filme no Youtube, sendo isso navegação externa, e com mais informações do filme abaixo, como a direção, os roteiristas e os principais atores do filme de fantasia escolhido.

**Widgets utilizados**

**Column:** para alinhar a sinopse e as informações, junto com a imagem, de maneira vertical.

**Image:** utilizada para definir a imagem que será utilizada na descrição do filme escolhido.

**Text:** Utilizada em elementos como o título e a sinopse.

**Button:** utilizado nos botões presentes na barra de navegação superior. 

**AppBar:** Utilizado para a barra de navegação superior, como  botões para a navegação de tela. 

**SingleChildScrollView:** Utilizado para permitir que a tela seja rolável e haja mais texto verticalmente.

**Icon:** Utilizadosna appbar e outros elementos visuais da página.

**Container:** Para agrupar elementos visuais, como os textos e outros elementos.
