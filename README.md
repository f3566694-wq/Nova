<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Nova</title>
<meta name="claude:search" content="Чат с ИИ-помощником на русском языке. Можно задавать любые вопросы и получать ответы в виде переписки. Простой мобильный интерфейс.">
<style>
:root{color-scheme:light;--bg:#f5f5f7;--card:#fff;--text:#1d1d1f;--acc:#0066cc;--on:#fff;box-sizing:border-box;padding:env(safe-area-inset-top,0px) 0 env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){color-scheme:dark;--bg:#000;--card:#1c1c1e;--text:#f5f5f7;--acc:#0a5fc2}}
:root[data-theme="dark"]{color-scheme:dark;--bg:#000;--card:#1c1c1e;--text:#f5f5f7;--acc:#0a5fc2}
*{box-sizing:border-box}
html,body{height:100%;margin:0}
body{background:var(--bg);color:var(--text);font:16px -apple-system,system-ui,sans-serif;display:flex;flex-direction:column}
header,footer{display:flex;gap:8px;padding:10px 12px;align-items:center}
header b{flex:1;font-size:18px}
main{flex:1;overflow-y:auto;padding:0 12px;display:flex;flex-direction:column;gap:8px}
.m{background:var(--card);padding:10px 14px;border-radius:18px;max-width:88%;white-space:pre-wrap;overflow-wrap:anywhere;align-self:flex-start}
.u{background:var(--acc);color:var(--on);align-self:flex-end}
textarea{flex:1;font:inherit;border:0;border-radius:20px;padding:10px 14px;background:var(--card);color:var(--text);resize:none}
button{font:inherit;border:0;border-radius:20px;padding:10px 16px;background:var(--acc);color:var(--on)}
button:disabled{opacity:.5}
</style>
</head>
<body>
<header><b>Nova</b><button id="clear">Новый чат</button></header>
<main id="log"></main>
<footer><textarea id="q" rows="1" placeholder="Спросите что угодно…"></textarea><button id="send">➤</button></footer>
<script>
const $=id=>document.getElementById(id);
let hist=[],busy=false;
try{hist=JSON.parse(localStorage.getItem('chat'))||[]}catch(e){}
function add(text,user){const d=document.createElement('div');d.className='m'+(user?' u':'');d.textContent=text;$('log').appendChild(d);$('log').scrollTop=1e9;return d}
function save(){try{localStorage.setItem('chat',JSON.stringify(hist))}catch(e){}}
function draw(){$('log').textContent='';add('Привет! Я ваш ИИ-помощник. Чем помочь?');hist.forEach(m=>add(m.content,m.role==='user'))}
draw();
let pass='';
async function send(){
  const t=$('q').value.trim();if(!t||busy)return;
  if(!pass)pass=prompt('Введите пароль сайта')||'';
  if(!pass)return;
  busy=true;$('send').disabled=$('clear').disabled=true;
  $('q').value='';add(t,true);const out=add('Думаю…');
  try{
    const r=await fetch('/api/chat',{method:'POST',headers:{'content-type':'application/json'},body:JSON.stringify({password:pass,messages:[...hist.slice(-12),{role:'user',content:t}]})});
    const d=await r.json();
    if(r.status===401)pass='';
    if(!r.ok)throw new Error(d.error);
    out.textContent=d.text;
    hist.push({role:'user',content:t},{role:'assistant',content:d.text});save();
  }catch(e){out.textContent='Не получилось: '+e.message;$('q').value=t}
  busy=false;$('send').disabled=$('clear').disabled=false;
}
$('send').onclick=send;
$('clear').onclick=()=>{hist=[];save();draw()};
</script>
</body>
</html>
// Сервер: ключ и пароль берутся из настроек Vercel, в странице их нет
let hits = [];
export default async function handler(req, res) {
  if (req.method !== 'POST') return res.status(405).json({ error: 'Только POST' });
  const now = Date.now();
  hits = hits.filter(t => now - t < 60000);
  if (hits.length >= 10) return res.status(429).json({ error: 'Слишком много запросов, подождите минуту.' });
  hits.push(now);

  const { password, messages } = req.body || {};
  if (!process.env.SITE_PASSWORD || password !== process.env.SITE_PASSWORD)
    return res.status(401).json({ error: 'Неверный пароль.' });
  if (!Array.isArray(messages) || !messages.length || JSON.stringify(messages).length > 20000)
    return res.status(400).json({ error: 'Слишком длинный разговор. Начните новый чат.' });

  try {
    const r = await fetch('https://api.anthropic.com/v1/messages', {
      method: 'POST',
      headers: {
        'content-type': 'application/json',
        'x-api-key': process.env.ANTHROPIC_API_KEY,
        'anthropic-version': '2023-06-01'
      },
      body: JSON.stringify({
        model: 'claude-haiku-5-5',
        max_tokens: 1000,
        system: 'Ты полезный помощник. Отвечай на языке собеседника, ясно и без Markdown.',
        messages
      })
    });
    const data = await r.json();
    if (!r.ok) return res.status(502).json({ error: data.error?.message || 'Ошибка API' });
    const text = data.content.filter(c => c.type === 'text').map(c => c.text).join('');
    res.status(200).json({ text });
  } catch (e) {
    res.status(502).json({ error: 'Нет связи с ИИ. Попробуйте ещё раз.' });
  }
}

