// Testa a lógica REAL (dashboard-core.js) dos filtros de período do Kit Médico:
// agrupamento (Mensal/Trimestral/Semestral), intervalo personalizado De/Até,
// % de descarte ponderado, e a presença dos controles/ganchos nos dois HTMLs.
const fs = require('fs');
const path = require('path');
const vm = require('vm');
const RAIZ = path.join(__dirname, '..');
const CORE = fs.readFileSync(path.join(RAIZ, 'dashboard-core.js'), 'utf-8');

let falhas = 0;
function confere(nome, ok, detalhe) {
  console.log((ok ? '  ✓ ' : '  ✗ FALHOU: ') + nome + (ok ? '' : '  → ' + JSON.stringify(detalhe)));
  if (!ok) falhas++;
}
const perto = (a, b) => Math.abs(a - b) < 1e-9;

const ctx = { Chart: { register(){} }, console: { warn(){}, error(){}, log(){} }, document: { getElementById: () => null, querySelectorAll: () => [] }, Date, Array, JSON, Set, Map, Math, parsePeriodo: () => true };
vm.createContext(ctx);
vm.runInContext(CORE, ctx);
// perToDateRange (do core) usa parsePeriodo (função de página): usamos a real extraída do HTML
const html = fs.readFileSync(path.join(RAIZ, 'index.html'), 'utf-8');
const a = html.indexOf('function parsePeriodo(str) {');
const b = html.indexOf('\n}\n', a) + 3;
vm.runInContext(html.slice(a, b), ctx);
vm.runInContext(`var META=[{key:'cartucho',prop:1},{key:'bula',prop:1}];`, ctx);

const L = [
  { id:'K1', per:'05-10/jan', mes:'Jan/26', plan:1000, prod:900,  pnp:2, desvAb:1, insumos:{cartucho:20, bula:1} },
  { id:'K2', per:'12-17/jan', mes:'Jan/26', plan:2000, prod:1800, pnp:4, desvAb:0, insumos:{cartucho:60, bula:null} },
  { id:'K3', per:'02-07/abr', mes:'Abr/26', plan:1000, prod:950,  pnp:null, desvAb:2, insumos:{cartucho:0, bula:0} },
  { id:'K4', per:'03-09/ago', mes:'Ago/26', plan:500,  prod:null, pnp:1, desvAb:0, insumos:null },
];
ctx.L = L;
const run = (c) => vm.runInContext(c, ctx);

console.log('\n══════ KIT MÉDICO: filtros de período ══════');
console.log('1) Por lote: devolve os próprios lotes');
confere('4 itens, mesma ordem', run(`kitAgruparLotes(L,'lote',META).map(x=>x.id).join()`) === 'K1,K2,K3,K4');

console.log('2) Mensal: soma por mês');
let m = JSON.parse(run(`JSON.stringify(kitAgruparLotes(L,'mensal',META))`));
confere('3 meses (Jan, Abr, Ago)', m.length === 3 && m.map(x=>x.id).join() === 'Jan/26,Abr/26,Ago/26', m.map(x=>x.id));
confere('Jan: plan=3000, prod=2700, pnp=6, desvAb=1', m[0].plan===3000 && m[0].prod===2700 && m[0].pnp===6 && m[0].desvAb===1, m[0]);
confere('Abr: pnp todo nulo permanece nulo (não vira 0)', m[1].pnp === null, m[1].pnp);
confere('Ago: prod nulo permanece nulo', m[2].prod === null, m[2].prod);

console.log('3) Trimestral / Semestral');
let q = JSON.parse(run(`JSON.stringify(kitAgruparLotes(L,'trimestral',META))`));
confere('3 trimestres: Q1/26, Q2/26, Q3/26', q.map(x=>x.id).join() === 'Q1/26,Q2/26,Q3/26', q.map(x=>x.id));
let s = JSON.parse(run(`JSON.stringify(kitAgruparLotes(L,'semestral',META))`));
confere('2 semestres: S1/26 (K1-K3), S2/26 (K4)', s.map(x=>x.id).join() === 'S1/26,S2/26' && s[0].nLotes === 3 && s[1].nLotes === 1, s.map(x=>[x.id,x.nLotes]));
confere('S1: plan=4000, pnp=6, desvAb=3', s[0].plan===4000 && s[0].pnp===6 && s[0].desvAb===3, s[0]);

console.log('4) % de descarte ponderado (soma qtd ÷ soma planejado, não média de %)');
const jan = run(`kitAgruparLotes(L,'mensal',META)[0]`);
confere('Cartucho Jan = (20+60)/(1000+2000)*100 = 2,6667%', perto(run(`kitPctInsumo(kitAgruparLotes(L,'mensal',META)[0],META[0])`), 80/3000*100), jan.insumos);
confere('Bula Jan usa só o lote com dado (1/1000 = 0,1%)', perto(run(`kitPctInsumo(kitAgruparLotes(L,'mensal',META)[0],META[1])`), 0.1), jan.planIns);
confere('Mês sem dado de insumo (Ago) → null', run(`kitPctInsumo(kitAgruparLotes(L,'mensal',META)[2],META[0])`) === null);
confere('Item por lote: usa plan*prop (K1 cartucho = 2%)', perto(run(`kitPctInsumo(L[0],META[0])`), 2));
confere('Lote sem planejado → null', run(`kitPctInsumo({plan:0,insumos:{cartucho:5}},META[0])`) === null);

console.log('5) Intervalo personalizado De/Até');
const ids = (de, ate) => run(`L.filter(l=>kitLoteNoPeriodo(l,new Date(${de}),new Date(${ate}))).map(l=>l.id).join()`);
confere('Jan inteiro → K1,K2', ids('2026,0,1','2026,0,31') === 'K1,K2', ids('2026,0,1','2026,0,31'));
confere('lote que só encosta no intervalo entra (11/jan–13/jan → K1? não; K2 sim)', ids('2026,0,11','2026,0,13') === 'K2', ids('2026,0,11','2026,0,13'));
confere('Fev–Jun → só K3', ids('2026,1,1','2026,5,30') === 'K3', ids('2026,1,1','2026,5,30'));
confere('De > Até → nenhum', ids('2026,5,1','2026,0,1') === '', ids('2026,5,1','2026,0,1'));
confere('Lote sem "per" válido cai para o mês inteiro', run(`kitLoteNoPeriodo({per:'?',mes:'Mar/26'},new Date(2026,2,15),new Date(2026,2,20))`) === true);
confere('Lote sem per nem mês não é escondido', run(`kitLoteNoPeriodo({},new Date(2026,0,1),new Date(2026,0,2))`) === true);

console.log('6) Rótulos');
confere('rótulos por granularidade', run(`kitRotuloGran('lote')+'|'+kitRotuloGran('mensal')+'|'+kitRotuloGran('trimestral')+'|'+kitRotuloGran('semestral')`) === 'por lote|por mês|por trimestre|por semestre');

console.log('7) Presença nos dois HTMLs');
['index.html', 'editar.html'].forEach(arq => {
  const t = fs.readFileSync(path.join(RAIZ, arq), 'utf-8');
  const tem = ['kitGranSelector','kitDeDia','kitDeMes','kitDeAno','kitAteDia','kitAteMes','kitAteAno','kitSetGranularidade(\'semestral\'','kitSincronizarFiltros()','kitAgruparLotes(kitVisiveis'];
  const falta = tem.filter(x => !t.includes(x));
  confere(arq + ': controles e ganchos presentes', falta.length === 0, falta);
  confere(arq + ': buildKitCharts não lê mais KIT_LOTES direto para os gráficos', !/function buildKitCharts[\s\S]*?KIT_LOTES\.map\(l => l\.id/.test(t));
});

console.log('\n' + (falhas === 0 ? '✅ TODOS OS TESTES PASSARAM' : '❌ ' + falhas + ' FALHA(S)'));
process.exit(falhas === 0 ? 0 : 1);
