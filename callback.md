---
title: Autorização
---
# Autorização

<p id="msg">Concluindo a autorização...</p>
<script>
var m=document.getElementById("msg");
var c=new URLSearchParams(location.search).get("code");
if(c){fetch("http://localhost:8765/auth",{method:"POST",headers:{"Content-Type":"application/json"},body:JSON.stringify({code:c})}).then(function(r){return r.json()}).then(function(d){if(d.ok){m.textContent="Conta conectada. Abrindo o painel...";location.href="publicar.html"}else{m.textContent="Erro: "+(d.erro||"falha")}}).catch(function(){m.textContent="Servidor local desligado. Abra o programa do canal e recarregue esta página."})}
else{m.textContent="Autorização concluída. Você pode fechar esta página."}
</script>
