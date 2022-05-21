Welcome to the buscarcep wiki!
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sprint 04 - JSAssicrona JavaScript</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <h1>Consultar CEP</h1>
    <div id="app">
    <div class="barra_busca">
        <imput type="text" placeholder="digite seu cep" id="cep">
        <button id="consulta" onclick="searchUser()">Buscar</button>
        </div>
        <div class="endereco">
        <imput type="text" id="rua" disable>
        <imput type="text" id="bairro" disable>
        <imput type="text" id="cidade" disable>
        <imput type="text" id="estado" disable>
        </div>
    </div>
</body>
<script src="https://unpkg.com/axios/dist/axios.min.js"></script>
<script src=""JSAssicrona.js></script>
</html>




var imputElement = document.querySelector('#cep')

//fuction para pesquisar o cep"
function searchUser(){
    axios.get('https://viacep.com.br/ws/$(imputElement.value)/json/')
    .then(res => {
        document.getElementById(rua).value = res.data.logradouro
        document.getElementById('bairro').value = res.data.bairro
        document.getElementById('cidade').value = res.data.localidade
        document.getElementById('estado').value = res.data.uf
    })
    .catch(() => {
        alert('o cep $(imputElement.value) não existe!');

})
}