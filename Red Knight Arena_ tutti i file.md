# Red Knight Arena: tutti i file

Tocca un file per aprirlo, poi **Copia**, e incolla il testo in un file con lo stesso nome.

## Come pubblicarlo da Android, senza scaricare nulla

1. Crea un account gratuito su **github.com** e un nuovo repository.
2. Nel repository: **Add file › Create new file**. Scrivi il nome (es. `index.html`), incolla il contenuto, premi **Commit**. Ripeti per gli 11 file del sito, con gli stessi nomi, tutti nella cartella principale.
3. Su **netlify.com**: *Add new site › Import an existing project › GitHub*, scegli il repository. Ti dà l'indirizzo del sito.
4. Crea il progetto su **supabase.com**, esegui i 4 file SQL in ordine (poi `tests.sql`), e metti URL e chiave *anon public* in `config.js` (modificandolo su GitHub: Netlify ripubblica da solo).
5. In Supabase › Authentication › URL Configuration inserisci l'indirizzo Netlify come Site URL e aggiungi `https://IL-TUO-SITO.netlify.app/reset.html` tra i Redirect URLs.
6. Primo admin: registrati, poi in Supabase › Table Editor › `profiles` cambia `role` in `admin`.

Stripe (VIP) ed Epic sono opzionali: il sito funziona anche senza.

## 1. File del sito (vanno caricati online)

index.html 1 KB

```
<!doctype html><html lang="it"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover"><link rel="icon" href="data:image/svg+xml,%3Csvg xmlns=%27http://www.w3.org/2000/svg%27 viewBox=%270 0 64 64%27%3E%3Cpath d=%27M32 3 57 11v21c0 15-10 25-25 29C17 57 7 47 7 32V11z%27 fill=%27%23e0212f%27/%3E%3C/svg%3E"><title>Red Knight Arena</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@700&family=Inter:wght@400;500;600&display=swap"><link rel="stylesheet" href="style.css"></head>
<body><div id="app"></div>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2.45.4/dist/umd/supabase.js"></script><script src="config.js"></script><script src="gfx.js"></script><script src="i18n.js"></script><script src="auth.js"></script></body></html>
```

app.html 1 KB

```
<!doctype html><html lang="it"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover"><link rel="icon" href="data:image/svg+xml,%3Csvg xmlns=%27http://www.w3.org/2000/svg%27 viewBox=%270 0 64 64%27%3E%3Cpath d=%27M32 3 57 11v21c0 15-10 25-25 29C17 57 7 47 7 32V11z%27 fill=%27%23e0212f%27/%3E%3C/svg%3E"><title>Red Knight Arena</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@700&family=Inter:wght@400;500;600&display=swap"><link rel="stylesheet" href="style.css"></head>
<body><div id="app"></div>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2.45.4/dist/umd/supabase.js"></script><script src="config.js"></script><script src="gfx.js"></script><script src="i18n.js"></script><script src="app.js"></script></body></html>
```

reset.html 3 KB

```
<!doctype html><html lang="it"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover"><link rel="icon" href="data:image/svg+xml,%3Csvg xmlns=%27http://www.w3.org/2000/svg%27 viewBox=%270 0 64 64%27%3E%3Cpath d=%27M32 3 57 11v21c0 15-10 25-25 29C17 57 7 47 7 32V11z%27 fill=%27%23e0212f%27/%3E%3C/svg%3E"><title>Red Knight Arena</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@700&family=Inter:wght@400;500;600&display=swap"><link rel="stylesheet" href="style.css"></head>
<body><div id="app"></div>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2.45.4/dist/umd/supabase.js"></script><script src="config.js"></script><script src="gfx.js"></script><script src="i18n.js"></script>
<script>
const A=document.getElementById('app');let msg='',ok=false,done=false,lo=false;
function draw(){A.innerHTML=`<div class="tb" style="padding:16px 16px 0">${langSel(lo)}</div><main style="margin:auto;max-width:440px;padding-top:6vh"><div class="auth-art">${GF.art(420)}</div><div class="logo d">${GF.logo(40)}<span>RED KNIGHT<br><span class="rd">ARENA</span></span></div><div class="pn" style="margin-top:24px"><h2 class="d" style="font-size:26px">${t('newPw')}</h2>${done?'':`<label for="p">${t('newPw')}</label><input id="p" type="password" autocomplete="new-password"><button class="bt w" style="margin-top:16px" data-a="save">${t('savePw')}</button>`}<p class="${ok?'ok':'no'}" role="alert" style="margin-top:10px">${msg}</p>${done?`<a class="bt w" style="text-decoration:none" href="index.html">${t('signin')}</a>`:''}</div></main>`}
document.addEventListener('click',async e=>{const x=e.target.closest('[data-a]');if(!x){if(lo){lo=false;draw()}return}const a=x.dataset.a;
 if(a==='lmenu'){lo=!lo;draw()}else if(a==='lang'){setLang(+x.dataset.l);lo=false;draw()}
 else if(a==='save'){const p=document.getElementById('p').value;if(p.length<8){msg=t('pwShort');ok=false;return draw()}
  const{error}=await sb.auth.updateUser({password:p});if(error){msg=t('genericErr');ok=false}else{msg=t('pwOk');ok=true;done=true;await sb.auth.signOut()}draw()}});
draw();
</script></body></html>
```

admin.html 1 KB

```
<!doctype html><html lang="it"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover"><link rel="icon" href="data:image/svg+xml,%3Csvg xmlns=%27http://www.w3.org/2000/svg%27 viewBox=%270 0 64 64%27%3E%3Cpath d=%27M32 3 57 11v21c0 15-10 25-25 29C17 57 7 47 7 32V11z%27 fill=%27%23e0212f%27/%3E%3C/svg%3E"><title>Admin · Red Knight Arena</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@700&family=Inter:wght@400;500;600&display=swap"><link rel="stylesheet" href="style.css"></head>
<body><main id="app" style="max-width:1000px;margin:0 auto;padding:20px 16px 60px"><p class="mu">Caricamento…</p></main>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2.45.4/dist/umd/supabase.js"></script><script src="config.js"></script><script src="gfx.js"></script><script src="admin.js"></script></body></html>
```

style.css 7 KB

```
:root{--bg:#0e0f11;--p:#17181b;--p2:#121316;--ln:#2a2c31;--rd:#e0212f;--tx:#eceaea;--mu:#8f9298;--ok:#4cd68a;--no:#ff6b75;color-scheme:dark;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0e0f11;--p:#17181b}}:root[data-theme="dark"]{--bg:#0e0f11;--p:#17181b}
html{scroll-padding-top:env(safe-area-inset-top,0px)}*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--tx);font:15px/1.5 Inter,system-ui,-apple-system,"Segoe UI",sans-serif}h1,h2,h3,p{margin:0}
.d{font-family:"Barlow Condensed",Impact,"Arial Narrow",sans-serif;font-weight:700;letter-spacing:.02em}.mu{color:var(--mu)}.rd{color:#ff4b57}.ok{color:var(--ok)}.no{color:var(--no)}
.app{display:flex;min-height:100vh}aside{width:248px;flex:none;position:sticky;top:0;height:100vh;background:var(--p2);border-right:1px solid #25272b;padding:24px 16px;display:flex;flex-direction:column;gap:6px}
main{flex:1;min-width:0;padding:28px 36px 96px;max-width:1100px}.view{animation:in .35s ease both}@keyframes in{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:none}}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
.logo{display:flex;align-items:center;gap:12px;padding:0 8px 22px;font-size:22px;line-height:1}.mark{width:30px;height:30px;background:var(--rd);transform:rotate(45deg) scale(.8);border-radius:6px}
.nv{display:flex;align-items:center;gap:12px;width:100%;padding:12px 14px;border-radius:10px;color:#b4b7bd;background:none;border:0;font:inherit;text-align:left;cursor:pointer;min-height:44px;transition:background .2s,color .2s}.nv:hover{background:#1b1c20;color:#fff}.nv.on{background:#2a1317;color:#fff}
.dot{width:8px;height:8px;border-radius:2px;background:#4a4d54;transform:rotate(45deg);transition:background .2s}.on .dot{background:var(--rd)}
.pn{background:var(--p);border:1px solid var(--ln);border-radius:14px;padding:20px;margin-bottom:16px}.g{display:grid;gap:16px;grid-template-columns:repeat(auto-fit,minmax(210px,1fr))}.g2{grid-template-columns:repeat(auto-fit,minmax(320px,1fr))}.g .pn{margin:0}
.bt{display:inline-flex;align-items:center;justify-content:center;background:var(--rd);color:#fff;border:1px solid var(--rd);border-radius:10px;padding:12px 18px;font:600 14px Inter,sans-serif;min-height:44px;cursor:pointer;transition:transform .15s,background .2s}.bt:hover{background:#ef2b39;transform:translateY(-1px)}.bt.gh{background:transparent;border-color:#3a3d44;color:var(--tx)}.bt.gh:hover{background:#1b1c20}.bt.w{width:100%}
.ch{display:inline-block;padding:6px 12px;border:1px solid #34363c;border-radius:8px;font-size:12px;color:#c9cbd0;background:none;cursor:pointer;min-height:32px;transition:all .2s}.ch.on{background:#2a1317;border-color:var(--rd);color:#fff}
.big{font-size:52px;line-height:1.05}.bar{height:6px;background:#26282c;border-radius:3px;margin-top:10px;overflow:hidden}.bar i{display:block;height:100%;background:var(--rd);transition:width .8s cubic-bezier(.2,.8,.2,1)}
.mode{cursor:pointer;transition:transform .2s,border-color .2s}.mode:hover{transform:translateY(-3px);border-color:#5a2026}.row{display:flex;align-items:center;gap:14px;padding:12px 0;border-top:1px solid #25272b}.row.me{background:#2a1317;border-radius:10px;padding-left:10px;padding-right:10px}
.pill{padding:5px 10px;border-radius:999px;font-size:12px;font-weight:600;background:#2a2c31;color:#c9cbd0}.pill.on{background:#12301f;color:var(--ok)}
label{display:block;color:var(--mu);font-size:13px;margin:12px 0 6px}input,select{width:100%;padding:12px;background:#0f1012;color:var(--tx);border:1px solid var(--ln);border-radius:10px;font:inherit}
input:focus,select:focus,button:focus-visible{outline:2px solid var(--rd);outline-offset:2px}.top{display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap;margin-bottom:20px}
.ring{width:64px;height:64px;border-radius:50%;border:3px solid #2a2c31;border-top-color:var(--rd);animation:sp 1s linear infinite;margin:8px auto}@keyframes sp{to{transform:rotate(360deg)}}
.simx{background:#3a0f14;color:#fff;text-align:center;font-size:13px;padding:6px 12px}
nav{display:none;position:fixed;bottom:0;left:0;right:0;background:var(--p2);border-top:1px solid #25272b;padding-bottom:env(safe-area-inset-bottom,0px);z-index:5}nav .nv{flex:1;flex-direction:column;gap:4px;font-size:11px;padding:10px 0;border-radius:0;text-align:center}
@media(max-width:800px){aside{display:none}nav{display:flex}main{padding:20px 16px 96px}.big{font-size:44px}}
main{max-width:none}#vw{max-width:1100px}.tb{display:flex;justify-content:flex-end;margin-bottom:12px}.lw{position:relative}
.lb,.li{display:flex;align-items:center;gap:10px;background:var(--p);color:var(--tx);border:1px solid var(--ln);border-radius:10px;padding:8px 12px;font:inherit;cursor:pointer;min-height:44px;transition:background .2s}.lb:hover,.li:hover{background:#1f2024}
.lm{position:absolute;right:0;top:calc(100% + 6px);background:var(--p);border:1px solid var(--ln);border-radius:12px;padding:6px;min-width:190px;z-index:20;animation:in .2s ease both}.li{width:100%;border:0;background:none}.li.on{background:#2a1317}.fl{font-size:20px;line-height:1}

.warn{margin:12px 0;padding:12px 14px;border:1px solid var(--rd);border-radius:10px;background:#2a1317;font-weight:600}
.vip{display:inline-block;padding:2px 8px;border:1px solid #e6b422;color:#e6b422;border-radius:6px;font:700 .7rem system-ui;letter-spacing:.06em;vertical-align:middle}
.toast{position:fixed;left:50%;transform:translateX(-50%);bottom:90px;max-width:90vw;background:#2a1317;border:1px solid var(--rd);padding:12px 18px;border-radius:10px;z-index:50;animation:in .25s ease both}
nav{overflow-x:auto}nav .nv{min-width:76px}.pn ul{padding-left:20px;margin:8px 0}.bar i{background:var(--rd)}
table{width:100%;border-collapse:collapse}th,td{text-align:left;padding:8px 6px;border-bottom:1px solid var(--ln);vertical-align:top}th{color:var(--mu);font-weight:500;font-size:13px}
.cols{display:grid;gap:16px;grid-template-columns:repeat(auto-fit,minmax(300px,1fr))}.sm{font-size:13px}
.bt.sm{padding:8px 12px;min-height:36px}textarea{width:100%;padding:12px;background:#0f1012;color:var(--tx);border:1px solid var(--ln);border-radius:10px;font:inherit}

.herob{position:relative;overflow:hidden;border-radius:16px;padding:24px;margin-bottom:20px;border:1px solid #3a1a1e;background:linear-gradient(120deg,#2a1317,#17181b 62%)}
.herob::before{content:"";position:absolute;inset:0;background:repeating-linear-gradient(115deg,transparent 0 22px,rgba(224,33,47,.08) 22px 24px);pointer-events:none}
.herob>*{position:relative}.herob>.art{position:absolute;right:-40px;top:-40px;opacity:.13;pointer-events:none}
.auth-art{position:fixed;right:-90px;bottom:-70px;opacity:.07;pointer-events:none;z-index:0}main{position:relative;z-index:1}
.mi{display:inline-flex;align-items:center;gap:12px}.logo svg{flex:none}
```

config.js 1 KB

```
// Metti qui i dati del tuo progetto Supabase (Project Settings > API). Solo la chiave "anon public", MAI la service_role.
const SUPABASE_URL = 'https://TUO-PROGETTO.supabase.co';
const SUPABASE_ANON_KEY = 'TUA-CHIAVE-ANON';
const sb = supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY);
const esc = s => String(s ?? '').replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
```

gfx.js 2 KB

```
// Grafiche Red Knight Arena: logo, badge dei rank e icone delle modalità (SVG integrati, nessuna immagine esterna)
const GF_RC=['#b5733b','#b8bcc4','#e6b422','#7fd1c7','#6ecbff','#e0212f'];
const GF={
 logo:(s=36)=>`<svg width="${s}" height="${s}" viewBox="0 0 64 64" aria-hidden="true"><path d="M32 3 57 11v21c0 15-10 25-25 29C17 57 7 47 7 32V11z" fill="#e0212f"/><path d="M32 9 51 15v17c0 11-7 19-19 23C20 51 13 43 13 32V15z" fill="#0e0f11"/><path d="M19 27h26v7H19z" fill="#e0212f"/><path d="M32 13v10" stroke="#e0212f" stroke-width="4" stroke-linecap="round"/><path d="M26 41h12" stroke="#e0212f" stroke-width="3" stroke-linecap="round"/></svg>`,
 rank:(i,s=40)=>{const c=GF_RC[i]||GF_RC[0];let v='';for(let k=0;k<=i;k++){const y=16+k*6;v+=`<path d="M15 ${y+5}l9-7 9 7" fill="none" stroke="${c}" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round"/>`}
  return `<svg width="${s}" height="${Math.round(s*1.17)}" viewBox="0 0 48 56" aria-hidden="true"><path d="M24 2 44 8v18c0 13-8 22-20 26C12 48 4 39 4 26V8z" fill="#17181b" stroke="${c}" stroke-width="3"/>${v}${i===5?`<circle cx="24" cy="9" r="2.4" fill="${c}"/>`:''}</svg>`},
 mode:(k,s=32)=>{const o=`<svg width="${s}" height="${s}" viewBox="0 0 32 32" fill="none" stroke="#e0212f" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">`;
  return o+({boxfight:'<path d="M16 3 28 9.5v13L16 29 4 22.5v-13z"/><path d="M4 9.5 16 16l12-6.5M16 16v13"/>',
   realistics:'<circle cx="16" cy="16" r="9"/><path d="M16 3v7M16 22v7M3 16h7M22 16h7"/><circle cx="16" cy="16" r="1.5" fill="#e0212f"/>',
   zonewars:'<circle cx="16" cy="16" r="13"/><circle cx="16" cy="16" r="8" stroke-dasharray="3 3"/><circle cx="16" cy="16" r="2.5" fill="#e0212f"/>'}[k]||'')+'</svg>'},
 art:(s=320)=>GF.logo(s)
};
```

i18n.js 27 KB

```
const LC=['it','en','fr','es','de'],FL=['🇮🇹','🇬🇧','🇫🇷','🇪🇸','🇩🇪'],LN=['Italiano','English','Français','Español','Deutsch'];
const D={
sim:['Anteprima simulata: avversari, coda, squadre e collegamento Epic non sono reali.','Simulated preview: opponents, queue, teams and Epic link are not real.','Aperçu simulé : adversaires, file d’attente, équipes et lien Epic ne sont pas réels.','Vista previa simulada: rivales, cola, equipos y vinculación con Epic no son reales.','Simulierte Vorschau: Gegner, Warteschlange, Teams und Epic-Verknüpfung sind nicht echt.'],
tag1:['Sali di ELO.','Climb the ELO ladder.','Grimpe au classement ELO.','Sube de ELO.','Steig im ELO auf.'],
tag2:['Partita dopo partita.','Match after match.','Match après match.','Partida tras partida.','Spiel für Spiel.'],
nick:['Nickname','Nickname','Pseudo','Apodo','Spielername'],
enter:['Entra nell’anteprima','Enter the preview','Entrer dans l’aperçu','Entrar en la vista previa','Zur Vorschau'],
nickErr:['Il nickname deve avere almeno 3 caratteri.','The nickname must have at least 3 characters.','Le pseudo doit contenir au moins 3 caractères.','El apodo debe tener al menos 3 caracteres.','Der Spielername muss mindestens 3 Zeichen haben.'],
out:['Esci','Log out','Déconnexion','Salir','Abmelden'],
epicNo:['Epic non collegato','Epic not linked','Epic non lié','Epic sin vincular','Epic nicht verknüpft'],
epicYes:['Epic collegato','Epic linked','Epic lié','Epic vinculado','Epic verknüpft'],
epicN:['Epic: {n}','Epic: {n}','Epic : {n}','Epic: {n}','Epic: {n}'],
hi:['Bentornato','Welcome back','Bon retour','Bienvenido de nuevo','Willkommen zurück'],
search:['Cerca partita','Find match','Trouver un match','Buscar partida','Match suchen'],
stElo:['ELO migliore','Best ELO','Meilleur ELO','Mejor ELO','Bestes ELO'],
stRank:['Rank','Rank','Rang','Rango','Rang'],
stWins:['Vittorie','Wins','Victoires','Victorias','Siege'],
stPct:['{p}% su {n} partite','{p}% over {n} matches','{p} % sur {n} matchs','{p}% en {n} partidas','{p}% aus {n} Spielen'],
stNone:['Nessuna partita','No matches yet','Aucun match','Ninguna partida','Noch keine Spiele'],
modes:['Modalità','Modes','Modes','Modos','Modi'],
sub_boxfight:['Costruzioni e scontri ravvicinati','Building and close-range fights','Constructions et combats rapprochés','Construcciones y combates cercanos','Bauen und Nahkämpfe'],
sub_realistics:['Mira, posizione e controllo','Aim, positioning and control','Visée, placement et contrôle','Puntería, posición y control','Zielen, Positionierung und Kontrolle'],
sub_zonewars:['Rotazioni e fine zona','Rotations and end zone','Rotations et fin de zone','Rotaciones y final de zona','Rotationen und Endzone'],
last:['Ultime partite','Recent matches','Derniers matchs','Últimas partidas','Letzte Spiele'],
lastEmpty:['Gioca la prima partita per vedere lo storico.','Play your first match to see your history.','Joue ton premier match pour voir ton historique.','Juega tu primera partida para ver tu historial.','Spiele dein erstes Match, um den Verlauf zu sehen.'],
win:['Vittoria','Victory','Victoire','Victoria','Sieg'],
loss:['Sconfitta','Defeat','Défaite','Derrota','Niederlage'],
play:['Gioca','Play','Jouer','Jugar','Spielen'],
format:['Formato','Format','Format','Formato','Format'],
searchBtn:['Cerca partita {f} {m}','Find {f} {m} match','Trouver un match {f} {m}','Buscar partida {f} {m}','{f} {m} Match suchen'],
searching:['Ricerca {f} {m}','Searching {f} {m}','Recherche {f} {m}','Buscando {f} {m}','Suche {f} {m}'],
searchSub:['Cerchiamo avversari con ELO vicino al tuo.','Looking for opponents with a similar ELO.','Nous cherchons des adversaires de ton niveau ELO.','Buscamos rivales con un ELO parecido al tuyo.','Wir suchen Gegner mit ähnlichem ELO.'],
cancel:['Annulla ricerca','Cancel search','Annuler la recherche','Cancelar búsqueda','Suche abbrechen'],
found:['Partita trovata. Giocate su Fortnite, poi dichiarate il risultato.','Match found. Play on Fortnite, then report the result.','Match trouvé. Jouez sur Fortnite, puis déclarez le résultat.','Partida encontrada. Jugad en Fortnite y luego declarad el resultado.','Match gefunden. Spielt in Fortnite und meldet danach das Ergebnis.'],
done:['Conclusa','Finished','Terminé','Finalizada','Beendet'],
teamN:['Team {n}','Team {n}','Équipe {n}','Equipo {n}','Team {n}'],
winner:['Vincitore','Winner','Vainqueur','Ganador','Sieger'],
w1:['Ha vinto il Team 1','Team 1 won','L’équipe 1 a gagné','Ganó el equipo 1','Team 1 hat gewonnen'],
w2:['Ha vinto il Team 2','Team 2 won','L’équipe 2 a gagné','Ganó el equipo 2','Team 2 hat gewonnen'],
agree:['Nella versione reale serve l’accordo di entrambe le squadre.','In the real version both teams must agree.','Dans la version réelle, les deux équipes doivent être d’accord.','En la versión real deben coincidir ambos equipos.','In der echten Version müssen beide Teams zustimmen.'],
newM:['Nuova partita','New match','Nouveau match','Nueva partida','Neues Match'],
rankT:['Classifica','Leaderboard','Classement','Clasificación','Rangliste'],
teamsT:['Squadre','Teams','Équipes','Equipos','Teams'],
teamName:['Nome della squadra','Team name','Nom de l’équipe','Nombre del equipo','Teamname'],
create:['Crea squadra','Create team','Créer l’équipe','Crear equipo','Team erstellen'],
players:['{n} di 3 giocatori','{n} of 3 players','{n} joueurs sur 3','{n} de 3 jugadores','{n} von 3 Spielern'],
member:['Membro','Member','Membre','Miembro','Mitglied'],
invited:['Invito inviato','Invite sent','Invitation envoyée','Invitación enviada','Einladung gesendet'],
invLabel:['Invita un amico (nickname)','Invite a friend (nickname)','Invite un ami (pseudo)','Invita a un amigo (apodo)','Freund einladen (Spielername)'],
inv:['Invita','Invite','Inviter','Invitar','Einladen'],
invSim:['Simulazione: l’invito viene accettato dopo pochi secondi.','Simulation: the invite is accepted after a few seconds.','Simulation : l’invitation est acceptée après quelques secondes.','Simulación: la invitación se acepta tras unos segundos.','Simulation: Die Einladung wird nach wenigen Sekunden angenommen.'],
leave:['Lascia la squadra','Leave team','Quitter l’équipe','Dejar el equipo','Team verlassen'],
linked:['Collegato','Linked','Lié','Vinculado','Verknüpft'],
notLinked:['Non collegato','Not linked','Non lié','Sin vincular','Nicht verknüpft'],
epicNameL:['Nome Epic:','Epic name:','Nom Epic :','Nombre de Epic:','Epic-Name:'],
unlink:['Scollega account','Unlink account','Délier le compte','Desvincular cuenta','Konto trennen'],
epicSim:['Simulazione: nel sito reale si aprirebbe la pagina ufficiale di Epic Games. Qui non inserire mai la tua password.','Simulation: on the real site the official Epic Games page would open. Never enter your password here.','Simulation : sur le site réel, la page officielle d’Epic Games s’ouvrirait. N’entre jamais ton mot de passe ici.','Simulación: en el sitio real se abriría la página oficial de Epic Games. Nunca escribas aquí tu contraseña.','Simulation: Auf der echten Seite würde sich die offizielle Epic-Games-Seite öffnen. Gib hier niemals dein Passwort ein.'],
epicTest:['Nome Epic di prova','Test Epic name','Nom Epic de test','Nombre de Epic de prueba','Epic-Testname'],
confirm:['Conferma simulazione','Confirm simulation','Confirmer la simulation','Confirmar simulación','Simulation bestätigen'],
annul:['Annulla','Cancel','Annuler','Cancelar','Abbrechen'],
epicInfo:['Il collegamento reale passerà dal login ufficiale Epic: non vediamo né salviamo la tua password.','The real link will use the official Epic login: we never see or store your password.','Le lien réel passera par la connexion officielle Epic : nous ne voyons ni ne stockons ton mot de passe.','La vinculación real usará el inicio de sesión oficial de Epic: no vemos ni guardamos tu contraseña.','Die echte Verknüpfung nutzt den offiziellen Epic-Login: Wir sehen oder speichern dein Passwort nie.'],
link:['Collega account Epic Games','Link Epic Games account','Lier le compte Epic Games','Vincular cuenta de Epic Games','Epic-Games-Konto verknüpfen'],
eloBy:['ELO per modalità','ELO by mode','ELO par mode','ELO por modo','ELO pro Modus'],
settings:['Impostazioni','Settings','Paramètres','Ajustes','Einstellungen'],
language:['Lingua','Language','Langue','Idioma','Sprache'],
wallet:['Wallet','Wallet','Wallet','Wallet','Wallet'],credits:['Crediti','Credits','Crédits','Créditos','Credits'],equiv:['Valore equivalente','Equivalent value','Valeur équivalente','Valor equivalente','Gegenwert'],indic:['(solo indicativo)','(indicative only)','(à titre indicatif)','(solo orientativo)','(nur zur Orientierung)'],symb:['Valore simbolico, non convertibile in denaro reale','Symbolic value, not convertible into real money','Valeur symbolique, non convertible en argent réel','Valor simbólico, no convertible en dinero real','Symbolischer Wert, nicht in echtes Geld umtauschbar'],earn:['Simulazione: ottieni 5 crediti per ogni vittoria. La regola reale è ancora da definire.','Simulation: you earn 5 credits per win. The real rule is still to be defined.','Simulation : tu gagnes 5 crédits par victoire. La règle réelle reste à définir.','Simulación: ganas 5 créditos por victoria. La regla real aún está por definir.','Simulation: Du erhältst 5 Credits pro Sieg. Die echte Regel steht noch nicht fest.'],n_home:['Dashboard','Dashboard','Tableau de bord','Panel','Dashboard'],
n_me:['Profilo','Profile','Profil','Perfil','Profil'],
rk0:['Bronzo','Bronze','Bronze','Bronce','Bronze'],rk1:['Argento','Silver','Argent','Plata','Silber'],rk2:['Oro','Gold','Or','Oro','Gold'],rk3:['Platino','Platinum','Platine','Platino','Platin'],rk4:['Diamante','Diamond','Diamant','Diamante','Diamant'],rk5:['Cavaliere','Knight','Chevalier','Caballero','Ritter']};
D.n_play=D.play;D.n_rank=D.rankT;D.n_team=D.teamsT;D.n_wallet=D.wallet;
const N=(k,a)=>{D[k]=a};
N('signin',['Accedi','Log in','Connexion','Iniciar sesión','Anmelden']);N('signup',['Registrati','Sign up','Inscription','Registrarse','Registrieren']);
N('email',['Email','Email','E-mail','Correo electrónico','E-Mail']);N('password',['Password','Password','Mot de passe','Contraseña','Passwort']);
N('forgot',['Password dimenticata?','Forgot password?','Mot de passe oublié ?','¿Olvidaste la contraseña?','Passwort vergessen?']);
N('sendReset',['Invia link di recupero','Send recovery link','Envoyer le lien de récupération','Enviar enlace de recuperación','Wiederherstellungslink senden']);
N('resetSent',['Se l’email esiste, riceverai un link per reimpostare la password.','If the email exists, you will receive a link to reset your password.','Si l’e-mail existe, tu recevras un lien pour réinitialiser ton mot de passe.','Si el correo existe, recibirás un enlace para restablecer la contraseña.','Falls die E-Mail existiert, erhältst du einen Link zum Zurücksetzen des Passworts.']);
N('checkEmail',['Controlla la tua email per confermare l’account, poi accedi.','Check your email to confirm your account, then log in.','Vérifie ta boîte mail pour confirmer ton compte, puis connecte-toi.','Revisa tu correo para confirmar la cuenta y luego inicia sesión.','Prüfe deine E-Mail, um das Konto zu bestätigen, und melde dich dann an.']);
N('authErr',['Email o password non corretti.','Wrong email or password.','E-mail ou mot de passe incorrect.','Correo o contraseña incorrectos.','E-Mail oder Passwort falsch.']);
N('pwShort',['La password deve avere almeno 8 caratteri.','The password must have at least 8 characters.','Le mot de passe doit contenir au moins 8 caractères.','La contraseña debe tener al menos 8 caracteres.','Das Passwort muss mindestens 8 Zeichen haben.']);
N('newPw',['Nuova password','New password','Nouveau mot de passe','Nueva contraseña','Neues Passwort']);N('savePw',['Salva password','Save password','Enregistrer','Guardar contraseña','Passwort speichern']);
N('pwOk',['Password aggiornata. Ora puoi accedere.','Password updated. You can now log in.','Mot de passe mis à jour. Tu peux te connecter.','Contraseña actualizada. Ya puedes iniciar sesión.','Passwort aktualisiert. Du kannst dich jetzt anmelden.']);
N('back',['Indietro','Back','Retour','Atrás','Zurück']);N('go',['Vai al sito','Go to the site','Aller au site','Ir al sitio','Zur Seite']);
N('genericErr',['Qualcosa è andato storto. Riprova.','Something went wrong. Please try again.','Une erreur est survenue. Réessaie.','Algo salió mal. Inténtalo de nuevo.','Etwas ist schiefgelaufen. Bitte erneut versuchen.']);
N('loading',['Caricamento…','Loading…','Chargement…','Cargando…','Wird geladen…']);
N('banned',['Account sospeso. Contatta lo staff.','Account suspended. Contact the staff.','Compte suspendu. Contacte le staff.','Cuenta suspendida. Contacta con el equipo.','Konto gesperrt. Kontaktiere das Team.']);D.ERR_BANNED=D.banned;
N('ERR_BAD_INPUT',['Dati non validi.','Invalid data.','Données invalides.','Datos no válidos.','Ungültige Daten.']);
N('ERR_IN_MATCH',['Hai già una partita in corso.','You already have a match in progress.','Tu as déjà un match en cours.','Ya tienes una partida en curso.','Du hast bereits ein laufendes Match.']);
N('ERR_NOT_FOUND',['Non trovato.','Not found.','Introuvable.','No encontrado.','Nicht gefunden.']);
N('ERR_TEAM_HAS',['Sei già in una squadra (o lo è il giocatore).','You (or that player) already belong to a team.','Toi (ou ce joueur) fais déjà partie d’une équipe.','Tú (o ese jugador) ya estás en un equipo.','Du (oder der Spieler) bist bereits in einem Team.']);
N('ERR_TEAM_FULL',['La squadra è piena.','The team is full.','L’équipe est complète.','El equipo está completo.','Das Team ist voll.']);
N('ERR_NOT_OWNER',['Solo il capitano può farlo.','Only the captain can do this.','Seul le capitaine peut le faire.','Solo el capitán puede hacerlo.','Nur der Kapitän kann das tun.']);
N('ERR_NO_TEAM',['Non sei in una squadra.','You are not in a team.','Tu n’es dans aucune équipe.','No estás en ningún equipo.','Du bist in keinem Team.']);
N('ERR_DUP',['Esiste già (nome o azione ripetuta).','Already exists (name or repeated action).','Existe déjà (nom ou action répétée).','Ya existe (nombre o acción repetida).','Existiert bereits (Name oder wiederholte Aktion).']);
N('ERR_SELF',['Non puoi farlo su te stesso.','You cannot do this to yourself.','Tu ne peux pas le faire sur toi-même.','No puedes hacerlo contigo mismo.','Das geht nicht mit dir selbst.']);
N('ERR_NOT_PLAYER',['Solo i giocatori della partita possono farlo.','Only players of this match can do this.','Seuls les joueurs du match peuvent le faire.','Solo los jugadores de la partida pueden hacerlo.','Nur Spieler dieses Matches können das tun.']);
N('ERR_CLOSED',['Iscrizioni chiuse.','Registration closed.','Inscriptions fermées.','Inscripciones cerradas.','Anmeldung geschlossen.']);
N('ERR_FULL',['Torneo completo.','Tournament full.','Tournoi complet.','Torneo completo.','Turnier voll.']);
N('ERR_VIP',['Serve il VIP.','VIP required.','VIP requis.','Se requiere VIP.','VIP erforderlich.']);
N('queueNow',['In coda ora: {n}','In queue now: {n}','En file : {n}','En cola ahora: {n}','Jetzt in der Warteschlange: {n}']);
N('waited',['Attesa: {s} s','Waiting: {s} s','Attente : {s} s','Espera: {s} s','Wartezeit: {s} s']);
N('disputed',['Risultato contestato: lo staff verificherà la partita.','Result disputed: the staff will review the match.','Résultat contesté : le staff vérifiera le match.','Resultado en disputa: el equipo revisará la partida.','Ergebnis strittig: Das Team prüft das Match.']);
N('cancelled',['Partita annullata.','Match cancelled.','Match annulé.','Partida cancelada.','Match abgebrochen.']);
N('youReported',['Hai dichiarato il risultato. In attesa dell’altra squadra.','You reported the result. Waiting for the other team.','Tu as déclaré le résultat. En attente de l’autre équipe.','Has declarado el resultado. Esperando al otro equipo.','Du hast das Ergebnis gemeldet. Warte auf das andere Team.']);
N('reportP',['Segnala un giocatore','Report a player','Signaler un joueur','Denunciar a un jugador','Spieler melden']);
N('reasonL',['Motivo (almeno 5 caratteri)','Reason (at least 5 characters)','Motif (au moins 5 caractères)','Motivo (al menos 5 caracteres)','Grund (mindestens 5 Zeichen)']);
N('send',['Invia','Send','Envoyer','Enviar','Senden']);N('reported',['Segnalazione inviata.','Report sent.','Signalement envoyé.','Denuncia enviada.','Meldung gesendet.']);
N('noPlayers',['Nessun giocatore in classifica.','No players on the leaderboard yet.','Aucun joueur au classement.','Aún no hay jugadores en la clasificación.','Noch keine Spieler in der Rangliste.']);
N('player',['Giocatore','Player','Joueur','Jugador','Spieler']);N('wl',['V/S','W/L','V/D','V/D','S/N']);
N('owner',['Capitano','Captain','Capitaine','Capitán','Kapitän']);
N('invIn',['Inviti ricevuti','Invitations received','Invitations reçues','Invitaciones recibidas','Erhaltene Einladungen']);N('invOut',['Inviti in attesa','Pending invitations','Invitations en attente','Invitaciones pendientes','Offene Einladungen']);
N('accept',['Accetta','Accept','Accepter','Aceptar','Annehmen']);N('decline',['Rifiuta','Decline','Refuser','Rechazar','Ablehnen']);N('kick',['Rimuovi','Remove','Retirer','Expulsar','Entfernen']);
N('noInv',['Nessun invito.','No invitations.','Aucune invitation.','Sin invitaciones.','Keine Einladungen.']);N('inviteSent',['Invito inviato.','Invitation sent.','Invitation envoyée.','Invitación enviada.','Einladung gesendet.']);
N('tourT',['Tornei','Tournaments','Tournois','Torneos','Turniere']);N('free',['Gratuito','Free','Gratuit','Gratis','Kostenlos']);
N('tJoin',['Iscriviti','Join','S’inscrire','Inscribirse','Teilnehmen']);N('tLeave',['Annulla iscrizione','Leave','Se désinscrire','Cancelar inscripción','Abmelden']);
N('ents',['{n}/{m} iscritti','{n}/{m} entered','{n}/{m} inscrits','{n}/{m} inscritos','{n}/{m} angemeldet']);N('tNone',['Nessun torneo disponibile.','No tournaments available.','Aucun tournoi disponible.','No hay torneos disponibles.','Keine Turniere verfügbar.']);
N('ts_open',['Iscrizioni aperte','Registration open','Inscriptions ouvertes','Inscripciones abiertas','Anmeldung offen']);N('ts_closed',['Iscrizioni chiuse','Registration closed','Inscriptions fermées','Inscripciones cerradas','Anmeldung geschlossen']);
N('ts_running',['In corso','Running','En cours','En curso','Läuft']);N('ts_finished',['Concluso','Finished','Terminé','Finalizado','Beendet']);N('ts_cancelled',['Annullato','Cancelled','Annulé','Cancelado','Abgesagt']);N('ts_draft',['Bozza','Draft','Brouillon','Borrador','Entwurf']);
N('starts',['Inizio','Starts','Début','Inicio','Beginn']);
N('earn',['Saldo iniziale 100 crediti. Ogni vittoria verificata dà +5 crediti, ogni sconfitta verificata −5.','Starting balance 100 credits. Each verified win gives +5 credits, each verified loss −5.','Solde initial : 100 crédits. Chaque victoire vérifiée donne +5 crédits, chaque défaite vérifiée −5.','Saldo inicial de 100 créditos. Cada victoria verificada da +5 créditos y cada derrota verificada −5.','Startguthaben 100 Credits. Jeder verifizierte Sieg bringt +5 Credits, jede verifizierte Niederlage −5.']);
N('hist',['Storico movimenti','Transaction history','Historique des mouvements','Historial de movimientos','Verlauf der Buchungen']);
N('bal',['Saldo','Balance','Solde','Saldo','Kontostand']);N('chg',['Variazione','Change','Variation','Variación','Änderung']);
N('k_signup',['Bonus iniziale','Starting bonus','Bonus initial','Bono inicial','Startbonus']);D.k_win=D.win;D.k_loss=D.loss;
N('prog',['Premio virtuale a 10.000 crediti','Virtual reward at 10,000 credits','Récompense virtuelle à 10 000 crédits','Premio virtual a 10.000 créditos','Virtuelle Belohnung bei 10.000 Credits']);
N('unlocked',['Sbloccato: premio virtuale Red Knight Elite','Unlocked: Red Knight Elite virtual reward','Débloqué : récompense virtuelle Red Knight Elite','Desbloqueado: premio virtual Red Knight Elite','Freigeschaltet: virtuelle Belohnung Red Knight Elite']);
N('noMov',['Nessun movimento.','No transactions.','Aucun mouvement.','Sin movimientos.','Keine Buchungen.']);
N('perMonth',['al mese','per month','par mois','al mes','pro Monat']);
N('vip1',['Badge VIP esclusivo','Exclusive VIP badge','Badge VIP exclusif','Insignia VIP exclusiva','Exklusives VIP-Abzeichen']);
N('vip2',['Sezione Snipe con anteprima degli Snipe disponibili','Snipe section with early preview of available Snipes','Section Snipe avec aperçu des Snipes disponibles','Sección Snipe con vista previa de los Snipes disponibles','Snipe-Bereich mit Vorschau auf verfügbare Snipes']);
N('vip3',['Statistiche avanzate','Advanced statistics','Statistiques avancées','Estadísticas avanzadas','Erweiterte Statistiken']);
N('vip4',['Profilo personalizzato','Customised profile','Profil personnalisé','Perfil personalizado','Individuelles Profil']);
N('vipFair',['Il VIP non dà alcun vantaggio nel matchmaking, nell’ELO o nei crediti e non prevede premi in denaro legati ai risultati.','VIP gives no advantage in matchmaking, ELO or credits and includes no cash prizes tied to results.','Le VIP ne donne aucun avantage en matchmaking, ELO ou crédits et ne prévoit aucun gain en argent lié aux résultats.','El VIP no da ninguna ventaja en el emparejamiento, el ELO ni los créditos y no incluye premios en dinero ligados a los resultados.','VIP bringt keinen Vorteil bei Matchmaking, ELO oder Credits und enthält keine Geldpreise für Ergebnisse.']);
N('vipCond',['Condizioni: abbonamento mensile da 3,00 € con rinnovo automatico ogni mese fino a disdetta. Pagamento sicuro con Stripe: non vediamo né salviamo i dati della tua carta. Puoi disdire quando vuoi da Profilo › Gestisci abbonamento: il VIP resta attivo fino alla fine del periodo già pagato. Il VIP si paga solo in denaro, non con i crediti del Wallet.','Terms: monthly subscription of €3.00, renewed automatically every month until cancelled. Secure payment with Stripe: we never see or store your card details. You can cancel any time from Profile › Manage subscription: VIP stays active until the end of the period already paid. VIP is paid only with money, never with Wallet credits.','Conditions : abonnement mensuel de 3,00 €, renouvelé automatiquement chaque mois jusqu’à résiliation. Paiement sécurisé avec Stripe : nous ne voyons ni ne stockons les données de ta carte. Tu peux résilier à tout moment depuis Profil › Gérer l’abonnement : le VIP reste actif jusqu’à la fin de la période déjà payée. Le VIP se paie uniquement en argent, jamais avec les crédits du Wallet.','Condiciones: suscripción mensual de 3,00 €, con renovación automática cada mes hasta su cancelación. Pago seguro con Stripe: no vemos ni guardamos los datos de tu tarjeta. Puedes cancelar cuando quieras desde Perfil › Gestionar suscripción: el VIP sigue activo hasta el final del periodo ya pagado. El VIP se paga solo con dinero, nunca con créditos del Wallet.','Bedingungen: Monatsabo für 3,00 €, verlängert sich jeden Monat automatisch bis zur Kündigung. Sichere Zahlung über Stripe: Wir sehen oder speichern deine Kartendaten nie. Du kannst jederzeit unter Profil › Abo verwalten kündigen: Das VIP bleibt bis zum Ende des bezahlten Zeitraums aktiv. VIP wird nur mit Geld bezahlt, nie mit Wallet-Credits.']);
N('vipAcc',['Ho letto le condizioni e accetto il rinnovo automatico mensile di 3,00 €.','I have read the terms and accept the automatic monthly renewal of €3.00.','J’ai lu les conditions et j’accepte le renouvellement mensuel automatique de 3,00 €.','He leído las condiciones y acepto la renovación mensual automática de 3,00 €.','Ich habe die Bedingungen gelesen und akzeptiere die automatische monatliche Verlängerung von 3,00 €.']);
N('vipSub',['Abbonati a 3,00 € al mese','Subscribe for €3.00 per month','S’abonner pour 3,00 € par mois','Suscribirse por 3,00 € al mes','Für 3,00 € pro Monat abonnieren']);
N('vipManage',['Gestisci abbonamento','Manage subscription','Gérer l’abonnement','Gestionar suscripción','Abo verwalten']);
N('vipOn',['VIP attivo','VIP active','VIP actif','VIP activo','VIP aktiv']);N('vipOff',['Non attivo','Not active','Inactif','Inactivo','Nicht aktiv']);
N('vipEnds',['Termina il {d}, non si rinnova','Ends on {d}, will not renew','Se termine le {d}, sans renouvellement','Termina el {d}, no se renueva','Endet am {d}, keine Verlängerung']);
N('vipRenew',['Prossimo rinnovo il {d}','Next renewal on {d}','Prochain renouvellement le {d}','Próxima renovación el {d}','Nächste Verlängerung am {d}']);
N('vipDiscover',['Scopri il VIP · 3,00 € al mese','Discover VIP · €3.00 per month','Découvrir le VIP · 3,00 € par mois','Descubre el VIP · 3,00 € al mes','VIP entdecken · 3,00 € pro Monat']);
N('snipeLocked',['Sezione riservata ai VIP, con anteprima degli Snipe disponibili.','VIP-only section, with early preview of available Snipes.','Section réservée aux VIP, avec aperçu des Snipes disponibles.','Sección reservada a VIP, con vista previa de los Snipes disponibles.','Nur für VIP, mit Vorschau auf verfügbare Snipes.']);
N('snipePrev',['Anteprima VIP','VIP preview','Aperçu VIP','Vista previa VIP','VIP-Vorschau']);
N('snipeNone',['Nessuno Snipe disponibile al momento.','No Snipe available right now.','Aucun Snipe disponible pour le moment.','Ningún Snipe disponible ahora.','Derzeit kein Snipe verfügbar.']);
N('streak',['Miglior serie di vittorie (ultime 30 partite)','Best win streak (last 30 matches)','Meilleure série de victoires (30 derniers matchs)','Mejor racha de victorias (últimas 30 partidas)','Beste Siegesserie (letzte 30 Spiele)']);
N('played',['Partite','Matches','Matchs','Partidas','Spiele']);N('avgElo',['ELO medio','Avg. ELO','ELO moyen','ELO medio','Ø ELO']);
N('titleL',['Titolo (max 24 caratteri)','Title (max 24 characters)','Titre (24 caractères max)','Título (máx. 24 caracteres)','Titel (max. 24 Zeichen)']);N('colorL',['Colore del nome','Name colour','Couleur du nom','Color del nombre','Namensfarbe']);
N('c_red',['Rosso','Red','Rouge','Rojo','Rot']);N('c_gold',['Oro','Gold','Or','Oro','Gold']);N('c_ice',['Ghiaccio','Ice','Glace','Hielo','Eis']);N('c_violet',['Viola','Violet','Violet','Violeta','Violett']);
N('save',['Salva','Save','Enregistrer','Guardar','Speichern']);N('saved',['Salvato.','Saved.','Enregistré.','Guardado.','Gespeichert.']);
N('epicErr',['Collegamento Epic non disponibile al momento.','Epic linking is not available right now.','La liaison Epic n’est pas disponible pour le moment.','La vinculación con Epic no está disponible ahora.','Die Epic-Verknüpfung ist derzeit nicht verfügbar.']);
N('epicDone',['Account Epic collegato.','Epic account linked.','Compte Epic lié.','Cuenta de Epic vinculada.','Epic-Konto verknüpft.']);
N('adminP',['Pannello admin','Admin panel','Panneau admin','Panel de administración','Admin-Bereich']);
D.n_tour=D.tourT;D.n_vip=['VIP','VIP','VIP','VIP','VIP'];

let L=0;try{const s=localStorage.getItem('rka-lang');if(LC.includes(s))L=LC.indexOf(s)}catch(e){}
const t=(k,v={})=>((D[k]||[])[L]??k).replace(/\{(\w+)\}/g,(_,x)=>v[x]??'');
const setLang=i=>{L=i;try{localStorage.setItem('rka-lang',LC[i])}catch(e){}document.documentElement.lang=LC[i]};document.documentElement.lang=LC[L];
const langSel=(open)=>`<div class="lw"><button class="lb" data-a="lmenu" aria-haspopup="true" aria-expanded="${!!open}" aria-label="${t('language')}"><span class="fl">${FL[L]}</span><span>${LN[L]}</span></button>${open?`<div class="lm">${LC.map((c,i)=>`<button class="li ${i===L?'on':''}" data-a="lang" data-l="${i}"><span class="fl">${FL[i]}</span>${LN[i]}</button>`).join('')}</div>`:''}</div>`;
```

auth.js 3 KB

```
let mode='in',msg='',ok=false,lo=false;const A=document.getElementById('app'),$=s=>document.querySelector(s);
sb.auth.getSession().then(({data})=>{if(data.session)location.href='app.html'});
function draw(){const up=mode==='up',fg=mode==='forgot';
 A.innerHTML=`<div class="tb" style="padding:16px 16px 0">${langSel(lo)}</div><main style="margin:auto;max-width:440px;padding-top:4vh"><div class="auth-art">${GF.art(420)}</div><div class="logo d">${GF.logo(40)}<span>RED KNIGHT<br><span class="rd">ARENA</span></span></div><h1 class="d" style="font-size:52px;line-height:1">${t('tag1')}<br>${t('tag2')}</h1>
 <div class="pn" style="margin-top:24px">${fg?`<h2 class="d" style="font-size:26px">${t('forgot')}</h2>`:`<div style="display:flex;gap:8px;margin-bottom:8px"><button class="ch ${up?'':'on'}" style="flex:1" data-a="m" data-m="in">${t('signin')}</button><button class="ch ${up?'on':''}" style="flex:1" data-a="m" data-m="up">${t('signup')}</button></div>`}
 ${up?`<label for="n">${t('nick')}</label><input id="n" maxlength="20" autocomplete="username">`:''}<label for="e">${t('email')}</label><input id="e" type="email" autocomplete="email">
 ${fg?'':`<label for="p">${t('password')}</label><input id="p" type="password" autocomplete="${up?'new-password':'current-password'}">`}
 <button class="bt w" style="margin-top:16px" data-a="go">${fg?t('sendReset'):up?t('signup'):t('signin')}</button>
 ${mode==='in'?`<button class="ch" style="margin-top:12px;border:0" data-a="m" data-m="forgot">${t('forgot')}</button>`:''}${fg?`<button class="ch" style="margin-top:12px;border:0" data-a="m" data-m="in">${t('back')}</button>`:''}
 <p class="${ok?'ok':'no'}" role="alert" style="margin-top:10px">${msg}</p></div></main>`}
document.addEventListener('click',async e=>{const x=e.target.closest('[data-a]');if(!x){if(lo){lo=false;draw()}return}const a=x.dataset.a;
 if(a==='lmenu'){lo=!lo;draw()}
 else if(a==='lang'){setLang(+x.dataset.l);lo=false;draw()}
 else if(a==='m'){mode=x.dataset.m;msg='';ok=false;draw()}
 else if(a==='go'){msg='';ok=false;const email=$('#e').value.trim(),pw=$('#p')?$('#p').value:'';
  try{
   if(mode==='forgot'){await sb.auth.resetPasswordForEmail(email,{redirectTo:location.origin+location.pathname.replace(/[^/]*$/,'')+'reset.html'});ok=true;msg=t('resetSent')}
   else if(mode==='in'){const{error}=await sb.auth.signInWithPassword({email,password:pw});if(error)msg=t('authErr');else return location.href='app.html'}
   else{const nick=$('#n').value.trim();if(nick.length<3)msg=t('nickErr');else if(pw.length<8)msg=t('pwShort');
    else{const{data,error}=await sb.auth.signUp({email,password:pw,options:{data:{nickname:nick}}});
     if(error)msg=/database|already|registered/i.test(error.message)?t('ERR_DUP'):t('genericErr');else if(data.session)return location.href='app.html';else{ok=true;msg=t('checkEmail')}}}
  }catch(err){console.error(err);msg=t('genericErr')}
  const v={n:$('#n')?.value,e:$('#e')?.value};draw();if(v.n!=null&&$('#n'))$('#n').value=v.n;if($('#e'))$('#e').value=v.e}});
draw();
```

app.js 26 KB

```
const F=['1v1','2v2','3v3'],MN={boxfight:'Boxfight',realistics:'Realistics',zonewars:'Zone Wars'},RK=[0,900,1100,1300,1500,1800],ACC={red:'#e0212f',gold:'#e6b422',ice:'#6ecbff',violet:'#a678ff'};
const NAV=['home','play','rank','team','tour','wallet','vip','me'],$=s=>document.querySelector(s);
let me,prof={},pref={f:'1v1',m:'boxfight'},curMatch=null,tick=null,lo=false,rtok=0,fresh=true,repOpen=false;
try{const p=JSON.parse(localStorage.getItem('rka-pref')||'null');if(p&&F.includes(p.f)&&MN[p.m])pref=p}catch(e){}
const savePref=()=>{try{localStorage.setItem('rka-pref',JSON.stringify(pref))}catch(e){}};
const rank=e=>{let i=0;RK.forEach((r,k)=>{if(e>=r)i=k});const n=RK[i+1];return{i,n:t('rk'+i),p:n?Math.round((e-RK[i])/(n-RK[i])*100):100}};
const eur=c=>new Intl.NumberFormat(LC[L],{style:'currency',currency:'EUR'}).format(c/100);
const fdt=d=>new Date(d).toLocaleString(LC[L],{dateStyle:'short',timeStyle:'short'}),fd=d=>d?new Date(d).toLocaleDateString(LC[L]):'—';
const vb=p=>p?.is_vip?' <span class="vip">VIP</span>':'';
const err=e=>{const m=String(e?.message||''),c=m.match(/ERR_[A-Z_]+/);if(c&&D[c[0]])return t(c[0]);if(/duplicate key|already exists/i.test(m))return t('ERR_DUP');return t('genericErr')};
const toast=m=>{const x=document.createElement('div');x.className='toast';x.textContent=m;document.body.appendChild(x);setTimeout(()=>x.remove(),3500)};
const key=()=>{const h=location.hash.slice(1);return NAV.includes(h)?h:'home'};
const go=k=>{fresh=true;if(location.hash==='#'+k)render();else location.hash=k};
const navHtml=k=>NAV.map(a=>`<button class="nv ${a===k?'on':''}" data-a="go" data-k="${a}"><i class="dot"></i>${t('n_'+a)}</button>`).join('');
const rpc=async(fn,args,ok)=>{const{data,error}=await sb.rpc(fn,args);if(error){toast(err(error));return{error}}if(ok)toast(t(ok));return{data}};
const logo=`<div class="logo d">${GF.logo(34)}<span>RED KNIGHT<br><span class="rd">ARENA</span></span></div>`;
const row=(a,b)=>`<div class="row"><span style="flex:1">${a}</span>${b||''}</div>`;
const H=s=>`<h1 class="d" style="font-size:40px;margin-bottom:16px">${s}</h1>`;

async function render(){
 const tok=++rtok;lo=false;clearInterval(tick);tick=null;
 if(prof.banned){$('#app').innerHTML=`<main style="padding:40px 16px"><h1 class="d" style="font-size:40px">${t('banned')}</h1><button class="bt gh" data-a="out" style="max-width:240px;margin-top:16px">${t('out')}</button></main>`;return}
 const k=key();
 $('#app').innerHTML=`<div class="app"><aside>${logo}${navHtml(k)}${prof.role==='admin'?`<a class="nv" href="admin.html"><i class="dot"></i>${t('adminP')}</a>`:''}<div class="pn" style="margin:auto 0 0;padding:14px"><b>${esc(prof.nickname)}${vb(prof)}</b><button class="nv" style="margin-top:6px" data-a="out">${t('out')}</button></div></aside><main><div class="tb">${langSel(false)}</div><div id="vw"><p class="mu">${t('loading')}</p></div></main></div><nav>${navHtml(k)}</nav>`;
 try{const html=await V[k]();if(tok!==rtok)return;const vw=$('#vw');vw.innerHTML=html;if(fresh){vw.className='view';fresh=false}if(AFTER[k])AFTER[k]()}
 catch(e){console.error(e);if(tok===rtok)$('#vw').innerHTML=`<p class="no">${err(e)}</p>`}
}

async function vHome(){
 const[{data:rt},{data:hs},{data:w},{data:qc}]=await Promise.all([
  sb.from('ratings').select('format,mode,elo,wins,losses').eq('user_id',me.id),
  sb.from('match_players').select('team,elo_change,matches!inner(format,mode,status,winner_team,created_at)').eq('user_id',me.id).eq('matches.status','done').limit(40),
  sb.from('wallets').select('balance').eq('user_id',me.id).maybeSingle(),sb.rpc('queue_counts')]);
 const R=rt||[],best=R.length?Math.max(...R.map(x=>x.elo)):1000,wins=R.reduce((a,x)=>a+x.wins,0),n=wins+R.reduce((a,x)=>a+x.losses,0),rk=rank(best),bal=w?.balance??0;
 const h=(hs||[]).sort((a,b)=>b.matches.created_at.localeCompare(a.matches.created_at)).slice(0,5);
 const qn=k=>Object.entries(qc||{}).filter(([x])=>x.endsWith('|'+k)).reduce((a,[,c])=>a+c,0);
 return `<div class="herob"><div class="art">${GF.art(260)}</div><div class="top" style="margin:0"><div><p class="mu">${t('hi')}</p><h1 class="d" style="font-size:44px;line-height:1.1">${esc(prof.nickname)}${vb(prof)}</h1></div><button class="bt" data-a="go" data-k="play">${t('search')}</button></div></div>
 <div class="g"><div class="pn"><p class="mu">${t('stElo')}</p><p class="d big">${best}</p></div><div class="pn"><p class="mu">${t('stRank')}</p><div class="mi">${GF.rank(rk.i,44)}<p class="d big">${rk.n}</p></div><div class="bar"><i style="width:${rk.p}%"></i></div></div><div class="pn"><p class="mu">${t('stWins')}</p><p class="d big">${wins}</p><p class="mu">${n?t('stPct',{p:Math.round(wins/n*100),n}):t('stNone')}</p></div>
 <div class="pn mode" data-a="go" data-k="wallet"><p class="mu">${t('wallet')}</p><p class="d big">${bal}</p><p class="mu">${t('equiv')}: <b>${eur(bal)}</b> ${t('indic')}</p><p class="mu sm">${t('symb')}</p></div></div>
 <h2 class="d" style="font-size:26px;margin:28px 0 12px">${t('modes')}</h2><div class="g">${Object.keys(MN).map(k=>`<div class="pn mode" data-a="mode" data-m="${k}"><div class="mi">${GF.mode(k,34)}<h3 class="d" style="font-size:34px">${MN[k]}</h3></div><p class="mu" style="margin:4px 0 14px">${t('sub_'+k)}</p><span class="ch">1V1</span> <span class="ch">2V2</span> <span class="ch">3V3</span><p class="mu sm" style="margin-top:12px">${t('queueNow',{n:qn(k)})}</p></div>`).join('')}</div>
 <div class="pn" style="margin-top:16px"><h2 class="d" style="font-size:26px">${t('last')}</h2>${h.map(x=>row(`${x.matches.format.toUpperCase()} ${MN[x.matches.mode]}`,`<span class="${x.team===x.matches.winner_team?'ok':'no'}">${t(x.team===x.matches.winner_team?'win':'loss')}</span><b>${x.elo_change>0?'+':''}${x.elo_change}</b>`)).join('')||`<p class="mu" style="margin-top:8px">${t('lastEmpty')}</p>`}</div>`}

async function vPlay(){
 const[{data:q},{data:cur},{data:qc}]=await Promise.all([sb.from('queue_entries').select('*').eq('user_id',me.id).maybeSingle(),
  sb.from('match_players').select('match_id,matches!inner(status)').eq('user_id',me.id).eq('matches.status','live'),sb.rpc('queue_counts')]);
 if(cur?.length){curMatch=cur[0].match_id;go('match');return ''}
 const cnt=(f,m)=>(qc||{})[f+'|'+m]||0;
 if(q)return `<div class="pn" style="text-align:center;padding:40px 20px"><div class="ring"></div><h2 class="d" style="font-size:30px">${t('searching',{f:q.format.toUpperCase(),m:MN[q.mode]})}</h2><p class="mu" style="margin:6px 0">${t('searchSub')}</p><p class="mu" id="wt" data-s="${esc(q.joined_at)}"></p><p class="mu">${t('queueNow',{n:cnt(q.format,q.mode)})}</p><button class="bt gh" style="margin-top:16px" data-a="cancelq">${t('cancel')}</button></div>`;
 return `${H(t('play'))}<div class="pn"><p class="mu" style="margin-bottom:8px">${t('format')}</p><div style="display:flex;gap:8px;margin-bottom:20px">${F.map(f=>`<button class="ch ${f===pref.f?'on':''}" data-a="fmt" data-f="${f}">${f.toUpperCase()}</button>`).join('')}</div>
 <div class="g">${Object.keys(MN).map(k=>`<button class="pn mode" data-a="md" data-m="${k}" style="text-align:left;color:inherit;font:inherit;border-color:${k===pref.m?'var(--rd)':'var(--ln)'};background:${k===pref.m?'#2a1317':'var(--p)'}"><div class="mi">${GF.mode(k,30)}<h3 class="d" style="font-size:30px">${MN[k]}</h3></div><p class="mu">${t('sub_'+k)}</p><p class="mu sm" style="margin-top:8px">${t('queueNow',{n:cnt(pref.f,k)})}</p></button>`).join('')}</div>
 <button class="bt w" style="margin-top:20px" data-a="join">${t('searchBtn',{f:pref.f.toUpperCase(),m:MN[pref.m]})}</button></div>`}

async function vMatch(){
 if(!curMatch){const{data}=await sb.from('match_players').select('match_id,matches!inner(status)').eq('user_id',me.id).in('matches.status',['live','disputed']).limit(1);
  if(data?.length)curMatch=data[0].match_id;else{go('play');return ''}}
 const[{data:m},{data:p},{data:rep}]=await Promise.all([sb.from('matches').select('*').eq('id',curMatch).maybeSingle(),sb.from('match_players').select('team,elo_change,user_id,profiles(nickname,is_vip)').eq('match_id',curMatch),sb.from('match_reports').select('winner_team').eq('match_id',curMatch).eq('user_id',me.id).maybeSingle()]);
 if(!m){curMatch=null;go('play');return ''}
 const P=p||[],{data:ep}=await sb.from('epic_links').select('user_id,epic_name').in('user_id',P.map(x=>x.user_id)),en=Object.fromEntries((ep||[]).map(x=>[x.user_id,x.epic_name])),mine=P.some(x=>x.user_id===me.id);
 const tm=i=>`<div class="pn"><h3 class="d" style="font-size:26px">${t('teamN',{n:i+1})}${m.winner_team===i+1?' · '+t('winner'):''}</h3>${P.filter(x=>x.team===i+1).map(x=>`<p style="padding:4px 0">${esc(x.profiles?.nickname)}${vb(x.profiles)}<br><span class="mu sm">Epic: ${en[x.user_id]?esc(en[x.user_id]):t('epicNo')}</span>${m.status==='done'&&x.elo_change!=null?` <b class="${x.elo_change>=0?'ok':'no'}">ELO ${x.elo_change>0?'+':''}${x.elo_change}</b>`:''}</p>`).join('')}</div>`;
 const st={live:t('found'),disputed:t('disputed'),cancelled:t('cancelled'),done:t('done')}[m.status]||'';
 const others=P.filter(x=>x.user_id!==me.id);
 return `${H(m.format.toUpperCase()+' '+MN[m.mode])}<p class="mu" style="margin-bottom:16px">${st}</p><div class="g g2">${tm(0)}${tm(1)}</div>
 ${m.status==='live'&&mine?`<div style="display:flex;gap:12px;flex-wrap:wrap"><button class="bt" data-a="win" data-w="1">${t('w1')}</button><button class="bt gh" data-a="win" data-w="2">${t('w2')}</button></div><p class="mu" style="margin-top:12px">${rep?t('youReported'):t('agree')}</p>`:''}
 ${m.status!=='live'?`<button class="bt" data-a="newm">${t('newM')}</button>`:''}
 ${mine&&others.length?`<div class="pn" style="margin-top:20px"><button class="bt gh sm" data-a="repo">${t('reportP')}</button>${repOpen?`<label for="rp">${t('player')}</label><select id="rp">${others.map(x=>`<option value="${x.user_id}">${esc(x.profiles?.nickname)}</option>`).join('')}</select><label for="rr">${t('reasonL')}</label><textarea id="rr" rows="3" maxlength="500"></textarea><button class="bt" style="margin-top:12px" data-a="sendrep">${t('send')}</button>`:''}</div>`:''}`}

async function vRank(){
 const{data}=await sb.from('ratings').select('elo,wins,losses,user_id,profiles(nickname,is_vip)').eq('format',pref.f).eq('mode',pref.m).or('wins.gt.0,losses.gt.0').order('elo',{ascending:false}).limit(100);
 return `${H(t('rankT'))}<div class="pn"><div style="display:flex;gap:8px;flex-wrap:wrap;margin-bottom:12px">${F.map(x=>`<button class="ch ${x===pref.f?'on':''}" data-a="fmt" data-f="${x}">${x.toUpperCase()}</button>`).join('')}<span style="width:12px"></span>${Object.keys(MN).map(k=>`<button class="ch ${k===pref.m?'on':''}" data-a="md" data-m="${k}">${MN[k]}</button>`).join('')}</div>
 ${(data||[]).map((x,i)=>`<div class="row ${x.user_id===me.id?'me':''}"><b class="d ${i<3?'rd':''}" style="font-size:22px;width:32px">${i+1}</b><span style="flex:1">${esc(x.profiles?.nickname)}${vb(x.profiles)}<br><span class="mu sm">${x.wins} ${t('wl')} ${x.losses}</span></span><span class="mi">${GF.rank(rank(x.elo).i,26)}<span class="ch">${rank(x.elo).n}</span></span><b style="width:52px;text-align:right">${x.elo}</b></div>`).join('')||`<p class="mu">${t('noPlayers')}</p>`}</div>`}

async function vTeam(){
 const{data:mm}=await sb.from('team_members').select('team_id,teams(id,name,owner_id)').eq('user_id',me.id).maybeSingle();
 const{data:inv}=await sb.from('team_invites').select('id,teams(name),profiles!team_invites_from_user_fkey(nickname)').eq('to_user',me.id).eq('status','pending');
 const invHtml=`<div class="pn"><h3 class="d" style="font-size:24px">${t('invIn')}</h3>${(inv||[]).map(x=>row(`${esc(x.teams?.name)} <span class="mu sm">· ${esc(x.profiles?.nickname)}</span>`,`<button class="bt sm" data-a="accept" data-id="${x.id}">${t('accept')}</button> <button class="bt gh sm" data-a="decline" data-id="${x.id}">${t('decline')}</button>`)).join('')||`<p class="mu">${t('noInv')}</p>`}</div>`;
 if(!mm)return `${H(t('teamsT'))}<div class="pn"><label for="tn">${t('teamName')}</label><input id="tn" maxlength="20" autocomplete="off"><button class="bt w" style="margin-top:16px" data-a="mkteam">${t('create')}</button></div>${invHtml}`;
 const[{data:mem},{data:out}]=await Promise.all([sb.from('team_members').select('user_id,joined_at,profiles(nickname,is_vip)').eq('team_id',mm.team_id).order('joined_at'),sb.from('team_invites').select('id,profiles!team_invites_to_user_fkey(nickname)').eq('team_id',mm.team_id).eq('status','pending')]);
 const own=mm.teams?.owner_id===me.id;
 return `${H(t('teamsT'))}<div class="pn"><h2 class="d" style="font-size:30px">${esc(mm.teams?.name)}</h2><p class="mu" style="margin-bottom:8px">${t('players',{n:(mem||[]).length})}</p>
 ${(mem||[]).map(x=>row(`${esc(x.profiles?.nickname)}${vb(x.profiles)}`,`<span class="pill ${x.user_id===mm.teams?.owner_id?'on':''}">${x.user_id===mm.teams?.owner_id?t('owner'):t('member')}</span>${own&&x.user_id!==me.id?` <button class="bt gh sm" data-a="kick" data-u="${x.user_id}">${t('kick')}</button>`:''}`)).join('')}
 ${(out||[]).map(x=>row(esc(x.profiles?.nickname),`<span class="pill">${t('invOut')}</span>`)).join('')}
 ${own?`<label for="fn">${t('invLabel')}</label><div style="display:flex;gap:8px"><input id="fn" maxlength="20" autocomplete="off"><button class="bt" data-a="inv">${t('inv')}</button></div>`:''}
 <button class="bt gh" style="margin-top:16px" data-a="leave">${t('leave')}</button></div>${invHtml}`}

async function vTour(){
 const{data}=await sb.from('tournaments').select('*,tournament_entries(user_id)').order('starts_at',{ascending:true});
 return H(t('tourT'))+((data||[]).map(x=>{const n=x.tournament_entries.length,mine=x.tournament_entries.some(e=>e.user_id===me.id);
  return `<div class="pn"><h3 class="d" style="font-size:28px">${esc(x.name)}</h3><p class="mu">${x.format.toUpperCase()} ${MN[x.mode]} · ${t('free')}${x.starts_at?' · '+t('starts')+' '+fdt(x.starts_at):''}</p><p class="mu" style="margin-bottom:12px">${t('ents',{n,m:x.max_players})} · ${t('ts_'+x.status)}</p>${x.status==='open'?(mine?`<button class="bt gh" data-a="tleave" data-id="${x.id}">${t('tLeave')}</button>`:n>=x.max_players?'':`<button class="bt" data-a="tjoin" data-id="${x.id}">${t('tJoin')}</button>`):''}</div>`}).join('')||`<p class="mu">${t('tNone')}</p>`)}

async function vWallet(){
 const[{data:w},{data:tx},{data:rw}]=await Promise.all([sb.from('wallets').select('balance').eq('user_id',me.id).maybeSingle(),sb.from('wallet_transactions').select('kind,amount,balance_after,created_at,matches(format,mode)').eq('user_id',me.id).order('created_at',{ascending:false}).limit(100),sb.from('rewards').select('code').eq('user_id',me.id)]);
 const b=w?.balance??0;
 return `${H(t('wallet'))}<div class="pn"><p class="mu">${t('credits')}</p><p class="d big">${b}</p><p>${t('equiv')}: <b>${eur(b)}</b> <span class="mu">${t('indic')}</span></p><p class="warn">${t('symb')}</p><p class="mu sm">${t('earn')}</p></div>
 <div class="pn"><h3 class="d" style="font-size:24px">${t('prog')}</h3><div class="bar"><i style="width:${Math.min(100,b/100)}%"></i></div><p class="${rw?.length?'ok':'mu'}" style="margin-top:6px">${rw?.length?t('unlocked'):b+' / 10000'}</p></div>
 <div class="pn"><h3 class="d" style="font-size:24px">${t('hist')}</h3>${(tx||[]).map(x=>row(`${t('k_'+x.kind)}${x.matches?` <span class="mu sm">${x.matches.format.toUpperCase()} ${MN[x.matches.mode]}</span>`:''}<br><span class="mu sm">${fdt(x.created_at)}</span>`,`<span style="text-align:right"><b class="${x.amount>=0?'ok':'no'}">${x.amount>0?'+':''}${x.amount}</b> <span class="mu sm">(${x.amount>0?'+':''}${eur(x.amount)})</span><br><span class="mu sm">${t('bal')}: ${x.balance_after}</span></span>`)).join('')||`<p class="mu">${t('noMov')}</p>`}</div>`}

async function vVip(){
 const[{data:s},{data:pr}]=await Promise.all([sb.from('subscriptions').select('*').eq('user_id',me.id).maybeSingle(),sb.from('profiles').select('is_vip,vip_title,vip_accent').eq('id',me.id).maybeSingle()]),on=!!pr?.is_vip;
 let extra=`<div class="pn"><h3 class="d" style="font-size:24px">Snipe</h3><p class="mu">${t('snipeLocked')}</p></div>`;
 if(on){const[{data:sn},{data:st}]=await Promise.all([sb.from('snipes').select('*').order('starts_at',{ascending:true}),sb.rpc('vip_stats')]);
  const rec=st?.recent||[];let best=0,run=0;rec.forEach(r=>{run=r.won?run+1:0;best=Math.max(best,run)});
  extra=`<div class="pn"><h3 class="d" style="font-size:24px">Snipe</h3>${(sn||[]).map(x=>`<div class="row" style="display:block"><b>${esc(x.title)}</b>${x.public_from&&new Date(x.public_from)<=new Date()?'':` <span class="vip">${t('snipePrev')}</span>`}<p class="mu">${esc(x.description||'')}</p><p class="mu sm">${x.starts_at?fdt(x.starts_at):''}</p></div>`).join('')||`<p class="mu">${t('snipeNone')}</p>`}</div>
  <div class="pn"><h3 class="d" style="font-size:24px">${t('vip3')}</h3><p>${t('streak')}: <b>${best}</b></p><div style="display:flex;gap:3px;align-items:flex-end;height:60px;margin:10px 0">${rec.map(r=>`<i style="flex:1;height:${Math.min(60,10+Math.abs(r.elo_change||0)*2)}px;background:${r.won?'#4cd68a':'#ff6b75'};border-radius:2px"></i>`).join('')}</div>
  ${(st?.by_mode||[]).map(x=>row(`${esc(x.format.toUpperCase())} ${esc(MN[x.mode]||x.mode)}<br><span class="mu sm">${x.played} ${t('played')} · ${Math.round(x.wins/x.played*100)}% ${t('stWins')}</span>`,`<b>${x.avg_elo>0?'+':''}${x.avg_elo}</b> <span class="mu sm">${t('avgElo')}</span>`)).join('')}</div>
  <div class="pn"><h3 class="d" style="font-size:24px">${t('vip4')}</h3><label for="vt">${t('titleL')}</label><input id="vt" maxlength="24" value="${esc(pr.vip_title||'')}"><label for="va">${t('colorL')}</label><select id="va">${Object.keys(ACC).map(k=>`<option value="${k}" ${k===(pr.vip_accent||'red')?'selected':''}>${t('c_'+k)}</option>`).join('')}</select><button class="bt" data-a="vips">${t('save')}</button></div>`}
 return `${H('VIP')}<div class="pn"><h3 class="d" style="font-size:30px">Red Knight VIP <span class="vip">VIP</span></h3><p class="d big">3,00 € <span class="mu" style="font-size:1rem;font-family:Inter,sans-serif">${t('perMonth')}</span></p><ul><li>${t('vip1')}</li><li>${t('vip2')}</li><li>${t('vip3')}</li><li>${t('vip4')}</li></ul><p class="warn">${t('vipFair')}</p><p class="mu sm">${t('vipCond')}</p>
 ${on?`<p class="ok" style="margin-top:12px">${t('vipOn')} · ${s?.cancel_at_period_end?t('vipEnds',{d:fd(s.current_period_end)}):t('vipRenew',{d:fd(s?.current_period_end)})}</p><button class="bt" data-a="vipm">${t('vipManage')}</button>`:`<label style="display:flex;gap:8px;align-items:flex-start;color:inherit"><input type="checkbox" id="ok" style="width:auto;margin-top:4px"><span>${t('vipAcc')}</span></label><button class="bt w" id="sub" data-a="vipsub" disabled>${t('vipSub')}</button>`}</div>${extra}`}

async function vMe(){
 const[{data:pr},{data:rt},{data:ep},{data:s},{data:hs}]=await Promise.all([sb.from('profiles').select('*').eq('id',me.id).maybeSingle(),sb.from('ratings').select('*').eq('user_id',me.id),sb.from('epic_links').select('epic_name').eq('user_id',me.id).maybeSingle(),sb.from('subscriptions').select('status,current_period_end,cancel_at_period_end').eq('user_id',me.id).maybeSingle(),
  sb.from('match_players').select('team,elo_change,matches!inner(format,mode,status,winner_team,created_at)').eq('user_id',me.id).eq('matches.status','done').limit(40)]);
 const P=pr||prof,R=(rt||[]).sort((a,b)=>(a.format+a.mode).localeCompare(b.format+b.mode)),on=['active','trialing'].includes(s?.status),best=R.length?Math.max(...R.map(x=>x.elo)):1000;
 const h=(hs||[]).sort((a,b)=>b.matches.created_at.localeCompare(a.matches.created_at)).slice(0,20);
 return `<div class="mi" style="margin-bottom:6px">${GF.rank(rank(best).i,52)}<h1 class="d" style="font-size:40px;margin:0;color:${P.is_vip?ACC[P.vip_accent]||'inherit':'inherit'}">${esc(P.nickname)}${vb(P)}</h1></div><p class="mu" style="margin-bottom:16px">${P.is_vip&&P.vip_title?esc(P.vip_title)+' · ':''}${rank(best).n} · ELO ${best}</p>
 <div class="pn"><div style="display:flex;justify-content:space-between;align-items:center;gap:12px"><h2 class="d" style="font-size:26px">Epic Games</h2><span class="pill ${ep?'on':''}">${t(ep?'linked':'notLinked')}</span></div>
 ${ep?`<p style="margin:12px 0">${t('epicNameL')} <b>${esc(ep.epic_name||'—')}</b></p><button class="bt gh" data-a="epicoff">${t('unlink')}</button>`:`<p class="mu" style="margin:12px 0">${t('epicInfo')}</p><button class="bt" data-a="epicl">${t('link')}</button>`}</div>
 <div class="pn"><h2 class="d" style="font-size:26px">VIP</h2><p>${on?(s.cancel_at_period_end?t('vipEnds',{d:fd(s.current_period_end)}):t('vipOn')+' · '+t('vipRenew',{d:fd(s.current_period_end)})):t('vipOff')}</p>${on?`<button class="bt" data-a="vipm">${t('vipManage')}</button>`:`<button class="bt" data-a="go" data-k="vip">${t('vipDiscover')}</button>`}</div>
 <div class="pn"><h2 class="d" style="font-size:26px;margin-bottom:8px">${t('settings')}</h2><p class="mu" style="margin-bottom:8px">${t('language')}</p><div style="display:flex;gap:8px;flex-wrap:wrap">${LC.map((c,i)=>`<button class="ch ${i===L?'on':''}" data-a="lang" data-l="${i}">${FL[i]} ${LN[i]}</button>`).join('')}</div></div>
 <div class="pn"><h2 class="d" style="font-size:26px">${t('eloBy')}</h2>${R.map(x=>row(`${x.format.toUpperCase()} ${MN[x.mode]}<br><span class="mu sm">${x.wins} ${t('wl')} ${x.losses}</span>`,`<span class="ch">${rank(x.elo).n}</span> <b>${x.elo}</b>`)).join('')}</div>
 <div class="pn"><h2 class="d" style="font-size:26px">${t('last')}</h2>${h.map(x=>row(`${x.matches.format.toUpperCase()} ${MN[x.matches.mode]}`,`<span class="${x.team===x.matches.winner_team?'ok':'no'}">${t(x.team===x.matches.winner_team?'win':'loss')}</span> <b>${x.elo_change>0?'+':''}${x.elo_change}</b>`)).join('')||`<p class="mu">${t('lastEmpty')}</p>`}</div>
 <button class="bt gh" data-a="out">${t('out')}</button>`}

const V={home:vHome,play:vPlay,match:vMatch,rank:vRank,team:vTeam,tour:vTour,wallet:vWallet,vip:vVip,me:vMe};
V.match=vMatch;const AFTER={
 play(){const w=$('#wt');if(!w)return;let n=0;const upd=()=>{w.textContent=t('waited',{s:Math.max(0,Math.round((Date.now()-new Date(w.dataset.s))/1000))})};upd();
  tick=setInterval(async()=>{n++;upd();if(n%5===0){const{data}=await sb.rpc('queue_ping');if(data){curMatch=data;go('match')}}},1000)},
 vip(){const c=$('#ok');if(c)c.onchange=()=>{$('#sub').disabled=!c.checked}},
 match(){if(!repOpen)tick=setInterval(render,10000)}};
AFTER.match=AFTER.match;
async function goStripe(fn,body){const{data,error}=await sb.functions.invoke(fn,{body});const u=data?.url;if(error||!u||!/^https:\/\/(checkout|billing)\.stripe\.com\//.test(u))return toast(t('genericErr'));location.href=u}
const A={
 lmenu(){lo=!lo;$('.tb').innerHTML=langSel(lo)},lang(d){setLang(+d.l);render()},go(d){go(d.k)},
 fmt(d){pref.f=d.f;savePref();render()},md(d){pref.m=d.m;savePref();render()},mode(d){pref.m=d.m;savePref();go('play')},
 async join(){const r=await rpc('join_queue',{p_format:pref.f,p_mode:pref.m});if(r.error)return;if(r.data){curMatch=r.data;go('match')}else render()},
 async cancelq(){await rpc('leave_queue');render()},
 async win(d){const r=await rpc('report_result',{p_match:curMatch,p_winner:+d.w});if(!r.error)render()},
 newm(){curMatch=null;go('play')},repo(){repOpen=!repOpen;render()},
 async sendrep(){const r=await rpc('create_report',{p_reported:$('#rp').value,p_match:curMatch,p_reason:$('#rr').value},'reported');if(!r.error){repOpen=false;render()}},
 async mkteam(){const r=await rpc('create_team',{p_name:$('#tn').value});if(!r.error)render()},
 async inv(){const r=await rpc('invite_to_team',{p_nick:$('#fn').value},'inviteSent');if(!r.error)render()},
 async accept(d){const r=await rpc('respond_invite',{p_id:d.id,p_accept:true});if(!r.error)render()},
 async decline(d){const r=await rpc('respond_invite',{p_id:d.id,p_accept:false});if(!r.error)render()},
 async kick(d){const r=await rpc('kick_member',{p_user:d.u});if(!r.error)render()},
 async leave(){const r=await rpc('leave_team');if(!r.error)render()},
 async tjoin(d){const r=await rpc('join_tournament',{p_id:d.id});if(!r.error)render()},
 async tleave(d){const r=await rpc('leave_tournament',{p_id:d.id});if(!r.error)render()},
 async epicl(){const{data,error}=await sb.functions.invoke('epic-link-start');const u=data?.url;if(error||!u||!u.startsWith('https://www.epicgames.com/'))return toast(t('epicErr'));location.href=u},
 async epicoff(){const r=await rpc('epic_unlink');if(!r.error)render()},
 vipsub(){goStripe('create-checkout',{accepted:true})},vipm(){goStripe('billing-portal',{})},
 async vips(){const r=await rpc('set_vip_profile',{p_title:$('#vt').value,p_accent:$('#va').value},'saved');if(!r.error)render()},
 async out(){await sb.auth.signOut();location.href='index.html'}};
document.addEventListener('click',e=>{const x=e.target.closest('[data-a]');if(!x){if(lo){lo=false;const b=$('.tb');if(b)b.innerHTML=langSel(false)}return}const f=A[x.dataset.a];if(f)f(x.dataset)});
async function boot(){
 const{data:{session}}=await sb.auth.getSession();if(!session){location.href='index.html';return}
 me=session.user;const{data}=await sb.from('profiles').select('*').eq('id',me.id).maybeSingle();prof=data||{};
 sb.auth.onAuthStateChange(ev=>{if(ev==='SIGNED_OUT')location.href='index.html'});
 const q=new URLSearchParams(location.search).get('epic');if(q){setTimeout(()=>toast(t(q==='ok'?'epicDone':'epicErr')),600);history.replaceState(null,'',location.pathname+location.hash)}
 addEventListener('hashchange',()=>{fresh=true;render()});
 let dt=null;const soft=ks=>()=>{if(ks.includes(key())){clearTimeout(dt);dt=setTimeout(render,400)}};
 const on=(n,table,filter,fn)=>sb.channel(n).on('postgres_changes',{event:'*',schema:'public',table,...(filter?{filter}:{})},fn).subscribe();
 on('rk-mp','match_players','user_id=eq.'+me.id,p=>{if(p.eventType==='INSERT'){curMatch=p.new.match_id;go('match')}});
 on('rk-m','matches',null,p=>{if(p.new&&p.new.id===curMatch)soft(['match','home','wallet'])()});
 on('rk-r','ratings',null,soft(['rank','home','me']));on('rk-w','wallets','user_id=eq.'+me.id,soft(['wallet','home']));
 on('rk-t','team_members',null,soft(['team']));on('rk-i','team_invites',null,soft(['team']));
 on('rk-to','tournaments',null,soft(['tour']));on('rk-te','tournament_entries',null,soft(['tour']));
 render();
}
if(typeof window!=='undefined'&&!window.__RKA_TEST__)boot();
```

admin.js 9 KB

```
// Pannello admin (solo italiano). Ogni azione passa da funzioni del database che controllano il ruolo admin e scrivono nel log.
const $=s=>document.querySelector(s),TABS={players:'Giocatori',matches:'Partite',reports:'Segnalazioni',tours:'Tornei',ratings:'Classifiche',log:'Log'},MN={boxfight:'Boxfight',realistics:'Realistics',zonewars:'Zone Wars'};
let tab='players';
const toast=m=>{const x=document.createElement('div');x.className='toast';x.textContent=m;document.body.appendChild(x);setTimeout(()=>x.remove(),3500)};
const rpc=async(fn,a)=>{const{error}=await sb.rpc(fn,a);if(error){toast('Errore: '+(error.message||'operazione non riuscita'));return false}toast('Fatto.');return true};
const dt=d=>d?new Date(d).toLocaleString('it-IT',{dateStyle:'short',timeStyle:'short'}):'';
const sec=(t,b)=>`<div class="pn"><h3 class="d" style="font-size:24px;margin-bottom:8px">${t}</h3>${b}</div>`;
const V={
async players(){const q=($('#q')?.value||'').trim();let r=sb.from('profiles').select('id,nickname,role,banned,is_vip,created_at').order('created_at',{ascending:false}).limit(50);if(q)r=r.ilike('nickname','%'+q.replace(/[%_]/g,'')+'%');const{data}=await r;
 return `<div class="pn"><div style="display:flex;gap:8px"><input id="q" placeholder="Cerca nickname" value="${esc(q)}"><button class="bt" data-a="ref">Cerca</button></div></div>`+sec('Giocatori',`<table><tbody>${(data||[]).map(p=>`<tr><td>${esc(p.nickname)} ${p.is_vip?'<span class="vip">VIP</span>':''} ${p.role==='admin'?'<span class="pill">admin</span>':''}<br><span class="mu sm">${dt(p.created_at)}</span></td><td style="text-align:right">${p.banned?`<span class="no">Sospeso</span> <button class="bt gh sm" data-a="ban" data-id="${p.id}" data-b="0">Riattiva</button>`:`<button class="bt gh sm" data-a="ban" data-id="${p.id}" data-b="1">Sospendi</button>`}</td></tr>`).join('')}</tbody></table>`)},
async matches(){const{data}=await sb.from('matches').select('id,format,mode,status,created_at,match_players(team,profiles(nickname))').in('status',['live','disputed']).order('created_at',{ascending:false}).limit(50);
 return sec('Partite da verificare (in corso e contestate)',(data||[]).map(m=>`<div class="row" style="display:block"><b>${m.format.toUpperCase()} ${MN[m.mode]}</b> · <span class="${m.status==='disputed'?'no':'mu'}">${m.status==='disputed'?'CONTESTATA':'in corso'}</span> <span class="mu sm">${dt(m.created_at)}</span>
 <p class="sm">Team 1: ${m.match_players.filter(x=>x.team===1).map(x=>esc(x.profiles?.nickname)).join(', ')}<br>Team 2: ${m.match_players.filter(x=>x.team===2).map(x=>esc(x.profiles?.nickname)).join(', ')}</p>
 <button class="bt sm" data-a="win" data-id="${m.id}" data-w="1">Vince Team 1</button> <button class="bt sm" data-a="win" data-id="${m.id}" data-w="2">Vince Team 2</button> <button class="bt gh sm" data-a="cancelm" data-id="${m.id}">Annulla</button></div>`).join('')||'<p class="mu">Nessuna partita da verificare.</p>')},
async reports(){const{data}=await sb.from('reports').select('id,reason,match_id,created_at,rp:profiles!reports_reporter_id_fkey(nickname),rd:profiles!reports_reported_id_fkey(nickname)').eq('status','open').order('created_at');
 return sec('Segnalazioni aperte',(data||[]).map(r=>`<div class="row" style="display:block"><b>${esc(r.rd?.nickname)}</b> segnalato da ${esc(r.rp?.nickname)} <span class="mu sm">${dt(r.created_at)}</span><p>${esc(r.reason)}</p><button class="bt sm" data-a="rep" data-id="${r.id}" data-s="resolved">Risolta</button> <button class="bt gh sm" data-a="rep" data-id="${r.id}" data-s="dismissed">Archivia</button></div>`).join('')||'<p class="mu">Nessuna segnalazione aperta.</p>')},
async tours(){const{data}=await sb.from('tournaments').select('*,tournament_entries(user_id,profiles(nickname))').order('created_at',{ascending:false});
 const form=sec('Nuovo torneo gratuito',`<label for="tn">Nome</label><input id="tn" maxlength="60"><label for="tf">Formato</label><select id="tf"><option>1v1</option><option>2v2</option><option>3v3</option></select><label for="tm">Modalità</label><select id="tm">${Object.entries(MN).map(([k,v])=>`<option value="${k}">${v}</option>`).join('')}</select><label for="tx">Max giocatori</label><input id="tx" type="number" min="2" max="128" value="16"><label for="ts">Inizio</label><input id="ts" type="datetime-local"><button class="bt w" style="margin-top:12px" data-a="mkt">Crea</button>`);
 return form+(data||[]).map(x=>sec(esc(x.name),`<p class="mu">${x.format.toUpperCase()} ${MN[x.mode]} · ${x.tournament_entries.length}/${x.max_players} iscritti · <b>${x.status}</b> ${x.starts_at?'· '+dt(x.starts_at):''}</p><p class="sm">${x.tournament_entries.map(e=>esc(e.profiles?.nickname)).join(', ')||'Nessun iscritto'}</p>
 ${['open','closed','running','cancelled'].map(s=>`<button class="bt gh sm" data-a="ts" data-id="${x.id}" data-s="${s}">${{open:'Apri iscrizioni',closed:'Chiudi iscrizioni',running:'Avvia',cancelled:'Annulla'}[s]}</button>`).join(' ')}
 <div style="display:flex;gap:8px;margin-top:8px"><select id="w-${x.id}">${x.tournament_entries.map(e=>`<option value="${e.user_id}">${esc(e.profiles?.nickname)}</option>`).join('')}</select><button class="bt sm" data-a="tfin" data-id="${x.id}">Concludi con vincitore</button></div>`)).join('')},
async ratings(){return sec('Reset classifica di un giocatore',`<label for="rn">Nickname</label><input id="rn"><label for="rf">Formato</label><select id="rf"><option>1v1</option><option>2v2</option><option>3v3</option></select><label for="rm">Modalità</label><select id="rm">${Object.entries(MN).map(([k,v])=>`<option value="${k}">${v}</option>`).join('')}</select><button class="bt w" style="margin-top:12px" data-a="rst">Riporta a 1000 ELO e azzera V/S</button><p class="mu sm" style="margin-top:8px">Il Wallet non viene toccato. L'azione è registrata nel log.</p>`)},
async log(){const{data}=await sb.from('audit_log').select('*').order('created_at',{ascending:false}).limit(60);return sec('Registro azioni admin',`<table><tbody>${(data||[]).map(l=>`<tr><td>${dt(l.created_at)}</td><td>${esc(l.action)}</td><td class="sm mu">${esc(l.target||'')}<br>${esc(JSON.stringify(l.details||{}))}</td></tr>`).join('')}</tbody></table>`)}};
async function draw(){$('#app').innerHTML=`<div class="top"><h1 class="d" style="font-size:40px">Admin · Red Knight Arena</h1><a class="bt gh" href="app.html">Torna al sito</a></div><div style="display:flex;gap:8px;flex-wrap:wrap;margin-bottom:16px">${Object.entries(TABS).map(([k,v])=>`<button class="ch ${k===tab?'on':''}" data-a="tab" data-k="${k}">${v}</button>`).join('')}</div><div id="vw"><p class="mu">Caricamento…</p></div>`;
 try{$('#vw').innerHTML=await V[tab]()}catch(e){console.error(e);$('#vw').innerHTML='<p class="no">Errore di caricamento.</p>'}}
const A={tab(d){tab=d.k;draw()},ref(){draw()},
 async ban(d){const b=d.b==='1',why=b?prompt('Motivo della sospensione:'):'ripristino';if(b&&!why)return;if(await rpc('admin_set_banned',{p_user:d.id,p_banned:b,p_reason:why||''}))draw()},
 async win(d){if(confirm('Confermi: vince il Team '+d.w+'? ELO e crediti verranno aggiornati.')&&await rpc('admin_resolve_match',{p_match:d.id,p_winner:+d.w}))draw()},
 async cancelm(d){if(confirm('Annullare la partita? Nessun ELO o credito verrà assegnato.')&&await rpc('admin_cancel_match',{p_match:d.id}))draw()},
 async rep(d){const note=prompt('Nota (facoltativa):')??'';if(await rpc('admin_resolve_report',{p_id:d.id,p_status:d.s,p_note:note}))draw()},
 async mkt(){const s=$('#ts').value;if(await rpc('admin_create_tournament',{p_name:$('#tn').value,p_format:$('#tf').value,p_mode:$('#tm').value,p_max:+$('#tx').value,p_starts:s?new Date(s).toISOString():null}))draw()},
 async ts(d){if(await rpc('admin_set_tournament_status',{p_id:d.id,p_status:d.s,p_winner:null}))draw()},
 async tfin(d){const w=document.getElementById('w-'+d.id).value;if(w&&confirm('Concludere il torneo con questo vincitore?')&&await rpc('admin_set_tournament_status',{p_id:d.id,p_status:'finished',p_winner:w}))draw()},
 async rst(){const n=$('#rn').value.trim(),{data}=await sb.from('profiles').select('id').ilike('nickname',n).maybeSingle();if(!data)return toast('Giocatore non trovato.');if(confirm('Azzerare la classifica di '+n+'?')&&await rpc('admin_reset_rating',{p_user:data.id,p_format:$('#rf').value,p_mode:$('#rm').value}))toast('Classifica azzerata.')}};
document.addEventListener('click',e=>{const x=e.target.closest('[data-a]');if(x&&A[x.dataset.a])A[x.dataset.a](x.dataset)});
(async()=>{const{data:{session}}=await sb.auth.getSession();if(!session)return location.href='index.html';const{data:p}=await sb.from('profiles').select('role').eq('id',session.user.id).maybeSingle();
 if(p?.role!=='admin'){$('#app').innerHTML='<h1 class="d" style="font-size:40px">Accesso negato</h1><a class="bt" href="app.html">Torna al sito</a>';return}draw()})();
```

## 2. File del database (da incollare in Supabase › SQL Editor, in questo ordine)

schema.sql 7 KB

```
-- RED KNIGHT ARENA - schema v1. Incolla tutto in Supabase > SQL Editor > Run
create table profiles(id uuid primary key references auth.users on delete cascade, nickname text unique not null check(char_length(nickname) between 3 and 20), epic_id text, role text not null default 'player', created_at timestamptz default now());
create table ratings(user_id uuid references profiles on delete cascade, format text check(format in('1v1','2v2','3v3')), mode text check(mode in('boxfight','realistics','zonewars')), elo int not null default 1000, wins int not null default 0, losses int not null default 0, primary key(user_id,format,mode));
create table queue_entries(user_id uuid primary key references profiles on delete cascade, format text not null, mode text not null, joined_at timestamptz default now());
create table matches(id uuid primary key default gen_random_uuid(), format text not null, mode text not null, status text not null default 'live', winner_team int, created_at timestamptz default now());
create table match_players(match_id uuid references matches on delete cascade, user_id uuid references profiles, team int not null, elo_change int, primary key(match_id,user_id));
create table match_reports(match_id uuid references matches on delete cascade, user_id uuid references profiles, winner_team int not null, primary key(match_id,user_id));

create function handle_new_user() returns trigger language plpgsql security definer set search_path=public as $$
begin
 insert into profiles(id,nickname,epic_id) values(new.id,new.raw_user_meta_data->>'nickname',new.raw_user_meta_data->>'epic_id');
 insert into ratings(user_id,format,mode) select new.id,f,m from unnest(array['1v1','2v2','3v3']) f, unnest(array['boxfight','realistics','zonewars']) m;
 return new;
end $$;
create trigger on_auth_user_created after insert on auth.users for each row execute function handle_new_user();

alter table profiles enable row level security; alter table ratings enable row level security; alter table queue_entries enable row level security;
alter table matches enable row level security; alter table match_players enable row level security; alter table match_reports enable row level security;
create policy "leggi profili" on profiles for select to authenticated using(true);
create policy "modifica mio profilo" on profiles for update to authenticated using(id=auth.uid());
revoke update on profiles from authenticated; grant update(nickname,epic_id) on profiles to authenticated;
create policy "leggi rating" on ratings for select to authenticated using(true);
create policy "leggi partite" on matches for select to authenticated using(true);
create policy "leggi giocatori partita" on match_players for select to authenticated using(true);
create policy "mia coda" on queue_entries for select to authenticated using(user_id=auth.uid());

create function join_queue(p_format text,p_mode text) returns uuid language plpgsql security definer set search_path=public as $$
declare n int; ids uuid[]; mid uuid;
begin
 if p_format not in('1v1','2v2','3v3') or p_mode not in('boxfight','realistics','zonewars') then raise exception 'Scelta non valida'; end if;
 n:=left(p_format,1)::int*2;
 perform pg_advisory_xact_lock(hashtext(p_format||p_mode));
 if exists(select 1 from match_players mp join matches m on m.id=mp.match_id where mp.user_id=auth.uid() and m.status in('live','disputed')) then raise exception 'Hai già una partita in corso'; end if;
 insert into queue_entries(user_id,format,mode) values(auth.uid(),p_format,p_mode) on conflict(user_id) do update set format=excluded.format,mode=excluded.mode,joined_at=now();
 select array_agg(user_id) into ids from (select user_id from queue_entries where format=p_format and mode=p_mode order by joined_at limit n) s;
 if coalesce(array_length(ids,1),0)<n then return null; end if;
 insert into matches(format,mode) values(p_format,p_mode) returning id into mid;
 insert into match_players(match_id,user_id,team) select mid,r.user_id,(row_number() over(order by r.elo desc))%2+1 from ratings r where r.user_id=any(ids) and r.format=p_format and r.mode=p_mode;
 delete from queue_entries where user_id=any(ids);
 return mid;
end $$;

create function leave_queue() returns void language sql security definer set search_path=public as $$ delete from queue_entries where user_id=auth.uid() $$;

create function report_result(p_match uuid,p_winner int) returns text language plpgsql security definer set search_path=public as $$
declare m matches; teams int; outcomes int; a1 numeric; a2 numeric; e1 numeric; d int;
begin
 if p_winner not in(1,2) then raise exception 'Team non valido'; end if;
 select * into m from matches where id=p_match for update;
 if m.status<>'live' then return m.status; end if;
 if not exists(select 1 from match_players where match_id=p_match and user_id=auth.uid()) then raise exception 'Non partecipi a questa partita'; end if;
 insert into match_reports values(p_match,auth.uid(),p_winner) on conflict(match_id,user_id) do update set winner_team=excluded.winner_team;
 select count(distinct mp.team),count(distinct r.winner_team) into teams,outcomes from match_reports r join match_players mp using(match_id,user_id) where match_id=p_match;
 if outcomes>1 then update matches set status='disputed' where id=p_match; return 'disputed'; end if;
 if teams<2 then return 'live'; end if;
 select avg(r.elo) filter(where mp.team=1),avg(r.elo) filter(where mp.team=2) into a1,a2 from match_players mp join ratings r on r.user_id=mp.user_id and r.format=m.format and r.mode=m.mode where mp.match_id=p_match;
 e1:=1/(1+power(10,(a2-a1)/400));
 d:=round(32*((case when p_winner=1 then 1 else 0 end)-e1));
 update match_players set elo_change=case when team=1 then d else -d end where match_id=p_match;
 update ratings r set elo=greatest(100,r.elo+mp.elo_change), wins=r.wins+(case when mp.team=p_winner then 1 else 0 end), losses=r.losses+(case when mp.team<>p_winner then 1 else 0 end) from match_players mp where mp.match_id=p_match and mp.user_id=r.user_id and r.format=m.format and r.mode=m.mode;
 update matches set status='done',winner_team=p_winner where id=p_match;
 return 'done';
end $$;
grant execute on function join_queue,leave_queue,report_result to authenticated;
```

wallet.sql 5 KB

```
-- RED KNIGHT ARENA - Wallet crediti (esegui DOPO schema.sql). Supabase > SQL Editor > Run
create table wallets(user_id uuid primary key references profiles on delete cascade, balance int not null default 0 check(balance>=0), updated_at timestamptz not null default now());
create table wallet_transactions(id uuid primary key default gen_random_uuid(), user_id uuid not null references profiles on delete cascade, match_id uuid references matches on delete set null, kind text not null check(kind in('signup','win','loss')), amount int not null, balance_after int not null check(balance_after>=0), created_at timestamptz not null default now());
create table rewards(user_id uuid references profiles on delete cascade, code text not null, unlocked_at timestamptz not null default now(), primary key(user_id,code));
-- anti-duplicazione: un solo movimento per giocatore e partita, un solo bonus iniziale
create unique index wt_match_once on wallet_transactions(match_id,user_id) where match_id is not null;
create unique index wt_signup_once on wallet_transactions(user_id) where kind='signup';
create index wt_user_date on wallet_transactions(user_id,created_at desc);

-- sicurezza: i giocatori possono SOLO leggere i propri dati, mai scrivere
alter table wallets enable row level security; alter table wallet_transactions enable row level security; alter table rewards enable row level security;
revoke all on wallets,wallet_transactions,rewards from anon,authenticated;
grant select on wallets,wallet_transactions,rewards to authenticated;
create policy "leggo il mio wallet" on wallets for select to authenticated using(user_id=auth.uid());
create policy "leggo i miei movimenti" on wallet_transactions for select to authenticated using(user_id=auth.uid());
create policy "leggo i miei premi" on rewards for select to authenticated using(user_id=auth.uid());

-- unico punto che modifica il saldo (non richiamabile dal browser)
create function wallet_apply(p_user uuid,p_kind text,p_amount int,p_match uuid) returns void language plpgsql security definer set search_path=public as $$
declare cur int; amt int; nb int;
begin
 select balance into cur from wallets where user_id=p_user for update;
 if cur is null then return; end if;
 amt:=case when p_amount<0 then -least(-p_amount,cur) else p_amount end;
 nb:=cur+amt;
 insert into wallet_transactions(user_id,match_id,kind,amount,balance_after) values(p_user,p_match,p_kind,amt,nb) on conflict do nothing;
 if found then
  update wallets set balance=nb,updated_at=now() where user_id=p_user;
  if nb>=10000 then insert into rewards(user_id,code) values(p_user,'virtual_10k') on conflict do nothing; end if;
 end if;
end $$;
revoke execute on function wallet_apply(uuid,text,int,uuid) from public,anon,authenticated;

-- a ogni partita verificata (status 'done') assegna +5 ai vincitori e -5 agli sconfitti
create function matches_credits() returns trigger language plpgsql security definer set search_path=public as $$
declare r record;
begin
 if new.status='done' and old.status<>'done' and new.winner_team is not null then
  for r in select user_id,team from match_players where match_id=new.id loop
   perform wallet_apply(r.user_id,case when r.team=new.winner_team then 'win' else 'loss' end,case when r.team=new.winner_team then 5 else -5 end,new.id);
  end loop;
 end if;
 return new;
end $$;
revoke execute on function matches_credits() from public,anon,authenticated;
create trigger matches_credits_t after update on matches for each row execute function matches_credits();

-- ogni nuovo giocatore parte con 100 crediti
create or replace function handle_new_user() returns trigger language plpgsql security definer set search_path=public as $$
begin
 insert into profiles(id,nickname,epic_id) values(new.id,new.raw_user_meta_data->>'nickname',new.raw_user_meta_data->>'epic_id');
 insert into ratings(user_id,format,mode) select new.id,f,m from unnest(array['1v1','2v2','3v3']) f, unnest(array['boxfight','realistics','zonewars']) m;
 insert into wallets(user_id,balance) values(new.id,0);
 perform wallet_apply(new.id,'signup',100,null);
 return new;
end $$;

-- giocatori già registrati: wallet con 100 crediti (una sola volta)
insert into wallets(user_id,balance) select id,0 from profiles on conflict do nothing;
select wallet_apply(id,'signup',100,null) from profiles;

-- saldo in tempo reale
do $$ begin alter publication supabase_realtime add table wallets; exception when duplicate_object then null; end $$;
```

vip.sql 4 KB

```
-- RED KNIGHT ARENA - Abbonamento VIP (esegui DOPO schema.sql e wallet.sql)
create table subscriptions(user_id uuid primary key references profiles on delete cascade, stripe_customer_id text unique, stripe_subscription_id text unique, status text not null default 'none', current_period_end timestamptz, cancel_at_period_end boolean not null default false, updated_at timestamptz not null default now());
create table snipes(id uuid primary key default gen_random_uuid(), title text not null check(char_length(title) between 3 and 80), description text, starts_at timestamptz, vip_from timestamptz not null default now(), public_from timestamptz, created_at timestamptz not null default now());
alter table profiles add column is_vip boolean not null default false, add column vip_title text check(char_length(vip_title)<=24), add column vip_accent text check(vip_accent in('red','gold','ice','violet'));

alter table subscriptions enable row level security; alter table snipes enable row level security;
revoke all on subscriptions,snipes from anon,authenticated; grant select on subscriptions,snipes to authenticated;
create policy "leggo il mio abbonamento" on subscriptions for select to authenticated using(user_id=auth.uid());

create function is_vip(p_user uuid) returns boolean language sql stable security definer set search_path=public as $$
 select exists(select 1 from subscriptions where user_id=p_user and status in('active','trialing') and (current_period_end is null or current_period_end>now()))
$$;
revoke execute on function is_vip(uuid) from public,anon; grant execute on function is_vip(uuid) to authenticated;
-- Snipe: i VIP vedono gli Snipe da vip_from (anteprima); tutti da public_from, se impostato
create policy "leggo gli snipe" on snipes for select to authenticated using((vip_from<=now() and is_vip(auth.uid())) or (public_from is not null and public_from<=now()));

-- badge pubblico: is_vip si aggiorna da solo quando cambia l'abbonamento (non modificabile dal browser)
create function sync_vip() returns trigger language plpgsql security definer set search_path=public as $$
begin
 update profiles set is_vip=(new.status in('active','trialing') and (new.current_period_end is null or new.current_period_end>now())) where id=new.user_id;
 return new;
end $$;
revoke execute on function sync_vip() from public,anon,authenticated;
create trigger sync_vip_t after insert or update on subscriptions for each row execute function sync_vip();

create function set_vip_profile(p_title text,p_accent text) returns void language plpgsql security definer set search_path=public as $$
begin
 if not is_vip(auth.uid()) then raise exception 'Serve il VIP'; end if;
 update profiles set vip_title=nullif(left(trim(p_title),24),''),vip_accent=p_accent where id=auth.uid();
end $$;
create function vip_stats() returns jsonb language plpgsql security definer set search_path=public as $$
begin
 if not is_vip(auth.uid()) then raise exception 'Serve il VIP'; end if;
 return jsonb_build_object(
  'by_mode',(select coalesce(jsonb_agg(x),'[]'::jsonb) from (select m.format,m.mode,count(*) played,count(*) filter(where mp.team=m.winner_team) wins,round(avg(mp.elo_change)::numeric,1) avg_elo from match_players mp join matches m on m.id=mp.match_id where mp.user_id=auth.uid() and m.status='done' group by m.format,m.mode order by m.format,m.mode) x),
  'recent',(select coalesce(jsonb_agg(r order by r.created_at),'[]'::jsonb) from (select m.created_at,(mp.team=m.winner_team) won,mp.elo_change from match_players mp join matches m on m.id=mp.match_id where mp.user_id=auth.uid() and m.status='done' order by m.created_at desc limit 30) r));
end $$;
revoke execute on function set_vip_profile(text,text),vip_stats() from public,anon; grant execute on function set_vip_profile(text,text),vip_stats() to authenticated;
-- Nota: matchmaking (join_queue) ed ELO (report_result) NON leggono mai lo stato VIP.
```

v2.sql 22 KB

```
-- RED KNIGHT ARENA - v2: piattaforma completa (esegui DOPO schema.sql, wallet.sql, vip.sql)
-- Messaggi di errore: codici ERR_* tradotti dal frontend.
grant usage on schema public to authenticated;
grant select on profiles,ratings,queue_entries,matches,match_players,match_reports to authenticated;
grant update(nickname) on profiles to authenticated;

alter table profiles add column banned boolean not null default false;
create function is_admin() returns boolean language sql stable security definer set search_path=public as $$ select exists(select 1 from profiles where id=auth.uid() and role='admin') $$;
revoke execute on function is_admin() from public,anon; grant execute on function is_admin() to authenticated;
create table audit_log(id bigint generated always as identity primary key, admin_id uuid, action text not null, target text, details jsonb not null default '{}', created_at timestamptz not null default now());
create function audit(p_action text,p_target text,p_details jsonb default '{}') returns void language sql security definer set search_path=public as $$ insert into audit_log(admin_id,action,target,details) values(auth.uid(),p_action,p_target,p_details) $$;
revoke all on function audit(text,text,jsonb) from public,anon,authenticated;

-- (correzione) i giocatori devono poter leggere i PROPRI report risultato
create policy "leggo i miei report" on match_reports for select to authenticated using(user_id=auth.uid());

-- ================= CODA E MATCHMAKING =================
alter table queue_entries add column last_seen timestamptz not null default now();

create function matchmake(p_format text,p_mode text) returns uuid language plpgsql security definer set search_path=public as $$
declare n int:=left(p_format,1)::int*2; a record; ids uuid[]; mid uuid; win numeric;
begin
 perform pg_advisory_xact_lock(hashtext(p_format||p_mode));
 delete from queue_entries where last_seen<now()-interval '40 seconds';
 for a in select q.user_id,q.joined_at,r.elo from queue_entries q join ratings r on r.user_id=q.user_id and r.format=q.format and r.mode=q.mode where q.format=p_format and q.mode=p_mode order by q.joined_at loop
  win:=200+25*extract(epoch from (now()-a.joined_at));
  select array_agg(user_id) into ids from (select q.user_id from queue_entries q join ratings r on r.user_id=q.user_id and r.format=q.format and r.mode=q.mode where q.format=p_format and q.mode=p_mode and abs(r.elo-a.elo)<=win order by (q.user_id=a.user_id) desc,abs(r.elo-a.elo) limit n) s;
  if coalesce(array_length(ids,1),0)>=n then
   insert into matches(format,mode) values(p_format,p_mode) returning id into mid;
   insert into match_players(match_id,user_id,team) select mid,r.user_id,(row_number() over(order by r.elo desc))%2+1 from ratings r where r.user_id=any(ids) and r.format=p_format and r.mode=p_mode;
   delete from queue_entries where user_id=any(ids);
   exit;
  end if;
 end loop;
 return mid;
end $$;
revoke execute on function matchmake(text,text) from public,anon,authenticated;

create or replace function join_queue(p_format text,p_mode text) returns uuid language plpgsql security definer set search_path=public as $$
begin
 if p_format not in('1v1','2v2','3v3') or p_mode not in('boxfight','realistics','zonewars') then raise exception 'ERR_BAD_INPUT'; end if;
 if (select banned from profiles where id=auth.uid()) then raise exception 'ERR_BANNED'; end if;
 update matches set status='cancelled' where status='live' and created_at<now()-interval '2 hours' and id in(select match_id from match_players where user_id=auth.uid());
 if exists(select 1 from match_players mp join matches m on m.id=mp.match_id where mp.user_id=auth.uid() and m.status in('live','disputed')) then raise exception 'ERR_IN_MATCH'; end if;
 insert into queue_entries(user_id,format,mode,joined_at,last_seen) values(auth.uid(),p_format,p_mode,now(),now()) on conflict(user_id) do update set format=excluded.format,mode=excluded.mode,joined_at=now(),last_seen=now();
 return matchmake(p_format,p_mode);
end $$;

create function queue_ping() returns uuid language plpgsql security definer set search_path=public as $$
declare mid uuid; q record;
begin
 select m.id into mid from matches m join match_players mp on mp.match_id=m.id where mp.user_id=auth.uid() and m.status='live' limit 1;
 if mid is not null then return mid; end if;
 update queue_entries set last_seen=now() where user_id=auth.uid() returning * into q;
 if q.user_id is null then return null; end if;
 return matchmake(q.format,q.mode);
end $$;
create function queue_counts() returns jsonb language sql stable security definer set search_path=public as $$
 select coalesce(jsonb_object_agg(k,c),'{}'::jsonb) from (select format||'|'||mode k,count(*) c from queue_entries where last_seen>now()-interval '40 seconds' group by 1) s
$$;

-- ================= PARTITE, ELO, VERIFICA =================
create function finalize_match(p_match uuid,p_winner int) returns void language plpgsql security definer set search_path=public as $$
declare m matches; a1 numeric; a2 numeric; e1 numeric; d int;
begin
 select * into m from matches where id=p_match for update;
 if m.id is null or m.status not in('live','disputed') then return; end if;
 select avg(r.elo) filter(where mp.team=1),avg(r.elo) filter(where mp.team=2) into a1,a2 from match_players mp join ratings r on r.user_id=mp.user_id and r.format=m.format and r.mode=m.mode where mp.match_id=p_match;
 e1:=1/(1+power(10,(a2-a1)/400));
 d:=round(32*((case when p_winner=1 then 1 else 0 end)-e1));
 update match_players set elo_change=case when team=1 then d else -d end where match_id=p_match;
 update ratings r set elo=greatest(100,r.elo+mp.elo_change), wins=r.wins+(case when mp.team=p_winner then 1 else 0 end), losses=r.losses+(case when mp.team<>p_winner then 1 else 0 end) from match_players mp where mp.match_id=p_match and mp.user_id=r.user_id and r.format=m.format and r.mode=m.mode;
 update matches set status='done',winner_team=p_winner where id=p_match;
end $$;
revoke execute on function finalize_match(uuid,int) from public,anon,authenticated;

create or replace function report_result(p_match uuid,p_winner int) returns text language plpgsql security definer set search_path=public as $$
declare m matches; teams int; outcomes int;
begin
 if p_winner not in(1,2) then raise exception 'ERR_BAD_INPUT'; end if;
 select * into m from matches where id=p_match for update;
 if m.id is null then raise exception 'ERR_NOT_FOUND'; end if;
 if m.status<>'live' then return m.status; end if;
 if not exists(select 1 from match_players where match_id=p_match and user_id=auth.uid()) then raise exception 'ERR_NOT_PLAYER'; end if;
 insert into match_reports(match_id,user_id,winner_team) values(p_match,auth.uid(),p_winner) on conflict(match_id,user_id) do update set winner_team=excluded.winner_team;
 select count(distinct mp.team),count(distinct r.winner_team) into teams,outcomes from match_reports r join match_players mp on mp.match_id=r.match_id and mp.user_id=r.user_id where r.match_id=p_match;
 if outcomes>1 then update matches set status='disputed' where id=p_match; return 'disputed'; end if;
 if teams<2 then return 'live'; end if;
 perform finalize_match(p_match,p_winner);
 return 'done';
end $$;

-- ================= SQUADRE E INVITI =================
create table teams(id uuid primary key default gen_random_uuid(), name text unique not null check(char_length(name) between 3 and 20), owner_id uuid not null references profiles on delete cascade, created_at timestamptz not null default now());
create table team_members(team_id uuid not null references teams on delete cascade, user_id uuid primary key references profiles on delete cascade, joined_at timestamptz not null default now());
create table team_invites(id uuid primary key default gen_random_uuid(), team_id uuid not null references teams on delete cascade, to_user uuid not null references profiles on delete cascade, from_user uuid not null references profiles on delete cascade, status text not null default 'pending' check(status in('pending','accepted','declined')), created_at timestamptz not null default now());
create unique index team_invite_pending on team_invites(team_id,to_user) where status='pending';

create function create_team(p_name text) returns uuid language plpgsql security definer set search_path=public as $$
declare tid uuid;
begin
 if (select banned from profiles where id=auth.uid()) then raise exception 'ERR_BANNED'; end if;
 if exists(select 1 from team_members where user_id=auth.uid()) then raise exception 'ERR_TEAM_HAS'; end if;
 if char_length(trim(p_name)) not between 3 and 20 then raise exception 'ERR_BAD_INPUT'; end if;
 insert into teams(name,owner_id) values(trim(p_name),auth.uid()) returning id into tid;
 insert into team_members(team_id,user_id) values(tid,auth.uid());
 return tid;
end $$;
create function invite_to_team(p_nick text) returns void language plpgsql security definer set search_path=public as $$
declare tm teams; u uuid;
begin
 select * into tm from teams where owner_id=auth.uid();
 if tm.id is null then raise exception 'ERR_NOT_OWNER'; end if;
 select id into u from profiles where lower(nickname)=lower(trim(p_nick));
 if u is null then raise exception 'ERR_NOT_FOUND'; end if;
 if u=auth.uid() then raise exception 'ERR_SELF'; end if;
 if exists(select 1 from team_members where user_id=u) then raise exception 'ERR_TEAM_HAS'; end if;
 if (select count(*) from team_members where team_id=tm.id)+(select count(*) from team_invites where team_id=tm.id and status='pending')>=3 then raise exception 'ERR_TEAM_FULL'; end if;
 insert into team_invites(team_id,to_user,from_user) values(tm.id,u,auth.uid());
end $$;
create function respond_invite(p_id uuid,p_accept boolean) returns void language plpgsql security definer set search_path=public as $$
declare i team_invites;
begin
 select * into i from team_invites where id=p_id and to_user=auth.uid() and status='pending' for update;
 if i.id is null then raise exception 'ERR_NOT_FOUND'; end if;
 if p_accept then
  if exists(select 1 from team_members where user_id=auth.uid()) then raise exception 'ERR_TEAM_HAS'; end if;
  if (select count(*) from team_members where team_id=i.team_id)>=3 then raise exception 'ERR_TEAM_FULL'; end if;
  insert into team_members(team_id,user_id) values(i.team_id,auth.uid());
  update team_invites set status='accepted' where id=p_id;
  update team_invites set status='declined' where to_user=auth.uid() and status='pending' and id<>p_id;
 else
  update team_invites set status='declined' where id=p_id;
 end if;
end $$;
create function kick_member(p_user uuid) returns void language plpgsql security definer set search_path=public as $$
declare tid uuid;
begin
 select id into tid from teams where owner_id=auth.uid();
 if tid is null then raise exception 'ERR_NOT_OWNER'; end if;
 if p_user=auth.uid() then raise exception 'ERR_SELF'; end if;
 delete from team_members where team_id=tid and user_id=p_user;
end $$;
create function leave_team() returns void language plpgsql security definer set search_path=public as $$
declare tid uuid; nxt uuid;
begin
 select team_id into tid from team_members where user_id=auth.uid();
 if tid is null then raise exception 'ERR_NO_TEAM'; end if;
 if exists(select 1 from teams where id=tid and owner_id=auth.uid()) then
  select user_id into nxt from team_members where team_id=tid and user_id<>auth.uid() order by joined_at limit 1;
  if nxt is null then delete from teams where id=tid; return; end if;
  update teams set owner_id=nxt where id=tid;
 end if;
 delete from team_members where user_id=auth.uid();
end $$;

-- ================= SEGNALAZIONI =================
create table reports(id uuid primary key default gen_random_uuid(), reporter_id uuid not null references profiles on delete cascade, reported_id uuid not null references profiles on delete cascade, match_id uuid references matches on delete set null, reason text not null check(char_length(reason) between 5 and 500), status text not null default 'open' check(status in('open','resolved','dismissed')), admin_note text, resolved_by uuid, created_at timestamptz not null default now(), unique(reporter_id,reported_id,match_id));
create function create_report(p_reported uuid,p_match uuid,p_reason text) returns void language plpgsql security definer set search_path=public as $$
begin
 if char_length(trim(p_reason)) not between 5 and 500 then raise exception 'ERR_BAD_INPUT'; end if;
 if p_reported=auth.uid() then raise exception 'ERR_SELF'; end if;
 if not exists(select 1 from match_players a join match_players b on a.match_id=b.match_id where a.match_id=p_match and a.user_id=auth.uid() and b.user_id=p_reported) then raise exception 'ERR_NOT_PLAYER'; end if;
 insert into reports(reporter_id,reported_id,match_id,reason) values(auth.uid(),p_reported,p_match,trim(p_reason));
end $$;

-- ================= TORNEI GRATUITI =================
create table tournaments(id uuid primary key default gen_random_uuid(), name text not null check(char_length(name) between 3 and 60), format text not null check(format in('1v1','2v2','3v3')), mode text not null check(mode in('boxfight','realistics','zonewars')), max_players int not null check(max_players between 2 and 128), starts_at timestamptz, status text not null default 'open' check(status in('draft','open','closed','running','finished','cancelled')), winner_id uuid references profiles on delete set null, created_at timestamptz not null default now());
create table tournament_entries(tournament_id uuid not null references tournaments on delete cascade, user_id uuid not null references profiles on delete cascade, joined_at timestamptz not null default now(), primary key(tournament_id,user_id));
create function join_tournament(p_id uuid) returns void language plpgsql security definer set search_path=public as $$
declare tr tournaments;
begin
 if (select banned from profiles where id=auth.uid()) then raise exception 'ERR_BANNED'; end if;
 select * into tr from tournaments where id=p_id for update;
 if tr.id is null then raise exception 'ERR_NOT_FOUND'; end if;
 if tr.status<>'open' then raise exception 'ERR_CLOSED'; end if;
 if (select count(*) from tournament_entries where tournament_id=p_id)>=tr.max_players then raise exception 'ERR_FULL'; end if;
 insert into tournament_entries(tournament_id,user_id) values(p_id,auth.uid());
end $$;
create function leave_tournament(p_id uuid) returns void language plpgsql security definer set search_path=public as $$
begin
 if not exists(select 1 from tournaments where id=p_id and status='open') then raise exception 'ERR_CLOSED'; end if;
 delete from tournament_entries where tournament_id=p_id and user_id=auth.uid();
end $$;

-- ================= COLLEGAMENTO EPIC =================
create table epic_links(user_id uuid primary key references profiles on delete cascade, epic_account_id text unique not null, epic_name text, linked_at timestamptz not null default now());
create table epic_oauth_states(state text primary key, user_id uuid not null references profiles on delete cascade, created_at timestamptz not null default now());
create function epic_unlink() returns void language sql security definer set search_path=public as $$ delete from epic_links where user_id=auth.uid() $$;

-- ================= FUNZIONI ADMIN (solo ruolo admin, tutte registrate nel log) =================
create function admin_set_banned(p_user uuid,p_banned boolean,p_reason text) returns void language plpgsql security definer set search_path=public as $$
begin
 if not is_admin() then raise exception 'ERR_FORBIDDEN'; end if;
 if p_user=auth.uid() then raise exception 'ERR_SELF'; end if;
 update profiles set banned=p_banned where id=p_user;
 if p_banned then delete from queue_entries where user_id=p_user; delete from tournament_entries where user_id=p_user and tournament_id in(select id from tournaments where status='open'); end if;
 perform audit(case when p_banned then 'ban' else 'unban' end,p_user::text,jsonb_build_object('reason',p_reason));
end $$;
create function admin_resolve_match(p_match uuid,p_winner int) returns void language plpgsql security definer set search_path=public as $$
begin
 if not is_admin() then raise exception 'ERR_FORBIDDEN'; end if;
 if p_winner not in(1,2) then raise exception 'ERR_BAD_INPUT'; end if;
 if not exists(select 1 from matches where id=p_match and status in('live','disputed')) then raise exception 'ERR_NOT_FOUND'; end if;
 perform finalize_match(p_match,p_winner);
 perform audit('resolve_match',p_match::text,jsonb_build_object('winner_team',p_winner));
end $$;
create function admin_cancel_match(p_match uuid) returns void language plpgsql security definer set search_path=public as $$
begin
 if not is_admin() then raise exception 'ERR_FORBIDDEN'; end if;
 update matches set status='cancelled' where id=p_match and status in('live','disputed');
 perform audit('cancel_match',p_match::text);
end $$;
create function admin_reset_rating(p_user uuid,p_format text,p_mode text) returns void language plpgsql security definer set search_path=public as $$
begin
 if not is_admin() then raise exception 'ERR_FORBIDDEN'; end if;
 update ratings set elo=1000,wins=0,losses=0 where user_id=p_user and format=p_format and mode=p_mode;
 perform audit('reset_rating',p_user::text,jsonb_build_object('format',p_format,'mode',p_mode));
end $$;
create function admin_resolve_report(p_id uuid,p_status text,p_note text) returns void language plpgsql security definer set search_path=public as $$
begin
 if not is_admin() then raise exception 'ERR_FORBIDDEN'; end if;
 if p_status not in('resolved','dismissed') then raise exception 'ERR_BAD_INPUT'; end if;
 update reports set status=p_status,admin_note=left(p_note,500),resolved_by=auth.uid() where id=p_id and status='open';
 perform audit('report_'||p_status,p_id::text);
end $$;
create function admin_create_tournament(p_name text,p_format text,p_mode text,p_max int,p_starts timestamptz) returns uuid language plpgsql security definer set search_path=public as $$
declare tid uuid;
begin
 if not is_admin() then raise exception 'ERR_FORBIDDEN'; end if;
 insert into tournaments(name,format,mode,max_players,starts_at) values(trim(p_name),p_format,p_mode,p_max,p_starts) returning id into tid;
 perform audit('create_tournament',tid::text,jsonb_build_object('name',p_name));
 return tid;
end $$;
create function admin_set_tournament_status(p_id uuid,p_status text,p_winner uuid) returns void language plpgsql security definer set search_path=public as $$
begin
 if not is_admin() then raise exception 'ERR_FORBIDDEN'; end if;
 if p_status not in('draft','open','closed','running','finished','cancelled') then raise exception 'ERR_BAD_INPUT'; end if;
 update tournaments set status=p_status,winner_id=case when p_status='finished' then p_winner else winner_id end where id=p_id;
 perform audit('tournament_'||p_status,p_id::text,jsonb_build_object('winner',p_winner));
end $$;

-- ================= SICUREZZA (RLS) =================
alter table audit_log enable row level security; alter table teams enable row level security; alter table team_members enable row level security; alter table team_invites enable row level security;
alter table reports enable row level security; alter table tournaments enable row level security; alter table tournament_entries enable row level security; alter table epic_links enable row level security; alter table epic_oauth_states enable row level security;
revoke all on audit_log,teams,team_members,team_invites,reports,tournaments,tournament_entries,epic_links,epic_oauth_states from anon,authenticated;
grant select on audit_log,teams,team_members,team_invites,reports,tournaments,tournament_entries,epic_links to authenticated;
create policy "admin legge il log" on audit_log for select to authenticated using(is_admin());
create policy "leggo squadre" on teams for select to authenticated using(true);
create policy "leggo membri" on team_members for select to authenticated using(true);
create policy "leggo i miei inviti" on team_invites for select to authenticated using(to_user=auth.uid() or from_user=auth.uid() or team_id in(select team_id from team_members where user_id=auth.uid()));
create policy "leggo le mie segnalazioni" on reports for select to authenticated using(reporter_id=auth.uid() or is_admin());
create policy "leggo tornei" on tournaments for select to authenticated using(status<>'draft' or is_admin());
create policy "leggo iscritti" on tournament_entries for select to authenticated using(true);
create policy "leggo epic mio e dei co-giocatori" on epic_links for select to authenticated using(user_id=auth.uid() or exists(select 1 from match_players a join match_players b on a.match_id=b.match_id where a.user_id=auth.uid() and b.user_id=epic_links.user_id));

-- le funzioni chiamabili dal sito
revoke execute on function queue_ping(),queue_counts(),create_team(text),invite_to_team(text),respond_invite(uuid,boolean),kick_member(uuid),leave_team(),create_report(uuid,uuid,text),join_tournament(uuid),leave_tournament(uuid),epic_unlink(),admin_set_banned(uuid,boolean,text),admin_resolve_match(uuid,int),admin_cancel_match(uuid),admin_reset_rating(uuid,text,text),admin_resolve_report(uuid,text,text),admin_create_tournament(text,text,text,int,timestamptz),admin_set_tournament_status(uuid,text,uuid) from public,anon;
grant execute on function queue_ping(),queue_counts(),create_team(text),invite_to_team(text),respond_invite(uuid,boolean),kick_member(uuid),leave_team(),create_report(uuid,uuid,text),join_tournament(uuid),leave_tournament(uuid),epic_unlink(),admin_set_banned(uuid,boolean,text),admin_resolve_match(uuid,int),admin_cancel_match(uuid),admin_reset_rating(uuid,text,text),admin_resolve_report(uuid,text,text),admin_create_tournament(text,text,text,int,timestamptz),admin_set_tournament_status(uuid,text,uuid) to authenticated;

-- ================= REALTIME =================
do $$ declare t text; begin foreach t in array array['ratings','matches','match_players','team_members','team_invites','tournaments','tournament_entries'] loop begin execute format('alter publication supabase_realtime add table %I',t); exception when duplicate_object then null; end; end loop; end $$;
revoke execute on function join_queue(text,text),leave_queue(),report_result(uuid,int) from public,anon;
```

tests.sql 6 KB

```
-- RED KNIGHT ARENA - TEST AUTOMATICI NEL DATABASE
-- Incolla in Supabase > SQL Editor > Run. Crea 2 utenti finti, prova coda, partita, ELO, wallet, anti-duplicati,
-- contestazioni e permessi. Alla fine ANNULLA tutto (nessun dato resta). Atteso: errore finale "TUTTI I TEST SUPERATI".
do $$
declare a uuid:=gen_random_uuid(); b uuid:=gen_random_uuid(); mid uuid; mid2 uuid; r text; wa int; wb int; ta int; wint int; los uuid; win_u uuid; n int; ea int; eb int; ok boolean;
begin
 insert into auth.users(id,email,raw_user_meta_data,aud,role) values(a,'ta@test.local','{"nickname":"TestAlpha"}','authenticated','authenticated'),(b,'tb@test.local','{"nickname":"TestBravo"}','authenticated','authenticated');
 -- 1) registrazione: profilo, 9 rating, wallet 100
 if (select count(*) from ratings where user_id=a)<>9 then raise exception 'FAIL 1a: rating non creati'; end if;
 if (select balance from wallets where user_id=a)<>100 then raise exception 'FAIL 1b: saldo iniziale non 100'; end if;
 -- 2) coda e partita reale
 perform set_config('request.jwt.claims',json_build_object('sub',a,'role','authenticated')::text,true);
 if join_queue('1v1','boxfight') is not null then raise exception 'FAIL 2a: partita con un solo giocatore'; end if;
 perform set_config('request.jwt.claims',json_build_object('sub',b,'role','authenticated')::text,true);
 mid:=join_queue('1v1','boxfight');
 if mid is null then raise exception 'FAIL 2b: partita non creata con 2 giocatori'; end if;
 if (select count(*) from queue_entries where user_id in(a,b))<>0 then raise exception 'FAIL 2c: coda non svuotata'; end if;
 begin perform join_queue('1v1','boxfight'); raise exception 'FAIL 2d: doppia partita consentita'; exception when others then if sqlerrm not like '%ERR_IN_MATCH%' then raise; end if; end;
 -- 3) risultato: serve l'accordo di entrambe le squadre
 select user_id into win_u from match_players where match_id=mid and team=1; select user_id into los from match_players where match_id=mid and team=2;
 perform set_config('request.jwt.claims',json_build_object('sub',win_u,'role','authenticated')::text,true);
 if report_result(mid,1)<>'live' then raise exception 'FAIL 3a: chiusa con un solo report'; end if;
 perform set_config('request.jwt.claims',json_build_object('sub',los,'role','authenticated')::text,true);
 if report_result(mid,1)<>'done' then raise exception 'FAIL 3b: non chiusa con report concordi'; end if;
 -- 4) ELO e wallet
 select elo into ea from ratings where user_id=win_u and format='1v1' and mode='boxfight'; select elo into eb from ratings where user_id=los and format='1v1' and mode='boxfight';
 if ea<>1016 or eb<>984 then raise exception 'FAIL 4a: ELO atteso 1016/984, trovato %/%',ea,eb; end if;
 if (select balance from wallets where user_id=win_u)<>105 or (select balance from wallets where user_id=los)<>95 then raise exception 'FAIL 4b: wallet atteso 105/95'; end if;
 -- 5) anti-duplicazione
 perform report_result(mid,1); perform finalize_match(mid,1);
 if (select balance from wallets where user_id=win_u)<>105 then raise exception 'FAIL 5a: crediti duplicati'; end if;
 select count(*) into n from wallet_transactions where match_id=mid; if n<>2 then raise exception 'FAIL 5b: movimenti attesi 2, trovati %',n; end if;
 -- 6) contestazione: report discordi -> disputed -> admin risolve
 mid2:=null; perform set_config('request.jwt.claims',json_build_object('sub',a,'role','authenticated')::text,true);
 perform join_queue('1v1','zonewars'); perform set_config('request.jwt.claims',json_build_object('sub',b,'role','authenticated')::text,true); mid2:=join_queue('1v1','zonewars');
 perform set_config('request.jwt.claims',json_build_object('sub',a,'role','authenticated')::text,true); perform report_result(mid2,1);
 perform set_config('request.jwt.claims',json_build_object('sub',b,'role','authenticated')::text,true);
 if report_result(mid2,2)<>'disputed' then raise exception 'FAIL 6a: contestazione non rilevata'; end if;
 begin perform admin_resolve_match(mid2,1); raise exception 'FAIL 6b: non-admin ha risolto'; exception when others then if sqlerrm not like '%ERR_FORBIDDEN%' then raise; end if; end;
 update profiles set role='admin' where id=a; perform set_config('request.jwt.claims',json_build_object('sub',a,'role','authenticated')::text,true);
 perform admin_resolve_match(mid2,1);
 if (select status from matches where id=mid2)<>'done' then raise exception 'FAIL 6c: admin non ha chiuso'; end if;
 if (select count(*) from audit_log where action='resolve_match')<1 then raise exception 'FAIL 6d: azione admin non registrata'; end if;
 -- 7) permessi: un giocatore NON può scrivere saldi, ELO o movimenti
 execute 'set local role authenticated';
 begin update wallets set balance=99999 where user_id=b; get diagnostics n=row_count; if n>0 then raise exception 'FAIL 7a: saldo modificato'; end if; exception when insufficient_privilege then null; end;
 begin update ratings set elo=9999 where user_id=b; get diagnostics n=row_count; if n>0 then raise exception 'FAIL 7b: ELO modificato'; end if; exception when insufficient_privilege then null; end;
 begin insert into wallet_transactions(user_id,kind,amount,balance_after) values(b,'win',5,5); raise exception 'FAIL 7c: movimento inserito'; exception when insufficient_privilege then null; end;
 begin perform wallet_apply(b,'win',5,null); raise exception 'FAIL 7d: wallet_apply chiamabile'; exception when insufficient_privilege then null; end;
 execute 'reset role';
 -- 8) squadre e inviti
 perform set_config('request.jwt.claims',json_build_object('sub',a,'role','authenticated')::text,true);
 perform create_team('TeamTest'); perform invite_to_team('testbravo');
 perform set_config('request.jwt.claims',json_build_object('sub',b,'role','authenticated')::text,true);
 perform respond_invite((select id from team_invites where to_user=b and status='pending'),true);
 if (select count(*) from team_members where team_id=(select id from teams where name='TeamTest'))<>2 then raise exception 'FAIL 8: membri attesi 2'; end if;
 raise exception 'TUTTI I TEST SUPERATI (tutto annullato, nessun dato lasciato nel database)';
end $$;
```

## 3. Funzioni opzionali (VIP con Stripe e collegamento Epic)

supabase/functions/create-checkout/index.ts 3 KB

```
import Stripe from 'npm:stripe@17.4.0';
import { createClient } from 'npm:@supabase/supabase-js@2';
const stripe = new Stripe(Deno.env.get('STRIPE_SECRET_KEY')!, { httpClient: Stripe.createFetchHttpClient() });
const SITE = Deno.env.get('SITE_URL')!;
const cors = { 'Access-Control-Allow-Origin': SITE, 'Access-Control-Allow-Headers': 'authorization, x-client-info, apikey, content-type' };
const out = (b: unknown, s = 200) => new Response(JSON.stringify(b), { status: s, headers: { ...cors, 'Content-Type': 'application/json' } });
Deno.serve(async (req) => {
  if (req.method === 'OPTIONS') return new Response('ok', { headers: cors });
  try {
    const db = createClient(Deno.env.get('SUPABASE_URL')!, Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!);
    const { data: { user } } = await db.auth.getUser((req.headers.get('Authorization') ?? '').replace('Bearer ', ''));
    if (!user) return out({ error: 'Non autenticato' }, 401);
    const body = await req.json().catch(() => ({}));
    if (body.accepted !== true) return out({ error: 'Devi accettare le condizioni' }, 400);
    const { data: sub } = await db.from('subscriptions').select('*').eq('user_id', user.id).maybeSingle();
    if (sub && ['active', 'trialing'].includes(sub.status)) return out({ error: 'Hai già il VIP attivo' }, 409);
    let customer = sub?.stripe_customer_id as string | undefined;
    if (!customer) {
      customer = (await stripe.customers.create({ email: user.email, metadata: { user_id: user.id } })).id;
      await db.from('subscriptions').upsert({ user_id: user.id, stripe_customer_id: customer });
    }
    const s = await stripe.checkout.sessions.create({
      mode: 'subscription', customer, client_reference_id: user.id,
      line_items: [{ price: Deno.env.get('STRIPE_PRICE_ID')!, quantity: 1 }],
      subscription_data: { metadata: { user_id: user.id, terms_accepted_at: new Date().toISOString() } },
      success_url: `${SITE}/app.html#/vip`, cancel_url: `${SITE}/app.html#/vip`,
    });
    return out({ url: s.url });
  } catch (e) { console.error(e); return out({ error: 'Errore, riprova più tardi' }, 500); }
});
```

supabase/functions/billing-portal/index.ts 2 KB

```
import Stripe from 'npm:stripe@17.4.0';
import { createClient } from 'npm:@supabase/supabase-js@2';
const stripe = new Stripe(Deno.env.get('STRIPE_SECRET_KEY')!, { httpClient: Stripe.createFetchHttpClient() });
const SITE = Deno.env.get('SITE_URL')!;
const cors = { 'Access-Control-Allow-Origin': SITE, 'Access-Control-Allow-Headers': 'authorization, x-client-info, apikey, content-type' };
const out = (b: unknown, s = 200) => new Response(JSON.stringify(b), { status: s, headers: { ...cors, 'Content-Type': 'application/json' } });
Deno.serve(async (req) => {
  if (req.method === 'OPTIONS') return new Response('ok', { headers: cors });
  try {
    const db = createClient(Deno.env.get('SUPABASE_URL')!, Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!);
    const { data: { user } } = await db.auth.getUser((req.headers.get('Authorization') ?? '').replace('Bearer ', ''));
    if (!user) return out({ error: 'Non autenticato' }, 401);
    const { data: sub } = await db.from('subscriptions').select('stripe_customer_id').eq('user_id', user.id).maybeSingle();
    if (!sub?.stripe_customer_id) return out({ error: 'Nessun abbonamento trovato' }, 404);
    const p = await stripe.billingPortal.sessions.create({ customer: sub.stripe_customer_id, return_url: `${SITE}/app.html#/profile` });
    return out({ url: p.url });
  } catch (e) { console.error(e); return out({ error: 'Errore, riprova più tardi' }, 500); }
});
```

supabase/functions/stripe-webhook/index.ts 3 KB

```
// Deploy SENZA verifica JWT: la sicurezza è la firma di Stripe.
import Stripe from 'npm:stripe@17.4.0';
import { createClient } from 'npm:@supabase/supabase-js@2';
const stripe = new Stripe(Deno.env.get('STRIPE_SECRET_KEY')!, { httpClient: Stripe.createFetchHttpClient() });
const ACTIVE = ['active', 'trialing'];
Deno.serve(async (req) => {
  const body = await req.text();
  let ev: Stripe.Event;
  try { ev = await stripe.webhooks.constructEventAsync(body, req.headers.get('stripe-signature')!, Deno.env.get('STRIPE_WEBHOOK_SECRET')!); }
  catch { return new Response('Firma non valida', { status: 400 }); }
  if (!ev.type.startsWith('customer.subscription.')) return new Response('ignorato');
  try {
    // si rilegge lo stato attuale da Stripe: gli eventi ripetuti o in ritardo non possono sovrascrivere dati più nuovi
    const s = await stripe.subscriptions.retrieve((ev.data.object as Stripe.Subscription).id);
    const db = createClient(Deno.env.get('SUPABASE_URL')!, Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!);
    const customer = typeof s.customer === 'string' ? s.customer : s.customer.id;
    const { data: row } = await db.from('subscriptions').select('user_id,stripe_subscription_id,status').eq('stripe_customer_id', customer).maybeSingle();
    const uid = s.metadata?.user_id ?? row?.user_id;
    if (!uid) return new Response('utente non trovato');
    if (row?.stripe_subscription_id && row.stripe_subscription_id !== s.id && ACTIVE.includes(row.status) && !ACTIVE.includes(s.status)) return new Response('vecchio abbonamento ignorato');
    const end = (s as any).current_period_end ?? s.items.data[0]?.current_period_end;
    const { error } = await db.from('subscriptions').upsert({
      user_id: uid, stripe_customer_id: customer, stripe_subscription_id: s.id, status: s.status,
      current_period_end: end ? new Date(end * 1000).toISOString() : null,
      cancel_at_period_end: s.cancel_at_period_end, updated_at: new Date().toISOString(),
    });
    if (error) throw error;
    return new Response('ok');
  } catch (e) { console.error(e); return new Response('errore', { status: 500 }); }
});
```

supabase/functions/epic-link-start/index.ts 2 KB

```
// Avvia il collegamento Epic (OAuth ufficiale). Richiede EPIC_CLIENT_ID e EPIC_REDIRECT_URI.
import { createClient } from 'npm:@supabase/supabase-js@2';
const SITE = Deno.env.get('SITE_URL')!;
const cors = { 'Access-Control-Allow-Origin': SITE, 'Access-Control-Allow-Headers': 'authorization, x-client-info, apikey, content-type' };
const out = (b: unknown, s = 200) => new Response(JSON.stringify(b), { status: s, headers: { ...cors, 'Content-Type': 'application/json' } });
Deno.serve(async (req) => {
  if (req.method === 'OPTIONS') return new Response('ok', { headers: cors });
  try {
    const db = createClient(Deno.env.get('SUPABASE_URL')!, Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!);
    const { data: { user } } = await db.auth.getUser((req.headers.get('Authorization') ?? '').replace('Bearer ', ''));
    if (!user) return out({ error: 'Non autenticato' }, 401);
    const state = crypto.randomUUID();
    await db.from('epic_oauth_states').delete().lt('created_at', new Date(Date.now() - 3600_000).toISOString());
    const { error } = await db.from('epic_oauth_states').insert({ state, user_id: user.id });
    if (error) throw error;
    const u = new URL('https://www.epicgames.com/id/authorize');
    u.searchParams.set('client_id', Deno.env.get('EPIC_CLIENT_ID')!);
    u.searchParams.set('response_type', 'code');
    u.searchParams.set('scope', 'basic_profile');
    u.searchParams.set('redirect_uri', Deno.env.get('EPIC_REDIRECT_URI')!);
    u.searchParams.set('state', state);
    return out({ url: u.toString() });
  } catch (e) { console.error(e); return out({ error: 'Errore' }, 500); }
});
```

supabase/functions/epic-link-callback/index.ts 3 KB

```
// Deploy SENZA verifica JWT: Epic reindirizza qui il browser. La sicurezza è lo "state" monouso salvato dal server.
import { createClient } from 'npm:@supabase/supabase-js@2';
const SITE = Deno.env.get('SITE_URL')!;
const back = (ok: boolean) => Response.redirect(`${SITE}/app.html?epic=${ok ? 'ok' : 'error'}#profile`, 302);
Deno.serve(async (req) => {
  try {
    const url = new URL(req.url), code = url.searchParams.get('code'), state = url.searchParams.get('state');
    if (!code || !state) return back(false);
    const db = createClient(Deno.env.get('SUPABASE_URL')!, Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!);
    const { data: st } = await db.from('epic_oauth_states').select('*').eq('state', state).maybeSingle();
    await db.from('epic_oauth_states').delete().eq('state', state);
    if (!st || Date.now() - new Date(st.created_at).getTime() > 600_000) return back(false);
    const basic = btoa(`${Deno.env.get('EPIC_CLIENT_ID')}:${Deno.env.get('EPIC_CLIENT_SECRET')}`);
    const tr = await fetch('https://api.epicgames.dev/epic/oauth/v2/token', {
      method: 'POST', headers: { 'Content-Type': 'application/x-www-form-urlencoded', Authorization: `Basic ${basic}` },
      body: new URLSearchParams({ grant_type: 'authorization_code', code, redirect_uri: Deno.env.get('EPIC_REDIRECT_URI')! }),
    });
    const tok = await tr.json();
    if (!tr.ok || !tok.access_token) { console.error('token', tok); return back(false); }
    let accountId: string | undefined = tok.account_id, name: string | undefined;
    const ui = await fetch('https://api.epicgames.dev/epic/oauth/v2/userInfo', { headers: { Authorization: `Bearer ${tok.access_token}` } });
    if (ui.ok) { const j = await ui.json(); accountId = accountId ?? j.sub; name = j.preferred_username ?? j.display_name; }
    if (!accountId) return back(false);
    const { error } = await db.from('epic_links').upsert({ user_id: st.user_id, epic_account_id: accountId, epic_name: name ?? null, linked_at: new Date().toISOString() });
    return back(!error);
  } catch (e) { console.error(e); return back(false); }
});
```