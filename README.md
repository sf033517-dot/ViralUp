# ViralUp
ViralUp é uma loja online moderna de eletrônicos, tecnologia, games, computadores, acessórios, eletrodomésticos e produtos para casa. Encontre produtos em alta, ofertas e novidades em um só lugar, com uma experiência de compra simples, rápida e responsiva.
const products=[
{id:1,n:'Base RGB para Celular',c:'Acessórios',p:39.90,o:59.90,e:'📱'},
{id:2,n:'Ring Light de Mesa',c:'Eletrônicos',p:49.90,o:79.90,e:'💡'},
{id:3,n:'Organizador de Mesa',c:'Setup',p:34.90,o:49.90,e:'🗂️'},
{id:4,n:'Suporte MagSafe',c:'Celular',p:29.90,o:44.90,e:'🧲'},
{id:5,n:'Smartphone 5G',c:'Celular',p:899.90,o:1099.90,e:'📱'},
{id:6,n:'Notebook',c:'Notebook',p:2499.90,o:2899.90,e:'💻'},
{id:7,n:'Smart TV 4K',c:'Televisão',p:1899.90,o:2199.90,e:'📺'},
{id:8,n:'Monitor UltraWide',c:'Monitor',p:1199.90,o:1399.90,e:'🖥️'},
{id:9,n:'Fone Bluetooth',c:'Eletrônicos',p:89.90,o:129.90,e:'🎧'},
{id:10,n:'Teclado Mecânico RGB',c:'Setup',p:159.90,o:219.90,e:'⌨️'},
{id:11,n:'Mouse Gamer RGB',c:'Setup',p:79.90,o:119.90,e:'🖱️'},
{id:12,n:'Headset Gamer 7.1',c:'Eletrônicos',p:149.90,o:199.90,e:'🎧'},
{id:13,n:'Caixa de Som Bluetooth',c:'Eletrônicos',p:119.90,o:169.90,e:'🔊'},
{id:14,n:'Power Bank 20.000mAh',c:'Acessórios',p:99.90,o:139.90,e:'🔋'},
{id:15,n:'Carregador Turbo USB-C',c:'Acessórios',p:59.90,o:89.90,e:'⚡'},
{id:16,n:'Hub USB-C 6 em 1',c:'Eletrônicos',p:129.90,o:179.90,e:'🔌'},
{id:17,n:'Webcam Full HD',c:'Eletrônicos',p:139.90,o:189.90,e:'📷'},
{id:18,n:'Microfone USB',c:'Eletrônicos',p:179.90,o:239.90,e:'🎙️'},
{id:19,n:'Smartwatch',c:'Eletrônicos',p:149.90,o:219.90,e:'⌚'},
{id:20,n:'Controle Bluetooth',c:'Setup',p:119.90,o:169.90,e:'🎮'},
{id:21,n:'SSD Externo 1TB',c:'Eletrônicos',p:399.90,o:499.90,e:'💾'},
{id:22,n:'Adaptador Bluetooth USB',c:'Acessórios',p:39.90,o:59.90,e:'📡'},
{id:23,n:'Luminária LED de Mesa',c:'Setup',p:89.90,o:129.90,e:'💡'},
{id:24,n:'Projetor Portátil',c:'Eletrônicos',p:399.90,o:549.90,e:'📽️'},
{id:25,n:'PC Gamer de Entrada',c:'Computadores',p:2799.90,o:3299.90,e:'🖥️'},
{id:26,n:'PC Gamer Intermediário',c:'Computadores',p:4499.90,o:4999.90,e:'🖥️'},
{id:27,n:'Mini PC',c:'Computadores',p:1299.90,o:1599.90,e:'💻'},
{id:28,n:'Tablet 10 Polegadas',c:'Celular',p:699.90,o:899.90,e:'📱'},
{id:29,n:'Smartband',c:'Eletrônicos',p:99.90,o:149.90,e:'⌚'},
{id:30,n:'Fone TWS Pro',c:'Eletrônicos',p:129.90,o:179.90,e:'🎧'},
{id:31,n:'Soundbar Bluetooth',c:'Eletrônicos',p:299.90,o:399.90,e:'🔊'},
{id:32,n:'Câmera de Segurança Wi-Fi',c:'Eletrônicos',p:149.90,o:199.90,e:'📹'},
{id:33,n:'Roteador Wi-Fi 6',c:'Eletrônicos',p:299.90,o:399.90,e:'📡'},
{id:34,n:'Carregador Sem Fio',c:'Acessórios',p:69.90,o:99.90,e:'🔋'},
{id:35,n:'Monitor Gamer 24"',c:'Monitor',p:799.90,o:999.90,e:'🖥️'},
{id:36,n:'Monitor Gamer 27"',c:'Monitor',p:1099.90,o:1399.90,e:'🖥️'},
{id:37,n:'Mouse Sem Fio',c:'Setup',p:69.90,o:99.90,e:'🖱️'},
{id:38,n:'Teclado Sem Fio',c:'Setup',p:99.90,o:149.90,e:'⌨️'},
{id:39,n:'Base para Notebook',c:'Notebook',p:89.90,o:129.90,e:'💻'},
{id:40,n:'Cooler para Notebook',c:'Notebook',p:79.90,o:119.90,e:'❄️'},
{id:41,n:'Console Gamer',c:'Consoles',p:2299.90,o:2599.90,e:'🎮'},
{id:42,n:'Console Portátil',c:'Consoles',p:999.90,o:1299.90,e:'🎮'},
{id:43,n:'Controle Sem Fio',c:'Consoles',p:249.90,o:299.90,e:'🎮'},
{id:44,n:'Volante Gamer',c:'Consoles',p:899.90,o:1099.90,e:'🏎️'},
{id:45,n:'Base de Carregamento Gamer',c:'Consoles',p:149.90,o:199.90,e:'🔋'},
{id:46,n:'Cadeira Gamer',c:'Setup',p:899.90,o:1199.90,e:'🪑'},
{id:47,n:'Placa de Vídeo',c:'Peças de PC',p:1799.90,o:2099.90,e:'🎞️'},
{id:48,n:'Processador',c:'Peças de PC',p:999.90,o:1199.90,e:'🧠'},
{id:49,n:'Memória RAM 16GB',c:'Peças de PC',p:299.90,o:379.90,e:'💾'},
{id:50,n:'SSD NVMe 1TB',c:'Peças de PC',p:449.90,o:549.90,e:'💾'},
{id:51,n:'HD 2TB',c:'Peças de PC',p:379.90,o:449.90,e:'💽'},
{id:52,n:'Fonte 650W',c:'Peças de PC',p:299.90,o:399.90,e:'⚡'},
{id:53,n:'Gabinete Gamer',c:'Peças de PC',p:299.90,o:399.90,e:'🖥️'},
{id:54,n:'Placa-Mãe',c:'Peças de PC',p:699.90,o:849.90,e:'🔧'},
{id:55,n:'Cooler para Processador',c:'Peças de PC',p:159.90,o:219.90,e:'❄️'},
{id:56,n:'Fita LED RGB',c:'Setup',p:59.90,o:89.90,e:'🌈'},
{id:57,n:'Lâmpada Inteligente Wi-Fi',c:'Casa Inteligente',p:69.90,o:99.90,e:'💡'},
{id:58,n:'Tomada Inteligente',c:'Casa Inteligente',p:59.90,o:89.90,e:'🔌'},
{id:59,n:'Aspirador Robô',c:'Casa Inteligente',p:899.90,o:1099.90,e:'🤖'},
{id:60,n:'Smart Display',c:'Casa Inteligente',p:399.90,o:499.90,e:'🏠'},
{id:61,n:'Streaming Player 4K',c:'Televisão',p:299.90,o:399.90,e:'📺'},
{id:62,n:'Projetor Full HD',c:'Televisão',p:699.90,o:899.90,e:'📽️'},
{id:63,n:'TV Box',c:'Televisão',p:199.90,o:279.90,e:'📺'},
{id:64,n:'Adaptador HDMI',c:'Acessórios',p:49.90,o:79.90,e:'🔌'}
];
let selected='Todos',cart=JSON.parse(localStorage.getItem('viralupCart')||'[]');
const money=n=>n.toLocaleString('pt-BR',{style:'currency',currency:'BRL'});
function render(){
 const q=(document.getElementById('search').value||'').toLowerCase();
 const list=products.filter(x=>(selected==='Todos'||x.c===selected)&&x.n.toLowerCase().includes(q));
 document.getElementById('grid').innerHTML=list.map(x=>`<article class="card"><div class="pic">${x.e}</div><div class="info"><span class="tag">${x.c}</span><h3>${x.n}</h3><div class="price">${money(x.p)} <span class="old">${money(x.o)}</span></div><button class="add" onclick="add(${x.id})">Adicionar ao carrinho</button></div></article>`).join('');
}
function filter(c){selected=c;render();document.getElementById('produtos').scrollIntoView({behavior:'smooth'});}
function add(id){const x=products.find(p=>p.id===id);const item=cart.find(i=>i.id===id);if(item)item.q++;else cart.push({id,q:1});save();toast(x.n+' adicionado ao carrinho');}
function save(){localStorage.setItem('viralupCart',JSON.stringify(cart));updateCart();}
function updateCart(){
 document.getElementById('cartCount').textContent=cart.reduce((s,i)=>s+i.q,0);
 const el=document.getElementById('cartItems');
 el.innerHTML=cart.length?cart.map(i=>{let x=products.find(p=>p.id===i.id);return `<div class="item"><div class="itemIcon">${x.e}</div><div style="flex:1"><b>${x.n}</b><br><small>${i.q} × ${money(x.p)}</small></div><button class="cartBtn" onclick="removeItem(${x.id})">−</button></div>`}).join(''):'<p style="color:#8d95a5">Seu carrinho está vazio.</p>';
 const total=cart.reduce((s,i)=>s+products.find(p=>p.id===i.id).p*i.q,0);document.getElementById('total').textContent=money(total);
}
function removeItem(id){let i=cart.find(x=>x.id===id);if(i.q>1)i.q--;else cart=cart.filter(x=>x.id!==id);save();}
function toggleCart(){document.getElementById('cart').classList.toggle('open');updateCart();}
function checkout(){if(!cart.length)return toast('Adicione um produto primeiro.');toast('Checkout demonstrativo — pronto para integrar pagamento.');}
function toast(t){const e=document.getElementById('toast');e.textContent=t;e.classList.add('show');setTimeout(()=>e.classList.remove('show'),1800)}
render();updateCart();
