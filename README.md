CSS+html


CSS

elemento{
    propriedade: valor  /* estrutura inicial */
}



p{
    color: rgb(12, 22, 156); 
} 

h1{
    color: lightskyblue; /*nome da cor */
    color: #ff0000;
    color: rgb(248, 0, 0);
    color: rgba(255, 0, 0, 0.404);
}
/* tarbalhando com fontes */

h1 {
    font-size: 100px; /* define o tamanho da font*/
    font-weight: lighter; /* espesura da font*/ 
    /*ligter deixa o texto mais fino*/

    font-weight: bold; 
    /*bold deixa mais definido*/

    font-weight: 900; /* (100) super fino */


}
p{ 
    line-height: 100px; /* espaçamaneto entre as linahs */
    font-family: "Bebas Neue", sans-serif;
    
}

button{
    /* padding: 40px 30px 50px 0px;  emcima,direita,embaixo esquerda*/
    
    /* padding: 20px 60px; */
    /* primeiro cima embbaixo  */
    /* segundo direita e esquerda */
/* 
    border: 5px double gold;

    margin: 50px; */

}


.senai{
    color: red;
}
 
.box{
    padding:´200px
    width: 200px; /* define a largura do elemento*/
    height: 100px; /* altura*/
    background-color: blue; /* cor de fundo*/
    border: 3px solid red;
    margin: 200px;
    box-sizing: border-box /* ele garante que o elemento tenha uma altura e espesura*/
}

html
<!DOCTYPE html>
<html lang="br">

<head>
    <link rel="stylesheet" href="./style.css">
</head>

<body>
    <p class="senai">paragrafo 1</p>
    <p class="senai">paragrafo 2</p>
    <p class="senai">paragrafo 3</p>
    <p>pargrafo</p>
    <p>pargrafo</p>
    
    <div class="box">caixa</div>
</body>

</html>

