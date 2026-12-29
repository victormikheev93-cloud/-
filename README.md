[deepseek_html_20261229_53bb89.html](https://github.com/user-attachments/files/36964788/deepseek_html_20261229_53bb89.html)
# -<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<title>🎄 Инструктаж по ТБ — 4В класс</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    font-family: 'Segoe UI', Arial, sans-serif;
    background: radial-gradient(circle at 50% 0%, #1a3a5c 0%, #0a1628 60%, #050a14 100%);
    color: #fff;
    min-height: 100vh;
    overflow-x: hidden;
    position: relative;
  }

  .snowflake {
    position: fixed; top: -10px; color: #fff; opacity: 0.8;
    animation: fall linear infinite; pointer-events: none; z-index: 1;
  }
  @keyframes fall { to { transform: translateY(105vh) rotate(360deg); } }

  .wrap { max-width: 1000px; margin: 0 auto; padding: 30px 20px 80px; position: relative; z-index: 2; }

  header { text-align: center; margin-bottom: 30px; }
  header h1 {
    font-size: 2.4rem;
    background: linear-gradient(90deg, #ffd700, #ff6b6b, #4ecdc4, #ffd700);
    -webkit-background-clip: text; background-clip: text; color: transparent;
    text-shadow: 0 0 30px rgba(255, 215, 0, 0.3);
    animation: glow 2s ease-in-out infinite alternate;
  }
  @keyframes glow { from { filter: brightness(1); } to { filter: brightness(1.3); } }
  header .sub { color: #a8d8ff; font-size: 1.1rem; margin-top: 8px; }
  header .dates {
    display: inline-block; margin-top: 10px; padding: 6px 18px;
    border-radius: 20px; background: rgba(255, 215, 0, 0.15);
    border: 1px solid #ffd700; color: #ffd700; font-weight: bold; font-size: 0.95rem;
  }

  .card {
    background: rgba(255, 255, 255, 0.06);
    border: 1px solid rgba(255, 215, 0, 0.35);
    border-radius: 20px; padding: 26px 28px; margin-bottom: 26px;
    box-shadow: 0 0 40px rgba(255, 215, 0, 0.12);
    backdrop-filter: blur(6px);
  }
  .card h2 { font-size: 1.5rem; color: #ffd700; margin-bottom: 16px; display: flex; align-items: center; gap: 10px; }
  .card h2 .ico { font-size: 1.6rem; }

  .rules { list-style: none; counter-reset: rule; }
  .rules li {
    counter-increment: rule; position: relative;
    padding: 10px 12px 10px 48px; margin-bottom: 8px;
    border-radius: 12px; background: rgba(255, 255, 255, 0.04);
    border-left: 3px solid #4ecdc4; line-height: 1.5; font-size: 0.98rem;
    transition: background 0.2s;
  }
  .rules li:hover { background: rgba(255, 255, 255, 0.09); }
  .rules li::before {
    content: counter(rule); position: absolute; left: 12px; top: 50%;
    transform: translateY(-50%); width: 26px; height: 26px;
    border-radius: 50%; background: linear-gradient(135deg, #ff6b6b, #c0392b);
    color: #fff; font-weight: bold; font-size: 0.85rem;
    display: flex; align-items: center; justify-content: center;
    box-shadow: 0 0 10px rgba(255, 107, 107, 0.5);
  }
  .rules li.warn { border-left-color: #ff6b6b; background: rgba(255, 107, 107, 0.1); }
  .rules li.warn::before { background: linear-gradient(135deg, #ffd700, #ff6b6b); }
  .rules li strong { color: #ffd700; }

  .phones {
    margin-top: 18px; padding: 16px 18px; border-radius: 14px;
    background: rgba(78, 205, 196, 0.12); border: 1px dashed #4ecdc4;
  }
  .phones h3 { color: #4ecdc4; font-size: 1.05rem; margin-bottom: 8px; }
  .phones p { line-height: 1.7; font-size: 0.95rem; }
  .phones b { color: #ffd700; }

  .alert {
    margin-top: 18px; padding: 14px 18px; border-radius: 14px;
    background: rgba(255, 107, 107, 0.15); border: 2px solid #ff6b6b;
    color: #ffd0d0; font-weight: bold; text-align: center; font-size: 1.05rem;
    animation: pulseWarn 1.5s ease-in-out infinite;
  }
  @keyframes pulseWarn {
    0%, 100% { box-shadow: 0 0 0 rgba(255, 107, 107, 0.6); }
    50% { box-shadow: 0 0 25px rgba(255, 107, 107, 0.9); }
  }

  .sign-block {
    background: rgba(255, 215, 0, 0.08); border: 2px solid #ffd700;
    border-radius: 20px; padding: 24px 26px; margin-bottom: 26px;
    box-shadow: 0 0 40px rgba(255, 215, 0, 0.25);
  }
  .sign-block h2 { color: #ffd700; font-size: 1.5rem; margin-bottom: 8px; display: flex; align-items: center; gap: 10px; }
  .sign-block .hint { color: #a8d8ff; font-size: 0.95rem; margin-bottom: 18px; }

  .sign-row { display: flex; gap: 12px; flex-wrap: wrap; align-items: center; }
  select {
    flex: 1; min-width: 260px; padding: 14px 16px; border-radius: 12px;
    border: 2px solid #4ecdc4; background: #0a1628; color: #fff;
    font-size: 1.05rem; cursor: pointer; outline: none;
    transition: border 0.2s, box-shadow 0.2s;
  }
  select:focus { border-color: #ffd700; box-shadow: 0 0 20px rgba(255, 215, 0, 0.5); }
  select option { background: #0a1628; color: #fff; }

  .btn-sign {
    padding: 14px 26px; border-radius: 12px; border: 2px solid #ffd700;
    background: linear-gradient(135deg, #ff6b6b, #c0392b);
    color: #fff; font-size: 1.05rem; font-weight: bold; cursor: pointer;
    transition: transform 0.15s, box-shadow 0.2s;
    box-shadow: 0 0 20px rgba(255, 107, 107, 0.5); white-space: nowrap;
  }
  .btn-sign:hover:not(:disabled) { transform: scale(1.05); box-shadow: 0 0 30px rgba(255, 215, 0, 0.9); }
  .btn-sign:active:not(:disabled) { transform: scale(0.96); }
  .btn-sign:disabled { opacity: 0.5; cursor: not-allowed; }

  .sign-msg { margin-top: 14px; font-size: 1rem; min-height: 24px; font-weight: bold; }
  .sign-msg.ok { color: #4ecdc4; }
  .sign-msg.err { color: #ff6b6b; }
  .sign-msg.load { color: #ffd700; }

  .signed-list { margin-top: 18px; }
  .signed-list h3 { color: #4ecdc4; font-size: 1.1rem; margin-bottom: 10px; }
  .signed-grid { display: flex; flex-wrap: wrap; gap: 8px; }
  .chip {
    padding: 8px 14px; border-radius: 20px;
    background: rgba(78, 205, 196, 0.18); border: 1px solid #4ecdc4;
    font-size: 0.9rem; color: #d0f5f0;
    display: flex; align-items: center; gap: 6px;
  }
  .chip .check { color: #4ecdc4; font-weight: bold; }
  .chip .time { color: #a8d8ff; font-size: 0.78rem; }

  .actions { text-align: center; margin-top: 10px; }
  .btn-print {
    padding: 16px 36px; border-radius: 14px; border: 2px solid #4ecdc4;
    background: linear-gradient(135deg, #16a085, #0e6655);
    color: #fff; font-size: 1.15rem; font-weight: bold; cursor: pointer;
    transition: transform 0.15s, box-shadow 0.2s;
    box-shadow: 0 0 25px rgba(78, 205, 196, 0.5);
  }
  .btn-print:hover { transform: scale(1.05); box-shadow: 0 0 35px rgba(78, 205, 196, 0.9); }

  #printDoc {
    display: none; background: #fff; color: #000;
    padding: 40px 50px; font-family: 'Times New Roman', Times, serif;
  }
  #printDoc h1 { text-align: center; font-size: 1.6rem; margin-bottom: 6px; }
  #printDoc .doc-sub { text-align: center; font-size: 1rem; margin-bottom: 24px; }
  #printDoc table { width: 100%; border-collapse: collapse; margin-top: 16px; }
  #printDoc th, #printDoc td {
    border: 1px solid #000; padding: 8px 10px; font-size: 0.95rem; text-align: left;
  }
  #printDoc th { background: #eee; text-align: center; }
  #printDoc td.num { text-align: center; width: 40px; }
  #printDoc td.sign { width: 160px; }
  #printDoc .doc-footer { margin-top: 30px; font-size: 0.95rem; }
  #printDoc .doc-footer p { margin-bottom: 8px; }
  #printDoc .sign-line { margin-top: 30px; display: flex; justify-content: space-between; font-size: 0.95rem; }

  @media print {
    body { background: #fff; }
    .wrap, .snowflake, header, .card, .sign-block, .actions { display: none !important; }
    #printDoc { display: block !important; }
  }

  @media (max-width: 600px) {
    header h1 { font-size: 1.5rem; }
    .card { padding: 18px 16px; }
    .rules li { font-size: 0.9rem; padding-left: 42px; }
    .sign-row { flex-direction: column; align-items: stretch; }
    .btn-sign { width: 100%; }
  }
</style>
</head>
<body>

<div class="wrap">

  <header>
    <h1>🎄 Инструктаж по технике безопасности 🎅</h1>
    <div class="sub">4В класс • МОАУ «СОШ № 15 г. Орска»</div>
    <div class="dates">Зимние каникулы: 31.12.2026 — 11.01.2027</div>
  </header>

  <div class="card">
    <h2><span class="ico">📋</span> Содержание инструктажа</h2>
    <ol class="rules">
      <li><strong>Безопасность на каждый день.</strong> Постоянно быть предельно внимательным и осторожным (дома, на улице). Следить за здоровьем, не переутомляться, вести здоровый образ жизни, быть внимательным при знакомствах и выборе друзей.</li>
      <li><strong>ПДД.</strong> Поведение пешехода на зимней дороге: переходить только по пешеходному переходу, не играть на проезжей части, учитывать гололёд и плохую видимость.</li>
      <li class="warn"><strong>Правила пожарной безопасности.</strong> В особенности использование <strong>пиротехники (петарды, фейерверки, хлопушки)</strong>. Запускать пиротехнику можно только взрослым, на открытой площадке, вдали от зданий, деревьев и людей. <strong>Нельзя</strong> бросать петарды в людей, животных, окна, под машины, носить в карманах, разбирать и поджигать без взрослых. Не использовать самодельные и просроченные изделия!</li>
      <li><strong>Электробезопасность.</strong> Не трогать оголённые провода, не пользоваться неисправными электроприборами, не оставлять включённые приборы без присмотра, не играть с розетками.</li>
      <li><strong>Правила безопасности в сети Интернет.</strong> Не сообщать личные данные незнакомцам, не переходить по подозрительным ссылкам, не скачивать неизвестные файлы, советоваться со взрослыми.</li>
      <li><strong>Правила поведения в общественных местах.</strong> Вести себя культурно, не шуметь, не толкаться, соблюдать правила торговых центров, кинотеатров, транспорта.</li>
      <li><strong>Правила поведения на ж/д транспорте.</strong> Не ходить по путям, не перебегать перед поездом, не запрыгивать на подножки, не играть рядом с железной дорогой.</li>
      <li class="warn"><strong>Правила поведения на водоёмах в зимний период.</strong> «Тонкий лёд»: <strong>выходить на лёд категорически запрещено!</strong> «Осторожно, гололёд!»: ходить мелкими шагами, не держать руки в карманах, смотреть под ноги.</li>
      <li><strong>Правила безопасности при катании на несанкционированных горках.</strong> Кататься только на оборудованных горках, вдали от дорог, водоёмов и препятствий.</li>
      <li><strong>Правила ТБ «Игра в снежки».</strong> Не целиться в голову и лицо, не бросать снег с камнями и льдом, не играть рядом с дорогой и окнами.</li>
      <li><strong>Профилактика инфекционных заболеваний.</strong> Соблюдать санэпидемиологические нормы: мыть руки, проветривать помещение, избегать контакта с больными, при необходимости носить маску.</li>
      <li class="warn"><strong>Правила поведения при травмировании, обморожении и переохлаждении.</strong> Одеваться по погоде, не оставаться долго на морозе, при первых признаках — сообщить взрослым, обратиться к врачу.</li>
      <li><strong>Ответственность за последствия необдуманных поступков,</strong> причинивших вред окружающим.</li>
      <li><strong>Запрет ношения колющих, режущих и других предметов,</strong> представляющих опасность для окружающих (ножей, зажигалок, пиротехники и т.п.).</li>
      <li><strong>Поведение при угрозе возникновения теракта,</strong> при нахождении посторонних вещей. Не трогать подозрительные предметы, сообщить взрослым, не поднимать панику.</li>
      <li><strong>Встречи с собаками.</strong> Не убегать, не махать руками, не смотреть в глаза, не подходить к бездомным животным, не трогать еду.</li>
      <li class="warn"><strong>Соблюдение комендантского часа — до 22.00!</strong> Находиться на улице без сопровождения взрослых после 22:00 запрещено.</li>
    </ol>

    <div class="phones">
      <h3>📞 Телефоны доверия</h3>
      <p>
        <b>8 (800) 200-01-22</b> — единый телефон доверия для детей, подростков и родителей<br>
        <b>8 (800) 707-02-01</b> — горячая линия психологической помощи «Школа доверия»
      </p>
    </div>

    <div class="alert">❗ Не употреблять лекарственные препараты без назначения врача! ❗</div>
  </div>

  <div class="sign-block">
    <h2><span class="ico">✍️</span> Подтверждение ознакомления</h2>
    <p class="hint">Выбери своё имя из списка и нажми кнопку — подпись уйдёт в общую таблицу учителя.</p>

    <div class="sign-row">
      <select id="studentSelect">
        <option value="">— Выбери своё имя —</option>
      </select>
      <button class="btn-sign" id="signBtn">✅ Я ознакомлен(а)</button>
    </div>
    <div class="sign-msg" id="signMsg"></div>

    <div class="signed-list">
      <h3>Уже ознакомились (<span id="signedCount">0</span> из 28):</h3>
      <div class="signed-grid" id="signedGrid"></div>
    </div>
  </div>

  <div class="actions">
    <button class="btn-print" id="printBtn">🖨️ Сформировать и распечатать документ</button>
  </div>

</div>

<div id="printDoc">
  <h1>ЛИСТ ОЗНАКОМЛЕНИЯ С ИНСТРУКТАЖЕМ</h1>
  <div class="doc-sub">
    по технике безопасности во время зимних каникул (31.12.2026 — 11.01.2027)<br>
    4В класс, МОАУ «Средняя общеобразовательная школа № 15 г. Орска»
  </div>

  <table id="docTable">
    <thead>
      <tr>
        <th>№</th>
        <th>Фамилия Имя</th>
        <th>Дата и время ознакомления</th>
        <th>Подпись</th>
      </tr>
    </thead>
    <tbody id="docBody"></tbody>
  </table>

  <div class="doc-footer">
    <p>Инструктаж провёл(а): ______________________________ / ____________________ /</p>
    <div class="sign-line">
      <span>Дата: «____» ______________ 20___ г.</span>
      <span>Подпись инструктора: ______________</span>
    </div>
  </div>
</div>

<script>
// =====================================================
// 🔥 ТВОЙ URL УЖЕ ПОДСТАВЛЕН
// =====================================================
const SCRIPT_URL = "https://script.google.com/macros/s/AKfycbwpZH4HMXcsM3mqyDFrQ0WVKsgd-z9eIFhmmJI9ECeRKj4_XBUilEq37G_cWBUmrgnd/exec";

// ===== СПИСОК УЧЕНИКОВ =====
const students = [
  "Абдикаримов Адильхан",
  "Акимова Полина",
  "Блохина Александра",
  "Валишин Вадим",
  "Горбунов Артемий",
  "Горнова Амина",
  "Горнова Камила",
  "Грачева Екатерина",
  "Камаев Алексей",
  "Корнева Ольга",
  "Костюнина Василиса",
  "Котвицкая Валерия",
  "Кретушев Егор",
  "Кручинина Полина",
  "Мамошина Мелания",
  "Михеева Мария",
  "Мухина Олеся",
  "Наследов Андрей",
  "Омельченко Мария",
  "Охота Владислав",
  "Переплётчиков Александр",
  "Плешков Кирилл",
  "Полчева Дарина",
  "Сейфуллина Алиса",
  "Субботин Кирилл",
  "Чистякова Кристина",
  "Шуваев Ярослав",
  "Шукитаев Аян"
];

const CLASS_NAME = "4В";
const TOPIC = "Зимние каникулы 31.12.2026-11.01.2027";

// ===== СОСТОЯНИЕ =====
let signed = {}; // { "Имя": "дата" }

const select = document.getElementById("studentSelect");
const signBtn = document.getElementById("signBtn");
const signMsg = document.getElementById("signMsg");
const signedGrid = document.getElementById("signedGrid");
const signedCount = document.getElementById("signedCount");

// ===== ЗАПОЛНЕНИЕ SELECT =====
function fillSelect() {
  select.innerHTML = '<option value="">— Выбери своё имя —</option>';
  students.forEach((name, i) => {
    const opt = document.createElement("option");
    opt.value = i;
    opt.textContent = name + (signed[name] ? "  ✅" : "");
    select.appendChild(opt);
  });
}

// ===== ОТОБРАЖЕНИЕ ПОДПИСАВШИХ =====
function renderSigned() {
  signedGrid.innerHTML = "";
  const names = Object.keys(signed).sort(
    (a, b) => students.indexOf(a) - students.indexOf(b)
  );
  names.forEach(name => {
    const chip = document.createElement("div");
    chip.className = "chip";
    chip.innerHTML = `<span class="check">✔</span> ${name} <span class="time">${signed[name]}</span>`;
    signedGrid.appendChild(chip);
  });
  signedCount.textContent = names.length;
}

// ===== ЗАГРУЗКА ПОДПИСЕЙ С СЕРВЕРА =====
async function loadSigned() {
  try {
    const res = await fetch(SCRIPT_URL, { method: "GET", redirect: "follow" });
    const data = await res.json();
    if (data.ok && data.list) {
      signed = {};
      data.list.forEach(item => {
        signed[item.name] = item.time;
      });
      renderSigned();
      fillSelect();
    }
  } catch (e) {
    console.warn("Не удалось загрузить подписи:", e);
  }
}

// ===== ОТПРАВКА ПОДПИСИ =====
signBtn.addEventListener("click", async () => {
  const idx = select.value;
  if (idx === "") {
    signMsg.className = "sign-msg err";
    signMsg.textContent = "⚠️ Сначала выбери своё имя из списка!";
    return;
  }

  const name = students[idx];
  if (signed[name]) {
    signMsg.className = "sign-msg err";
    signMsg.textContent = `⚠️ ${name} уже отмечался(лась) ранее (${signed[name]}).`;
    return;
  }

  signBtn.disabled = true;
  signMsg.className = "sign-msg load";
  signMsg.textContent = "⏳ Отправляем подпись...";

  const now = new Date();
  const stamp = now.toLocaleString("ru-RU", {
    day: "2-digit", month: "2-digit", year: "numeric",
    hour: "2-digit", minute: "2-digit"
  });

  try {
    const res = await fetch(SCRIPT_URL, {
      method: "POST",
      redirect: "follow",
      headers: { "Content-Type": "text/plain;charset=utf-8" },
      body: JSON.stringify({
        name: name,
        time: stamp,
        cls: CLASS_NAME,
        topic: TOPIC
      })
    });
    const data = await res.json();

    if (data.ok) {
      signed[name] = stamp;
      signMsg.className = "sign-msg ok";
      signMsg.textContent = `✅ ${name}, ты ознакомлен(а)! Подпись сохранена ${stamp}.`;
      select.value = "";
      renderSigned();
      fillSelect();
      launchConfetti();
    } else {
      signMsg.className = "sign-msg err";
      signMsg.textContent = "⚠️ " + (data.msg || "Ошибка. Попробуй ещё раз.");
    }
  } catch (e) {
    signMsg.className = "sign-msg err";
    signMsg.textContent = "⚠️ Нет связи с сервером. Проверь интернет и попробуй снова.";
    console.error(e);
  }

  signBtn.disabled = false;
});

// ===== КОНФЕТТИ =====
function launchConfetti() {
  const confColors = ["#ffd700", "#ff6b6b", "#4ecdc4", "#ffe66d", "#a8e6cf", "#ff8b94"];
  for (let i = 0; i < 60; i++) {
    const c = document.createElement("div");
    c.style.cssText = `
      position: fixed;
      left: ${Math.random() * 100}vw;
      top: -20px;
      width: ${6 + Math.random() * 8}px;
      height: ${6 + Math.random() * 8}px;
      background: ${confColors[Math.floor(Math.random() * confColors.length)]};
      border-radius: ${Math.random() > 0.5 ? "50%" : "2px"};
      z-index: 100;
      pointer-events: none;
      animation: confettiFall ${2 + Math.random() * 2}s linear forwards;
      animation-delay: ${Math.random() * 0.5}s;
    `;
    document.body.appendChild(c);
    setTimeout(() => c.remove(), 5000);
  }
}
const style = document.createElement("style");
style.textContent = `@keyframes confettiFall { to { transform: translateY(105vh) rotate(720deg); opacity: 0; } }`;
document.head.appendChild(style);

// ===== ПЕЧАТЬ =====
document.getElementById("printBtn").addEventListener("click", () => {
  const tbody = document.getElementById("docBody");
  tbody.innerHTML = "";
  students.forEach((name, i) => {
    const tr = document.createElement("tr");
    const date = signed[name] || "";
    tr.innerHTML = `
      <td class="num">${i + 1}</td>
      <td>${name}</td>
      <td>${date}</td>
      <td class="sign">${date ? "✔" : ""}</td>
    `;
    tbody.appendChild(tr);
  });
  window.print();
});

// ===== СНЕЖИНКИ =====
(function createSnow() {
  const flakes = ["❄", "❅", "❆", "•", "*"];
  for (let i = 0; i < 40; i++) {
    const s = document.createElement("div");
    s.className = "snowflake";
    s.textContent = flakes[Math.floor(Math.random() * flakes.length)];
    s.style.left = Math.random() * 100 + "vw";
    s.style.fontSize = (0.6 + Math.random() * 1.2) + "em";
    s.style.opacity = 0.3 + Math.random() * 0.6;
    s.style.animationDuration = (6 + Math.random() * 8) + "s";
    s.style.animationDelay = Math.random() * 8 + "s";
    document.body.appendChild(s);
  }
})();

// ===== СТАРТ =====
fillSelect();
renderSigned();
loadSigned();

// Автообновление раз в 15 сек
setInterval(loadSigned, 15000);
</script>
</body>
</html>
