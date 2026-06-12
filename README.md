<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Agrinho 2026 - Pinhalão Forte do Café</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Segoe UI',sans-serif;
}

body{
    background:linear-gradient(180deg,#0a2a66,#1146a8,#1d66d1);
    color:white;
    overflow-x:hidden;
}

header{
    min-height:100vh;
    display:flex;
    flex-direction:column;
    justify-content:center;
    align-items:center;
    text-align:center;
    padding:20px;
}

header h1{
    font-size:4rem;
    text-shadow:3px 3px 10px rgba(0,0,0,0.4);
    animation:fadeIn 2s;
}

header p{
    max-width:800px;
    margin-top:20px;
    font-size:1.3rem;
    line-height:1.8;
}

.btn{
    margin-top:30px;
    padding:15px 35px;
    border:none;
    background:white;
    color:#1146a8;
    font-size:1.1rem;
    border-radius:30px;
    cursor:pointer;
    font-weight:bold;
    transition:0.4s;
}

.btn:hover{
    transform:scale(1.1);
}

section{
    padding:80px 10%;
}

h2{
    text-align:center;
    margin-bottom:40px;
    font-size:2.5rem;
}

.cards{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
    gap:25px;
}

.card{
    background:rgba(255,255,255,0.1);
    backdrop-filter:blur(10px);
    border-radius:20px;
    overflow:hidden;
    transition:0.4s;
}

.card:hover{
    transform:translateY(-10px);
}

.card img{
    width:100%;
    height:250px;
    object-fit:cover;
}

.card h3{
    padding:15px;
}

.card p{
    padding:0 15px 20px;
}

#emojiArea{
    text-align:center;
    margin-top:30px;
}

.emoji{
    font-size:3rem;
    cursor:pointer;
    margin:15px;
    transition:0.3s;
}

.emoji:hover{
    transform:scale(1.3);
}

#contador{
    font-size:2rem;
    margin-top:20px;
}

footer{
    text-align:center;
    padding:30px;
    background:rgba(0,0,0,0.2);
    line-height:1.8;
}

.particula{
    position:fixed;
    font-size:25px;
    pointer-events:none;
    animation:subir 2s linear forwards;
}

@keyframes subir{
    from{
        opacity:1;
        transform:translateY(0);
    }
    to{
        opacity:0;
        transform:translateY(-150px);
    }
}

@keyframes fadeIn{
    from{
        opacity:0;
        transform:translateY(50px);
    }
    to{
        opacity:1;
        transform:translateY(0);
    }
}
</style>
</head>
<body>

<header>
    <h1>🌱 AGRINHO 2026 🌱</h1>
    <h1>PINHALÃO FORTE DO CAFÉ ☕</h1>

    <p>
        O Norte do Paraná é uma potência agrícola brasileira.
        Em Pinhalão, o café representa trabalho, tradição,
        tecnologia e desenvolvimento. A agricultura fortalece
        nossa economia, gera empregos e leva a qualidade do
        café paranaense para todo o Brasil e para o mundo.
    </p>

    <button class="btn" onclick="rolar()">Conhecer Mais</button>
</header>

<section id="agricultura">

    <h2>☕ Agricultura Forte em Pinhalão</h2>

    <div class="cards">

        <div class="card">
            <img src="https://images.unsplash.com/photo-1495474472287-4d71bcdd2085?w=1200" alt="Café">
            <h3>Café de Qualidade</h3>
            <p>
                Pinhalão destaca-se pela produção de cafés especiais,
                reconhecidos pela qualidade e sabor.
            </p>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1515442261605-65987783cb6a?w=1200" alt="Lavoura">
            <h3>Tradição Rural</h3>
            <p>
                As famílias agricultoras mantêm viva a tradição do
                cultivo, combinando experiência e inovação.
            </p>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1447933601403-0c6688de566e?w=1200" alt="Grãos de café">
            <h3>Desenvolvimento Econômico</h3>
            <p>
                O café movimenta a economia local, gera renda e
                fortalece o agronegócio do Norte do Paraná.
            </p>
        </div>

    </div>

</section>

<section>

    <h2>💙 Demonstre seu apoio à Agricultura</h2>

    <div id="emojiArea">
        <span class="emoji" onclick="votar('☕')">☕</span>
        <span class="emoji" onclick="votar('🌱')">🌱</span>
        <span class="emoji" onclick="votar('🚜')">🚜</span>
        <span class="emoji" onclick="votar('💙')">💙</span>

        <div id="contador">
            Apoios recebidos: <span id="total">0</span>
        </div>
    </div>

</section>

<section>

    <h2>🌍 O Futuro do Campo</h2>

    <p style="font-size:1.2rem; line-height:2; text-align:center;">
        A agricultura moderna utiliza tecnologia, sustentabilidade
        e conhecimento para produzir mais e melhor. Pinhalão é um
        exemplo de como o campo e a cidade trabalham juntos para
        construir um futuro mais forte e sustentável para todos.
    </p>

</section>

<footer>
    <h3>Agrinho 2026 - Agricultura Forte no Norte do Paraná</h3>
    <p>Pinhalão • Terra do Café ☕💙</p>
    <p>Feito por: Bruna Azevedo - Colégio Leonardo Francisco Nogueira</p>
</footer>

<script>

function rolar(){
    document.getElementById("agricultura")
    .scrollIntoView({behavior:"smooth"});
}

let total = 0;

function votar(emoji){

    total++;
    document.getElementById("total").innerText = total;

    const particula = document.createElement("div");
    particula.classList.add("particula");
    particula.innerHTML = emoji;

    particula.style.left = Math.random()*window.innerWidth + "px";
    particula.style.top = window.innerHeight - 100 + "px";

    document.body.appendChild(particula);

    setTimeout(()=>{
        particula.remove();
    },2000);
}

window.addEventListener("scroll", ()=>{

    const cards = document.querySelectorAll(".card");

    cards.forEach(card=>{
        const pos = card.getBoundingClientRect().top;

        if(pos < window.innerHeight - 100){
            card.style.opacity = "1";
            card.style.transform = "translateY(0)";
        }
    });
});

document.querySelectorAll(".card").forEach(card=>{
    card.style.opacity="0";
    card.style.transform="translateY(50px)";
    card.style.transition="1s";
});

</script>

</body>
</html>
