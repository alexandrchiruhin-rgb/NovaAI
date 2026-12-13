# NovaAI
Это нейросеть которая сделана нецросетью, но обучал её человек :)
<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Учебный ИИ 5.0 — публичная версия с аккаунтами</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Onest:wght@400;500;600&display=swap" rel="stylesheet">
<style>
:root{--bg:#f6f4ef;--surface:#fffdf8;--ink:#1f2328;--muted:#68707a;--line:#ddd7c9;--accent:#1f8a70;--on-accent:#fff;--me:#ece6d8;color-scheme:light}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#14181c;--surface:#1c2227;--ink:#e9ecef;--muted:#9aa4ae;--line:#2d353d;--accent:#5fd0b0;--on-accent:#0f1a16;--me:#26302f;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#14181c;--surface:#1c2227;--ink:#e9ecef;--muted:#9aa4ae;--line:#2d353d;--accent:#5fd0b0;--on-accent:#0f1a16;--me:#26302f;color-scheme:dark}
:root{box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*,*::before,*::after{box-sizing:inherit}
[hidden]{display:none!important}
html,body{height:100%;margin:0}
body{font:16px/1.55 Onest,system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;background:var(--bg);color:var(--ink);display:flex;flex-direction:column}
header{display:flex;align-items:center;gap:6px;padding:6px 8px}
h1{margin:0;flex:1;text-align:center;font-size:16px;font-weight:600;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
button,.btn{font:inherit;font-weight:500;min-height:44px;border-radius:12px;padding:0 14px;cursor:pointer;display:inline-flex;align-items:center;background:transparent;color:var(--ink);border:1px solid var(--line)}
button:disabled{opacity:.5;cursor:default}
[aria-pressed="true"]{background:var(--accent);color:var(--on-accent);border-color:transparent}
.ib{width:40px;min-height:40px;padding:0;justify-content:center;font-size:20px;border-color:transparent}
input{font:inherit;color:var(--ink);background:var(--surface);border:1px solid var(--line);border-radius:12px;padding:10px 12px;min-width:0;flex:1 1 140px}
input[type=checkbox]{flex:none;width:20px;height:20px;padding:0;min-width:0}
textarea{font:inherit;color:var(--ink);background:var(--surface);border:1px solid var(--line);border-radius:12px;padding:10px 12px;resize:none;width:100%}
summary{padding:10px 4px;cursor:pointer;font-weight:500}
details{border-top:1px solid var(--line)}
.pad{padding:0 4px 12px;display:flex;flex-direction:column;gap:10px}
.row{display:flex;gap:8px;flex-wrap:wrap}
.muted{color:var(--muted);font-size:13px}
.note{margin:0;padding:4px 16px;font-size:14px;color:var(--accent)}
.note:empty{display:none}
#scrim{position:fixed;inset:0;background:rgba(0,0,0,.4);z-index:25}
#menu{position:fixed;top:0;bottom:0;left:0;width:min(340px,88vw);z-index:30;background:var(--surface);border-right:1px solid var(--line);overflow-y:auto;padding:calc(10px + env(safe-area-inset-top,0px)) 12px calc(12px + env(safe-area-inset-bottom,0px));display:flex;flex-direction:column;gap:8px}
.dhead{display:flex;align-items:center;justify-content:space-between}
.newchat{justify-content:center;background:var(--accent);color:var(--on-accent);border-color:transparent;font-weight:600}
#chatlist{display:flex;flex-direction:column;gap:2px;max-height:30vh;overflow-y:auto}
.chatitem{width:100%;min-height:40px;justify-content:flex-start;border-color:transparent;font-weight:400;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.chatitem.on{background:var(--me);font-weight:600}
#log{flex:1;min-height:0;overflow-y:auto;width:100%;max-width:760px;margin:0 auto;padding:12px 16px;display:flex;flex-direction:column;gap:14px}
#log>*{flex-shrink:0}
#hint{margin:auto;max-width:40ch;text-align:center}
#hint h2{margin:0 0 6px;font-size:22px;font-weight:600}
.sugg{display:flex;flex-wrap:wrap;gap:8px;justify-content:center;margin-top:14px}
.sg{min-height:40px;border-radius:999px;font-weight:400}
.msg{max-width:88%;min-width:0;white-space:pre-wrap;overflow-wrap:anywhere}
.me{align-self:flex-end;background:var(--me);border-radius:18px 18px 4px 18px;padding:8px 14px}
.ai{align-self:flex-start;max-width:100%;position:relative;padding:4px 4px 4px 40px;min-height:36px}
.ai::before{content:"ИИ";position:absolute;left:0;top:4px;width:30px;height:30px;border-radius:50%;background:var(--accent);color:var(--on-accent);font:600 12px/30px Onest,system-ui,sans-serif;text-align:center}
.rate{align-self:flex-start;margin-left:40px;display:flex;gap:8px;align-items:center;font-size:14px;color:var(--muted);margin-top:-6px}
.rate button{min-height:36px;padding:0 12px;font-size:14px}
.typing::after{content:"";display:inline-block;width:2px;height:1.1em;margin-left:2px;vertical-align:text-bottom;background:var(--accent);animation:blink 1s steps(1) infinite}
@keyframes blink{50%{opacity:0}}
@media (prefers-reduced-motion:reduce){.typing::after{animation:none}}
.think{margin-top:8px;font-size:13px;color:var(--muted);white-space:normal}
.think summary{padding:0;font-weight:400;cursor:pointer}
.think p{margin:4px 0 0}
.wiki{display:block;margin-top:6px;font-size:14px;color:var(--accent);white-space:normal}
.pic{display:block;margin-top:8px;width:min(320px,100%);border-radius:12px;background:#fff}
.pic.thumb{width:96px}
.code{margin:8px 0 0;padding:10px;border-radius:10px;background:var(--bg);border:1px solid var(--line);overflow-x:auto;font:13px/1.4 ui-monospace,Consolas,monospace;white-space:pre}
.vocab{display:flex;flex-wrap:wrap;gap:6px;max-height:40vh;overflow:auto}
.vocab .muted{width:100%;margin:0}
.chip{min-height:32px;padding:0 10px;font-size:14px;border-radius:999px}
.chip.has{text-decoration:underline;border-color:var(--accent)}
footer{padding:6px 12px 10px}
.composer{position:relative;max-width:760px;margin:0 auto;background:var(--surface);border:1px solid var(--line);border-radius:22px;padding:6px 8px 8px;display:flex;flex-direction:column;gap:4px;box-shadow:0 1px 8px rgba(0,0,0,.06)}
.composer textarea{border:0;background:transparent;padding:8px;max-height:140px}
.crow{display:flex;align-items:center;gap:8px}
.sp{flex:1}
#plus,#send{width:40px;min-height:40px;padding:0;justify-content:center;border-radius:50%;font-size:22px}
#send{background:var(--accent);color:var(--on-accent);border-color:transparent;font-size:20px;cursor:pointer;touch-action:manipulation;pointer-events:auto;position:relative;z-index:2}
#plusmenu{position:absolute;left:8px;bottom:58px;z-index:20;background:var(--surface);border:1px solid var(--line);border-radius:14px;padding:6px;min-width:250px;box-shadow:0 6px 24px rgba(0,0,0,.15);display:flex;flex-direction:column}
.mi{border-color:transparent;justify-content:flex-start;font-weight:400}
.mchip{display:flex;align-items:center;gap:8px;padding:2px 6px;font-size:14px;color:var(--accent)}
.mchip button{min-height:32px;padding:0 10px;font-size:13px}
#picdlg,#cpdlg{position:fixed;left:0;right:0;bottom:0;z-index:40;max-width:520px;margin:0 auto;background:var(--surface);border:1px solid var(--line);border-radius:18px 18px 0 0;padding:14px 14px calc(14px + env(safe-area-inset-bottom,0px));display:flex;flex-direction:column;gap:10px;box-shadow:0 -6px 24px rgba(0,0,0,.2)}
/* Варианты оформления интерфейса */
:root[data-ui="gpt"]{--bg:#fff;--surface:#fff;--ink:#252525;--muted:#777;--line:#e5e5e5;--accent:#10a37f;--on-accent:#fff;--me:#f4f4f4;color-scheme:light}
:root[data-ui="gpt"] #log{max-width:860px}
:root[data-ui="gpt"] .me{border-radius:18px;padding:10px 14px}
:root[data-ui="gpt"] .ai::before{content:"GPT";font-size:9px}
:root[data-ui="gpt"] .composer{border-radius:26px;box-shadow:0 2px 12px rgba(0,0,0,.08)}
:root[data-ui="claude"]{--bg:#f7f3ed;--surface:#fffdf9;--ink:#29251f;--muted:#81786e;--line:#e6ded2;--accent:#bd7651;--on-accent:#fff;--me:#eee7dc;color-scheme:light}
:root[data-ui="claude"] body{font-family:Georgia,"Times New Roman",serif}
:root[data-ui="claude"] .ai::before{content:"C";font:600 16px/30px Georgia,serif}
:root[data-ui="claude"] .me{border-radius:16px;padding:10px 14px}
:root[data-ui="claude"] .composer{border-radius:20px}
:root[data-ui="classic"]{}

#pthumb{width:96px;height:96px;object-fit:contain;border-radius:10px;background:#fff;border:1px solid var(--line);align-self:flex-start}
#cpcv{width:min(256px,100%);height:auto;border-radius:10px;border:1px solid var(--line);align-self:flex-start;background:#fff}
input[type=range]{padding:0;border:0;background:transparent}
.thumbs{display:flex;gap:6px;flex-wrap:wrap}
.thumbs img{width:64px;height:64px;object-fit:contain;border-radius:8px;background:#fff;border:1px solid var(--line)}
.vrow{display:block;width:100%;text-align:left;min-height:0;padding:8px 10px;border-radius:10px;font-weight:400;border-color:transparent;border-bottom:1px solid var(--line)}
.vrow.nodef{color:var(--muted)}
:focus-visible{outline:2px solid var(--accent);outline-offset:2px}

/* Режим компьютера: широкая рабочая область и постоянно доступная боковая панель */
@media (min-width: 1000px){
  body{display:grid;grid-template-columns:310px minmax(0,1fr);grid-template-rows:58px auto minmax(0,1fr) auto;min-height:100vh;height:100dvh;overflow:hidden}
  #menu{grid-column:1;grid-row:1/5;position:relative;inset:auto;width:310px;height:100%;max-height:100dvh;z-index:5;border-right:1px solid var(--line);padding:18px 14px;box-shadow:none}
  #menu[hidden]{display:flex!important}
  #scrim{display:none!important}
  header{grid-column:2;grid-row:1;padding:8px 24px;border-bottom:1px solid var(--line)}
  header h1{text-align:left;font-size:19px}
  #menubtn{display:none}
  #note{grid-column:2;grid-row:2;padding:4px 24px}
  #log{grid-column:2;grid-row:3;width:min(100%,1100px);max-width:1100px;padding:24px 48px;gap:20px}
  footer{display:block;grid-column:2;grid-row:4;width:100%;padding:12px 32px 22px;align-self:end}
  #form{display:flex;visibility:visible;min-height:110px}
  #box{display:block;visibility:visible;min-height:54px}
  .composer{width:min(100%,1000px);max-width:1000px;border-radius:18px;padding:10px 14px}
  .composer textarea{min-height:54px;max-height:220px;padding:12px;font-size:16px}
  #plus,#send{width:44px;min-height:44px}
  #chatlist{max-height:32vh}
  .pad{gap:12px}
  button,.btn{transition:background .15s ease,border-color .15s ease,transform .15s ease}
  button:hover,.btn:hover{border-color:var(--accent)}
}
@media (min-width:1000px) and (max-width:1250px){body{grid-template-columns:250px minmax(0,1fr)}#menu{width:250px}#log{padding-left:20px;padding-right:20px}footer{padding-left:16px;padding-right:16px}}
@media (max-width:999px){
  html,body{width:100%;height:100%;min-height:100%;overflow:hidden}
  body{display:flex;flex-direction:column;min-height:100svh;height:100dvh;overflow:hidden}
  #menu[hidden]{display:none!important}
  #menu:not([hidden]){display:flex;position:fixed;top:0;bottom:0;left:0;width:min(340px,88vw);height:100dvh;max-height:100dvh;z-index:30;overflow-y:auto;overscroll-behavior:contain}
  #scrim:not([hidden]){display:block;position:fixed;inset:0;z-index:25}
  header{display:flex;flex:0 0 auto;min-height:54px;padding:6px 8px;padding-top:max(6px,env(safe-area-inset-top,0px));}
  #menubtn{display:inline-flex;flex:0 0 40px}
  #log{display:flex;flex:1 1 0;min-height:0;width:100%;max-width:none;margin:0;padding:12px 12px calc(12px + env(safe-area-inset-bottom,0px));overflow-y:auto;overscroll-behavior:contain}
  footer{display:block;flex:0 0 auto;width:100%;padding:6px 8px calc(8px + env(safe-area-inset-bottom,0px));background:var(--bg)}
  #form,.composer{display:flex;visibility:visible;width:100%;max-width:none;min-width:0;min-height:0}
  #box{display:block;visibility:visible;width:100%;min-width:0;min-height:42px;max-height:120px;font-size:16px;}
  .composer textarea{min-height:42px;max-height:120px;padding:8px;font-size:16px}
  #plus,#send{flex:0 0 42px;width:42px;min-height:42px;touch-action:manipulation}
  .row{gap:6px}
  button,.btn{max-width:100%;touch-action:manipulation}
  input,textarea,select{font-size:16px}
}
@media (max-width:380px){
  header h1{font-size:14px}
  #log{padding-left:9px;padding-right:9px}
  footer{padding-left:6px;padding-right:6px}
  .composer{padding:5px}
}
</style>
</head>
<body>
<div id="scrim" hidden></div>
<aside id="menu" hidden aria-label="Меню">
  <div class="dhead"><b>Учебный ИИ 5.0</b><button id="mclose" class="ib" type="button" aria-label="Закрыть меню">✕</button></div>
  <details id="uai50-account-panel">
   <summary id="uai50-account-heading">👤 Войти / создать аккаунт</summary>
   <section id="uai50-card" aria-labelledby="uai50-account-heading">
    <h2>Аккаунт Учебного ИИ 5.0</h2>
    <p>Ник может повторяться, если пароль другой. Пока профили хранятся только в этом браузере и не синхронизируются между устройствами.</p>
    <label for="uai50-name">Ник</label><input id="uai50-name" autocomplete="username" maxlength="24" placeholder="Например, student_01">
    <label for="uai50-pass">Пароль</label><input id="uai50-pass" type="password" autocomplete="current-password" minlength="6" placeholder="Придумайте отдельный пароль">
    <div id="uai50-actions"><button id="uai50-login" type="button">Войти</button><button id="uai50-register" type="button">Создать профиль</button><button id="uai50-logout" type="button" hidden>Выйти</button></div>
    <div id="uai50-status" aria-live="polite">Гостевой режим активен.</div>
    <p><b>Ограничение:</b> это демонстрационные локальные профили, не защищённая облачная регистрация. Не используйте важные пароли.</p>
   </section>
  </details>
  <button id="cnew" class="newchat" type="button">＋ Новый чат</button>
  <div id="chatlist"></div>
  <button id="cdel" type="button">Удалить чат</button>
  <p id="stats" class="muted" style="margin:4px 0"></p>
  <details><summary>Режимы и оформление</summary><div class="pad">
    <div class="row"><button id="sconv" type="button" aria-pressed="true">Разговорный</button><button id="senc" type="button" aria-pressed="false">Энциклопедия</button></div>
    <div class="row"><button id="moff" type="button" aria-pressed="true">Без интернета</button><button id="mon" type="button" aria-pressed="false">С интернетом (через Claude)</button></div>
  </div></details>
  <details id="brainstatus"><summary>Состояние интеллекта и диагностика</summary><div class="pad">
    <p class="muted" style="margin:0 0 8px">Проверка показывает, какие части действительно подключены. Она ничего не удаляет и не меняет в памяти.</p>
    <div id="diag-local" class="muted">Локальный движок: проверка…</div>
    <div id="diag-knowledge" class="muted">База знаний: проверка…</div>
    <div id="diag-memory" class="muted">Память: проверка…</div>
    <div id="diag-model" class="muted">Языковая модель: проверка…</div>
    <div id="diag-cloud" class="muted">Облако: проверка…</div>
    <button id="braincheck" type="button">Проверить систему</button>
    <p id="diag-result" class="muted" style="margin:0" aria-live="polite">Автоматическая проверка ещё не запускалась.</p>
  </div></details>
  <details><summary>Внешний вид приложения</summary><div class="pad">
    <label for="uistyle" class="muted">Выберите оформление</label>
    <select id="uistyle" style="font:inherit;color:var(--ink);background:var(--surface);border:1px solid var(--line);border-radius:12px;padding:10px">
      <option value="classic">Классический</option><option value="claude">В стиле Claude</option><option value="gpt">В стиле ChatGPT</option>
    </select>
    <p class="muted" style="margin:0">Меняется только оформление чата, а не модель, которая отвечает.</p>
  </div></details>
  <details id="panel"><summary>Память и обучение</summary><div class="pad">
    <textarea id="teach" rows="4" placeholder="Вставьте текст, чтобы научить ИИ: рассказ, стихи, диалоги…"></textarea>
    <div class="row">
      <button id="learn" type="button" style="background:var(--accent);color:var(--on-accent);border-color:transparent">Запомнить текст</button>
      <label class="btn">Текст из файла<input id="txtfile" type="file" accept=".txt,text/plain" multiple hidden></label>
    </div>
    <div class="row">
      <button id="starter" type="button">Загрузить словарь и грамматику</button>
      <button id="corpus" type="button">Загрузить учебные тексты</button>
      <button id="fillall" type="button" hidden>Заполнить значения у Claude</button>
    </div>
    <label id="autolab" class="muted" hidden style="display:flex;align-items:center;gap:8px"><input id="autofill" type="checkbox"> Сразу узнавать значения новых слов после обучения (тратит лимиты)</label>
    <div class="row">
      <input id="dword" placeholder="Слово" aria-label="Слово">
      <input id="dmean" placeholder="Что оно значит" aria-label="Значение слова" style="flex-basis:220px">
      <button id="dadd" type="button">Запомнить значение</button>
    </div>
    <div class="row">
      <button id="save" type="button" hidden>Сохранить память в файл</button>
      <label class="btn">Загрузить память<input id="memfile" type="file" accept=".json,application/json" hidden></label>
      <button id="wipe" type="button">Забыть всё</button>
    </div>
    <p class="muted" style="margin:0">Биология 5–7 классов встроена в ответы: спросите «биология 5 класс», «что такое клетка», «фотосинтез», «группы животных» или «тест по биологии».</p>
    <p id="memory-access-status" class="muted" style="margin:0">Изменение общей памяти разрешено только администратору после входа.</p>
    <p class="muted" style="margin:0">Гостевой режим: чаты и память сохраняются в этом браузере на этом устройстве.</p>
  </div></details>
  <details id="vocabbox"><summary>Что я знаю</summary><div class="pad">
    <div class="row"><button id="vlist" type="button" aria-pressed="true">Значения списком</button><button id="vfilter" type="button" aria-pressed="false">Только слова без значения</button></div>
    <div id="vedit" class="row" hidden><b id="vword"></b><input id="vmean" placeholder="Значение слова" aria-label="Значение слова" style="flex-basis:220px"><button id="vsave" type="button">Сохранить значение</button></div>
    <div id="vocab" class="vocab"></div></div></details>
  <details id="englishpro"><summary>🇬🇧 Профессиональный английский</summary><div class="pad">
    <p class="muted" style="margin:0">Курс: деловая переписка, встречи, презентации, переговоры, IT и академический английский. Слова добавляются в личный словарь памяти.</p>
    <div class="row"><button id="enload" type="button">Загрузить Pro-словарь</button><button id="enemail" type="button">Шаблон делового письма</button></div>
    <div class="row"><button id="enmeeting" type="button">Практика переговоров</button><button id="enreport" type="button">Технический отчёт</button></div>
    <div id="enstatus" class="muted" aria-live="polite">Курс включает профессиональные термины, устойчивые выражения и примеры употребления.</div>
    <div class="muted"><b>Пример:</b> “I would appreciate it if you could provide an update by Friday.” — Буду признателен, если вы сообщите о ходе работы до пятницы.</div>
  </div></details>
  <details id="helpers"><summary>Помощники: другие ИИ</summary><div class="pad">
    <p class="muted" style="margin:0">Я задаю вопрос про слова без значения, а помощник отвечает. Claude отвечает сам (в режиме «С интернетом»). С остальными так: скопируйте мой вопрос в их чат, а ответ вставьте сюда.</p>
    <div class="row"><button class="hb" type="button" data-h="Claude" aria-pressed="false">Claude (авто)</button><button class="hb" type="button" data-h="DeepSeek" aria-pressed="false">DeepSeek</button><button class="hb" type="button" data-h="ChatGPT" aria-pressed="false">ChatGPT</button><button class="hb" type="button" data-h="Gemini" aria-pressed="false">Gemini</button><button class="hb" type="button" data-h="Алиса" aria-pressed="false">Алиса</button></div>
    <textarea id="hq" rows="4" readonly placeholder="Здесь появится вопрос для помощника…"></textarea>
    <div class="row"><button id="hcopy" type="button">Копировать воп
