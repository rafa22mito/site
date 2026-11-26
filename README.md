<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Gazeta Aberta</title>
<meta name="description" content="Notícias claras, sem pressa.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Literata:wght@500;700&family=Public+Sans:wght@400;500;600&display=swap">
<style>
:root{--bg:#F5F6F8;--surf:#fff;--ink:#101828;--soft:#5B6478;--acc:#B4235A;--acc-ink:#fff;--line:#D9DDE5;
  --serif:"Literata",Georgia,serif;--sans:"Public Sans",system-ui,sans-serif;--w:1120px;color-scheme:light}
:root[data-tema="escuro"]{--bg:#0E1320;--surf:#151C2C;--ink:#ECEFF6;--soft:#9AA4BA;--acc:#F0709E;--acc-ink:#0E1320;--line:#27314A;color-scheme:dark}
*,*::before,*::after{box-sizing:border-box}
html{scroll-padding-top:1rem}
body{margin:0;background:var(--bg);color:var(--ink);font:400 1.0625rem/1.65 var(--sans);-webkit-font-smoothing:antialiased}
a{color:inherit;text-decoration:none}
img{max-width:100%;display:block}
:focus-visible{outline:3px solid var(--acc);outline-offset:3px;border-radius:2px}
.pular{position:absolute;left:-999px;top:0;background:var(--acc);color:var(--acc-ink);padding:.6rem 1rem;z-index:30}
.pular:focus{left:0}
.wrap{width:min(var(--w),100% - 2.5rem);margin-inline:auto}

/* Cabeçalho */
.topo{padding:1.25rem 0 0}
.linha1{display:flex;align-items:center;gap:1rem;flex-wrap:wrap;color:var(--soft);font-size:.9rem}
.linha1 time{margin-right:auto}
.busca{font:inherit;color:var(--ink);background:var(--surf);border:1px solid var(--line);border-radius:4px;padding:.45rem .75rem;width:min(14rem,100%)}
.tema{font:inherit;background:var(--surf);border:1px solid var(--line);color:var(--ink);border-radius:4px;width:2.25rem;height:2.25rem;cursor:pointer}
.marca{display:block;font:700 clamp(2.2rem,7vw,4rem)/1 var(--serif);letter-spacing:-.03em;margin:1rem 0 .25rem}
.slogan{margin:0 0 1rem;color:var(--soft)}
.cats{display:flex;gap:.25rem;overflow-x:auto;border-top:2px solid var(--ink);border-bottom:1px solid var(--line);padding:.35rem 0;scrollbar-width:thin}
.cats button{font:500 .95rem var(--sans);background:none;border:0;color:var(--soft);padding:.45rem .8rem;border-radius:4px;cursor:pointer;white-space:nowrap}
.cats button:hover{color:var(--ink)}
.cats button[aria-pressed="true"]{background:var(--ink);color:var(--bg)}

main{padding:2rem 0 3rem;min-height:60vh}
h1,h2,h3{font-family:var(--serif);line-height:1.18;margin:0;letter-spacing:-.015em}
h2.secao{font-size:1.3rem;margin:2.5rem 0 1rem;padding-top:.75rem;border-top:1px solid var(--line)}
.chip{display:inline-block;font-weight:600;font-size:.85rem;color:var(--acc);margin:.6rem 0 .25rem}
small.meta{display:flex;gap:1rem;flex-wrap:wrap;color:var(--soft);font-size:.85rem}

/* Capa */
.capa{display:grid;gap:2rem}
@media(min-width:880px){.capa{grid-template-columns:2fr 1fr;gap:2.5rem}}
.destaque h2{font-size:clamp(1.8rem,4.2vw,2.8rem);margin:.2rem 0 .75rem}
.destaque p{font-size:1.15rem;color:var(--soft);max-width:60ch}
.destaque .thumb{aspect-ratio:16/9}
.recentes{border-top:1px solid var(--line)}
@media(min-width:880px){.recentes{border-top:0;border-left:1px solid var(--line);padding-left:2rem}}
.recentes h2{font-size:1.1rem;margin:.75rem 0 .5rem;font-family:var(--sans);font-weight:600}
.recentes a{display:block;padding:.85rem 0;border-bottom:1px solid var(--line)}
.recentes a:last-child{border-bottom:0}
.recentes h3{font-size:1.05rem}

/* Grade */
.grade{display:grid;gap:2rem 1.75rem;grid-template-columns:repeat(auto-fill,minmax(16.5rem,1fr))}
.card h3{font-size:1.2rem}
.card a:hover h3,.recentes a:hover h3,.destaque a:hover h2{text-decoration:underline;text-underline-offset:3px}
.card p{margin:.5rem 0;color:var(--soft);font-size:.98rem}
.thumb{width:100%;aspect-ratio:16/10;object-fit:cover;border-radius:4px;background:linear-gradient(135deg,hsl(var(--h,210) 45% 32%),hsl(var(--h,210) 50% 18%));display:grid;place-items:center}
.thumb span{font:700 3.5rem var(--serif);color:#fff;opacity:.25}

/* Artigo */
.artigo{max-width:44rem;margin-inline:auto}
.voltar{display:inline-block;color:var(--acc);font-weight:600;margin-bottom:1rem}
.artigo h1{font-size:clamp(2rem,5vw,3.1rem);margin:.2rem 0 1rem}
.artigo .resumo{font-size:1.25rem;color:var(--soft);margin:0 0 1.25rem}
.artigo .thumb{margin:1.5rem 0;aspect-ratio:16/9}
.corpo p{font-family:var(--serif);font-size:1.15rem;line-height:1.75;margin:0 0 1.25rem}
.acoes{margin:2rem 0}
.btn{font:600 .95rem var(--sans);background:var(--acc);color:var(--acc-ink);border:0;border-radius:4px;padding:.65rem 1.1rem;cursor:pointer}
.vazio{color:var(--soft);padding:2rem 0}
.rodape{border-top:1px solid var(--line);padding:1.5rem 0 3rem;color:var(--soft);font-size:.9rem}
</style>
</head>
<body>
<a class="pular" href="#app">Pular para o conteúdo</a>
<header class="topo">
  <div class="wrap">
    <div class="linha1">
      <time id="data"></time>
      <input class="busca" id="busca" type="search" placeholder="Buscar notícias" aria-label="Buscar notícias">
      <button class="tema" id="tema" type="button" aria-label="Alternar tema claro e escuro"></button>
    </div>
    <a class="marca" id="marca" href="#/"></a>
    <p class="slogan" id="slogan"></p>
    <nav class="cats" id="cats" aria-label="Categorias"></nav>
  </div>
</header>
<main class="wrap" id="app" tabindex="-1"></main>
<footer class="rodape"><div class="wrap" id="rodape"></div></footer>

<script>
/* =====================================================================
   CONFIGURAÇÃO — edite aqui o nome do site e as notícias.
   Para adicionar uma notícia, copie um bloco { ... } da lista e mude os campos.
   - id: texto único, sem espaços (vira o endereço: #/noticia/o-id)
   - data: AAAA-MM-DD     - destaque: true coloca na capa (use em uma só)
   - imagem: opcional, ex. "fotos/capa.jpg" (sem imagem, é gerada uma cor)
   - corpo: lista de parágrafos
   As notícias abaixo são exemplos: substitua pelas suas.
   ===================================================================== */
const SITE = { nome: "Gazeta Aberta", slogan: "Notícias claras, sem pressa.", idioma: "pt-BR" };

const NOTICIAS = [
  { id: "horta-em-apartamento", categoria: "Cotidiano", autor: "Redação", data: "2026-11-25", destaque: true, imagem: "",
    titulo: "Como começar uma horta em apartamento com pouco espaço",
    resumo: "Janela com sol, vasos reaproveitados e três espécies fáceis bastam para colher em poucas semanas.",
    corpo: ["Quem mora em apartamento pode cultivar ervas e temperos com um investimento pequeno. O primeiro passo é observar quantas horas de sol direto a janela recebe, porque isso define o que vai crescer bem.",
            "Manjericão, cebolinha e hortelã são boas escolhas iniciais: toleram vasos pequenos e perdoam falhas na rega. Embalagens limpas, com furos no fundo, funcionam como vasos improvisados.",
            "A regra geral é regar quando a camada superficial da terra estiver seca ao toque e podar com frequência, o que estimula novos brotos."] },
  { id: "biblioteca-de-bairro", categoria: "Cultura", autor: "Redação", data: "2026-11-24", imagem: "",
    titulo: "Bibliotecas de bairro apostam em oficinas para atrair novos leitores",
    resumo: "Clubes de leitura, rodas de troca de livros e atividades para crianças aumentam a circulação.",
    corpo: ["Espaços de leitura de bairro têm incluído oficinas e encontros no calendário para atrair quem não costuma frequentar bibliotecas.",
            "A combinação de empréstimo de livros com atividades gratuitas tem sido a fórmula mais usada para manter o movimento ao longo da semana."] },
  { id: "curriculo-claro", categoria: "Economia", autor: "Redação", data: "2026-11-23", imagem: "",
    titulo: "Cinco ajustes simples para deixar o currículo mais claro",
    resumo: "Menos adjetivos, resultados concretos e uma página bastam para chamar a atenção de quem seleciona.",
    corpo: ["Recrutadores costumam passar poucos segundos na primeira leitura. Por isso, o ideal é abrir com um resumo curto e listar as experiências da mais recente para a mais antiga.",
            "Prefira verbos de ação e números sempre que possível, como prazos reduzidos ou clientes atendidos, em vez de descrições genéricas."] },
  { id: "treino-curto", categoria: "Saúde", autor: "Redação", data: "2026-11-22", imagem: "",
    titulo: "Treinos curtos e frequentes ajudam a manter a rotina de exercícios",
    resumo: "Sessões de vinte minutos, três vezes por semana, são mais fáceis de sustentar do que planos longos.",
    corpo: ["Especialistas em atividade física costumam recomendar começar com metas que caibam na agenda real, e não na ideal.",
            "Caminhadas rápidas, exercícios com o peso do corpo e alongamento já compõem uma base. Qualquer mudança de intensidade deve ser gradual e, em caso de dúvida, acompanhada por um profissional."] },
  { id: "app-de-transporte", categoria: "Tecnologia", autor: "Redação", data: "2026-11-21", imagem: "",
    titulo: "Atualizações de aplicativos: por que vale ativar as automáticas",
    resumo: "Correções de segurança chegam mais rápido quando o celular atualiza sozinho.",
    corpo: ["Boa parte das atualizações de aplicativos corrige falhas de segurança e instabilidades. Deixar a atualização automática ligada reduz o tempo em que o aparelho fica exposto.",
            "Em planos de dados limitados, é possível restringir o download automático ao Wi-Fi."] },
  { id: "feira-de-rua", categoria: "Cotidiano", autor: "Redação", data: "2026-11-20", imagem: "",
    titulo: "Feiras de rua ganham pontos de pagamento digital",
    resumo: "Barracas passam a aceitar Pix e cartão, o que facilita a compra para quem não leva dinheiro.",
    corpo: ["Feirantes têm adotado maquininhas e QR codes para acompanhar a mudança nos hábitos de pagamento.",
            "A medida costuma aumentar o ticket médio, porque o cliente deixa de limitar a compra ao dinheiro que trouxe."] },
  { id: "festival-de-cinema", categoria: "Cultura", autor: "Redação", data: "2026-11-19", imagem: "",
    titulo: "Mostra de cinema independente abre inscrições para curtas",
    resumo: "Obras de até quinze minutos podem ser enviadas por formulário online.",
    corpo: ["A organização aceita produções de qualquer gênero, desde que concluídas dentro do período definido no regulamento.",
            "Os selecionados serão exibidos em sessões gratuitas, seguidas de conversa com as equipes."] },
  { id: "reserva-financeira", categoria: "Economia", autor: "Redação", data: "2026-11-18", imagem: "",
    titulo: "Reserva de emergência: como definir o valor e por onde começar",
    resumo: "Educadores financeiros sugerem partir de um mês de gastos essenciais e aumentar aos poucos.",
    corpo: ["O primeiro passo é somar as despesas indispensáveis do mês, como moradia, alimentação e transporte.",
            "Com esse número em mãos, a meta pode ser dividida em partes menores, guardadas todo mês em uma aplicação de fácil resgate."] }
];

/* =====================================================================
   CÓDIGO DO SITE — não precisa mexer daqui para baixo.
   ===================================================================== */
const $ = s => document.querySelector(s);
const esc = s => String(s ?? "").replace(/[&<>"']/g, c => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[c]));
const fmt = d => new Date(d + "T12:00:00").toLocaleDateString(SITE.idioma, { day: "numeric", month: "long", year: "numeric" });
const mins = n => Math.max(1, Math.round(n.corpo.join(" ").split(/\s+/).length / 200));
const hue = c => [...c].reduce((a, ch) => a + ch.charCodeAt(0) * 7, 0) % 360;
const link = n => "#/noticia/" + encodeURIComponent(n.id);
const sorted = [...NOTICIAS].sort((a, b) => b.data.localeCompare(a.data));
const cats = ["Todas", ...new Set(sorted.map(n => n.categoria))];
let cat = "Todas", q = "";

const thumb = n => n.imagem
  ? `<img class="thumb" src="${esc(n.imagem)}" alt="" loading="lazy">`
  : `<div class="thumb" style="--h:${hue(n.categoria)}" aria-hidden="true"><span>${esc(n.categoria[0])}</span></div>`;
const meta = n => `<small class="meta"><span>${fmt(n.data)}</span><span>${mins(n)} min de leitura</span></small>`;
const card = n => `<article class="card"><a href="${link(n)}">${thumb(n)}<span class="chip">${esc(n.categoria)}</span><h3>${esc(n.titulo)}</h3></a><p>${esc(n.resumo)}</p>${meta(n)}</article>`;

function home() {
  const filtrando = cat !== "Todas" || q;
  if (filtrando) {
    const lista = sorted.filter(n => (cat === "Todas" || n.categoria === cat) &&
      (!q || (n.titulo + " " + n.resumo + " " + n.corpo.join(" ")).toLowerCase().includes(q)));
    const titulo = q ? `Resultados para “${esc(q)}”` : esc(cat);
    return `<h2 class="secao" style="margin-top:0;border:0;padding:0">${titulo}</h2>` +
      (lista.length ? `<div class="grade">${lista.map(card).join("")}</div>`
        : `<p class="vazio">Nenhuma notícia encontrada. Tente outra palavra ou outra categoria.</p>`);
  }
  const d = sorted.find(n => n.destaque) || sorted[0];
  const mais = sorted.filter(n => n !== d).slice(0, 4);
  const resto = sorted.filter(n => n !== d && !mais.includes(n));
  return `<section class="capa">
    <article class="destaque"><a href="${link(d)}">${thumb(d)}<span class="chip">${esc(d.categoria)}</span><h2>${esc(d.titulo)}</h2></a><p>${esc(d.resumo)}</p>${meta(d)}</article>
    <aside class="recentes"><h2>Mais recentes</h2>${mais.map(n => `<a href="${link(n)}"><span class="chip" style="margin-top:0">${esc(n.categoria)}</span><h3>${esc(n.titulo)}</h3></a>`).join("")}</aside>
  </section>` + (resto.length ? `<h2 class="secao">Todas as notícias</h2><div class="grade">${resto.map(card).join("")}</div>` : "");
}

function artigo(n) {
  const rel = sorted.filter(x => x.categoria === n.categoria && x !== n).slice(0, 3);
  return `<article class="artigo">
    <a class="voltar" href="#/">Voltar às notícias</a><br>
    <span class="chip">${esc(n.categoria)}</span>
    <h1>${esc(n.titulo)}</h1><p class="resumo">${esc(n.resumo)}</p>
    <small class="meta"><span>Por ${esc(n.autor || SITE.nome)}</span><span>${fmt(n.data)}</span><span>${mins(n)} min de leitura</span></small>
    ${thumb(n)}
    <div class="corpo">${n.corpo.map(p => `<p>${esc(p)}</p>`).join("")}</div>
    <div class="acoes"><button class="btn" id="compartilhar" type="button">Compartilhar</button> <span id="aviso" role="status"></span></div>
  </article>` + (rel.length ? `<h2 class="secao">Veja também</h2><div class="grade">${rel.map(card).join("")}</div>` : "");
}

function render() {
  const m = location.hash.match(/^#\/noticia\/(.+)$/);
  const n = m && NOTICIAS.find(x => x.id === decodeURIComponent(m[1]));
  $("#app").innerHTML = n ? artigo(n) : home();
  document.title = n ? `${n.titulo} — ${SITE.nome}` : SITE.nome;
  $("#cats").innerHTML = cats.map(c => `<button type="button" aria-pressed="${!n && c === cat}">${esc(c)}</button>`).join("");
  const b = $("#compartilhar");
  if (b) b.onclick = async () => {
    const url = location.href;
    try { if (navigator.share) await navigator.share({ title: n.titulo, url }); else { await navigator.clipboard.writeText(url); $("#aviso").textContent = "Link copiado."; } }
    catch { $("#aviso").textContent = "Não foi possível compartilhar."; }
  };
}
const irParaHome = () => { if (location.hash && location.hash !== "#/") location.hash = "#/"; else render(); };

/* Topo, rodapé e eventos */
$("#marca").textContent = SITE.nome;
$("#slogan").textContent = SITE.slogan;
$("#data").textContent = new Date().toLocaleDateString(SITE.idioma, { weekday: "long", day: "numeric", month: "long", year: "numeric" });
$("#rodape").textContent = `© ${new Date().getFullYear()} ${SITE.nome}. Todos os direitos reservados.`;
$("#cats").addEventListener("click", e => { const b = e.target.closest("button"); if (b) { cat = b.textContent; irParaHome(); } });
$("#busca").addEventListener("input", e => { q = e.target.value.trim().toLowerCase(); irParaHome(); });
$("#marca").addEventListener("click", () => { cat = "Todas"; q = ""; $("#busca").value = ""; });
window.addEventListener("hashchange", () => { render(); scrollTo(0, 0); });

/* Tema claro/escuro (segue o aparelho até o leitor escolher) */
const root = document.documentElement;
const aplicaTema = t => { root.dataset.tema = t; $("#tema").textContent = t === "escuro" ? "☀" : "☾"; };
let salvo = null; try { salvo = localStorage.getItem("tema"); } catch {}
aplicaTema(salvo || (matchMedia("(prefers-color-scheme: dark)").matches ? "escuro" : "claro"));
$("#tema").addEventListener("click", () => {
  const novo = root.dataset.tema === "escuro" ? "claro" : "escuro";
  aplicaTema(novo); try { localStorage.setItem("tema", novo); } catch {}
});

render();
</script>
</body>
</html># site
