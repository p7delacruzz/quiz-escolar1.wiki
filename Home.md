<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<title>Quiz - Mudança de Atitude</title>
<style>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    color: #fff;
    background: black;
}
.container {
    padding: 20px;
    max-width: 500px;
    margin: 30px auto;
    background: #333;
    border-radius: 10px;
    border: 3px solid darkred;
}
h1 {
    color: darkred;
    text-align: center;
    margin-bottom: 20px;
}
.question {
    margin-bottom: 20px;
    background: #000;
    padding: 15px;
    border-radius: 8px;
    border: 2px solid darkred;
}
.question h2 {
    color: #ffcccb;
    margin-bottom: 10px;
    font-size: 1.1em;
}
label {
    display: block;
    margin-bottom: 10px;
    padding: 10px;
    background: #555;
    border-radius: 5px;
    cursor: pointer;
    transition: background 0.3s ease;
}
label:hover {
    background: #666;
}
input[type="radio"] {
    margin-right: 10px;
}
button {
    display: block;
    margin: 20px auto;
    padding: 10px 20px;
    background: darkred;
    color: #fff;
    font-weight: bold;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    transition: background 0.3s ease;
}
button:hover {
    background: red;
}
.result {
    margin-top: 20px;
    padding: 20px;
    background: #000;
    border-radius: 10px;
    border: 3px solid darkred;
    color: #ffcccb;
    font-size: 1.2em;
    text-align: center;
}
.buy {
    display: none;
    margin-top: 20px;
    text-align: center;
}
.buy a {
    padding: 15px 30px;
    background: darkred;
    color: #fff;
    font-size: 1.2em;
    text-decoration: none;
    border-radius: 8px;
    font-weight: bold;
    transition: background 0.3s ease;
}
.buy a:hover {
    background: red;
}
</style>
</head>
<body>

<h1>Quiz - Mudança de Atitude</h1>

<div class="container">
    <!-- Perguntas -->
    <div class="question">
        <h2>1️⃣ Por que você quer mudar?</h2>
        <label><input type="radio" name="q1" value="0"> Apenas pra ninguém me dar bronca</label>
        <label><input type="radio" name="q1" value="1"> Porque preciso focar pra vencer na vida</label>
        <label><input type="radio" name="q1" value="2"> Porque cansei de fazer a mesma coisa</label>
    </div>

    <div class="question">
        <h2>2️⃣ Na hora da aula você...</h2>
        <label><input type="radio" name="q2" value="0"> Conversa o tempo todo</label>
        <label><input type="radio" name="q2" value="1"> Tenta focar, apesar das dificuldades</label>
        <label><input type="radio" name="q2" value="2"> Presta total atenção</label>
    </div>

    <div class="question">
        <h2>3️⃣ Como você reage às críticas?</h2>
        <label><input type="radio" name="q3" value="0"> Fico na defensiva</label>
        <label><input type="radio" name="q3" value="1"> Ouço pra refletir</label>
        <label><input type="radio" name="q3" value="2"> Agradeço pra usar como aprendizado</label>
    </div>

    <div class="question">
        <h2>4️⃣ Que futuro quer pra você?</h2>
        <label><input type="radio" name="q4" value="0"> Apenas me formar</label>
        <label><input type="radio" name="q4" value="1"> Uma carreira melhor que a média</label>
        <label><input type="radio" name="q4" value="2"> Uma história de superação</label>
    </div>

    <div class="question">
        <h2>5️⃣ Quando erra, você...</h2>
        <label><input type="radio" name="q5" value="0"> Culpa os outros</label>
        <label><input type="radio" name="q5" value="1"> Busca acertar na próxima</label>
        <label><input type="radio" name="q5" value="2"> Analisa pra não errar de novo</label>
    </div>

    <div class="question">
        <h2>6️⃣ A parceria de amigos importa pra você?</h2>
        <label><input type="radio" name="q6" value="0"> Ando junto pra bagunçar</label>
        <label><input type="radio" name="q6" value="1"> Pra compartilhar conquistas</label>
        <label><input type="radio" name="q6" value="2"> Pra apoiar o futuro</label>
    </div>

    <button id="submitBtn">Ver resultado</button>

    <div class="result" id="result" style="display: none;"></div>

    <div class="buy" id="buy">
        <a href="https://pay.cakto.com.br/3qa5ppw" target="_blank">
            🔥 Compre o eBook Agora - Apenas R$6,47 🔥
        </a>
    </div>
</div>

<script>
// Script pra somar as alternativas e exibir resultado
document.getElementById('submitBtn').addEventListener('click', () => {
    let total = 0;
    for (let i = 1; i <= 6; i++) {
        const answer = document.querySelector(`input[name=q${i}]:checked`);
        if (answer) {
            total += parseInt(answer.value);
        } else {
            alert('Responda todas as perguntas');
            return;
        }
    }
    let result = '';
    if (total <= 5) {
        result = "Seu resultado revela que você ainda quer permanecer na zona de conforto.";
    } else if (total <= 10) {
        result = "Seu resultado revela que você quer a mudança, mas ainda falta dar o próximo passo.";
    } else {
        result = "Seu resultado revela que você quer a mudança pra valer! Continue neste caminho.";
    }
    document.getElementById('result').innerHTML = result;
    document.getElementById('result').style.display = 'block';
    document.getElementById('buy').style.display = 'block';
});
</script>

</body>
</html>