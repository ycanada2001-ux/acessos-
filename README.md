<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<title>Acesso de Companhias</title>
 
<style>
body {
    font-family: Arial;
    background: #f4f4f4;
    padding: 20px;
}
 
h2 {
    text-align: center;
}
 
#busca {
    width: 100%;
    padding: 10px;
    margin-bottom: 20px;
}
 
.card {
    background: white;
    margin: 10px 0;
    padding: 10px;
    border-radius: 8px;
    box-shadow: 0 0 5px rgba(0,0,0,0.2);
}
 
button {
    margin: 5px;
    padding: 5px 10px;
    cursor: pointer;
}
</style>
</head>
 
<body>
 
<h2>Sistema de Companhias</h2>
 
<input type="text" id="busca" placeholder="Buscar...">
 
<div id="lista"></div>
 
<script>
 
const companhias = [
    {nome:"Sompo", url:"https://www.sompo.com.br", login:"CR0998523", senha:"Rodobens@2"},
    {nome:"Rodobens", url:"https://www.rodobens.com.br", login:"login_rodobens", senha:"senha_rodobens"},
    {nome:"Porto Seguro", url:"https://www.portoseguro.com.br", login:"32845365829", senha:"Novasenha@27"},
    {nome:"Swiss Re", url:"https://corsobr.swissre.com/", login:"natalia.mulati@rodobens.com.br", senha:"R@dobens16032026"},
    {nome:"Tokio", url:"https://portalparceiros.tokiomarine.com.br/group/portal-corretor", login:"32845365829", senha:"Rodobens@13042026"}
];
 
function renderLista() {
    const termo = document.getElementById("busca").value.toLowerCase();
    const lista = document.getElementById("lista");
    lista.innerHTML = "";
 
    companhias.forEach(c => {
        if (c.nome.toLowerCase().includes(termo)) {
 
            const div = document.createElement("div");
            div.className = "card";
 
            div.innerHTML = `
                <b>${c.nome}</b><br>
                Login: ${c.login}<br>
                <button onclick="window.open('${c.url}')">Entrar</button>
                <button onclick="copiar('${c.login}')">Copiar Login</button>
                <button onclick="copiar('${c.senha}')">Copiar Senha</button>
            `;
 
            lista.appendChild(div);
        }
    });
}
 
function copiar(texto) {
    navigator.clipboard.writeText(texto);
    alert("Copiado!");
}
 
document.getElementById("busca").addEventListener("keyup", renderLista);
 
renderLista();
 
</script>
 
</body>
</html>
 
