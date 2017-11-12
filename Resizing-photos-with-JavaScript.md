Redimensionamento de Imagens PNG/JPEG (JavaScript)

>Alicações web que possuem a possibilidade de armazenamento e recuperação de arquivos devem possuir um cuidado especial por parte do desenvolvedor. Muitas vezes devemos garantir um tempo de resposta satisfatório (loading) e ao mesmo tempo gerenciar de forma racional a utilização do espaço ocupado pela base de dados. Nesse contexto específico irei abordar a ideia de uma simples aplicação que realiza o armazenamento de arquivos de foto. Como o upload é realizado de maneira livre pelo usuário, fotos de diversos formatos, resoluções e tamanhos podem ser selecionadas para arquivamento. Dessa forma por questões de eficiência e limitação de espaço fisíco em disco, deve-se limitar de alguma forma o padrão máximo aceitável para um arquivo desse tipo. Esse padrão pode ser baseado em tamanho físico (em bytes) ou na própria dimensão do arquivo (resolução). Esse último é de longe o mais utilizado e será o foco neste pequeno exemplo.

>Nesse contexto, o algoritmo apresentado para essa aplicação hipotética aceita apenas arquivos com 640 px ou menos de largura. Caso o arquivo não atenda a esse padrão, o mesmo é automaticamente redimensionado para 640 x 480 px; O código abaixo é responsável pela leitura e análise da string que representa o arquivo de foto.

`var reader = new FileReader();`
`//load of file`
`reader.onload = $('input[type=file]')[index].files;`
`var img = new Image();`
`img.src = reader.onload[0].result;`
`img.onload = function () {`
    `if (img.width > 640) {`
        `let newHeight = (this.height / this.width) * 640;`
        `img = imageToDataUri(this, 640, newHeight);`
        `alert('Your photo has been resized!')`
    `}`
    `else {`
        `img = reader.onload[0].result;`
    `}`
`}`

