<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Шахов Павел — консультант по путешествиям</title>
<meta name="description" content="Шахов Павел — консультант по путешествиям по России, Таиланду, Китаю, Узбекистану и другим странам. Помогу подобрать путешествие, в том числе по местам, где бывал сам.">
<meta name="keywords" content="путешествия, туры, Россия, Таиланд, Китай, Узбекистан, Слетать.ру, подбор тура, консультант по путешествиям">
<meta name="build" content="7f3a91c2">
<style>
  :root {
    --bg: #f4f8fb;
    --paper: #ffffff;
    --ink: #1d2b36;
    --muted: #5b6b78;
    --accent: #1f6f5c;
    --accent-soft: #e3eff5;
    --line: #d7e2ea;
    --blue: #1c4f8a;
    --blue-soft: #e4edf6;
  }
  * { box-sizing: border-box; }
  body {
    margin: 0;
    font-family: -apple-system, "Segoe UI", Roboto, Arial, sans-serif;
    background: var(--bg);
    color: var(--ink);
    line-height: 1.55;
  }
  .wrap { max-width: 820px; margin: 0 auto; padding: 40px 20px 80px; }
  header {
    background: var(--blue);
    color: #fff;
    border-bottom: 1px solid var(--line);
    padding: 48px 20px 40px;
    text-align: center;
  }
  header .wrap { padding: 0; }
  header h1 { color: #fff; }
  header .role { color: #d7e2f0; }
  h1 { font-size: 30px; margin: 0 0 8px; letter-spacing: 0.2px; }
  .role { color: var(--muted); font-size: 16px; margin: 0; }
  .card {
    background: var(--paper);
    border: 1px solid var(--line);
    border-radius: 14px;
    padding: 26px 28px;
    margin: 26px 0;
  }
  h2 { font-size: 20px; margin: 0 0 12px; }
  h3 { font-size: 16px; margin: 0 0 6px; }
  .lead { font-size: 17px; color: var(--ink); }
  .lead strong { color: var(--accent); }
  .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 14px; }
  .item { background: var(--blue-soft); border-radius: 10px; padding: 16px 18px; }
  .item .where { font-weight: 600; }
  .item .note { font-size: 13px; color: var(--muted); margin-top: 4px; }
  form { display: flex; gap: 10px; flex-wrap: wrap; margin-top: 14px; }
  input[type="email"] {
    flex: 1 1 260px;
    padding: 12px 14px;
    border: 1px solid var(--line);
    border-radius: 8px;
    font-size: 15px;
    font-family: inherit;
  }
  button {
    background: var(--accent);
    color: #fff;
    border: none;
    border-radius: 8px;
    padding: 12px 20px;
    font-size: 15px;
    font-family: inherit;
    cursor: pointer;
  }
  button:hover { filter: brightness(1.06); }
  .contact-actions { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 16px; }
  .btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
    min-width: 200px;
    padding: 13px 22px;
    background: var(--blue);
    color: #fff;
    border: none;
    border-radius: 10px;
    font-size: 15px;
    font-family: inherit;
    font-weight: 600;
    text-decoration: none;
    text-align: center;
    cursor: pointer;
    transition: filter 0.15s ease, box-shadow 0.15s ease;
  }
  .btn:hover { filter: brightness(1.07); box-shadow: 0 4px 14px rgba(28, 79, 138, 0.35); }
  .btn:focus-visible { outline: 3px solid #163d6b; outline-offset: 2px; }
  .btn.alt { background: var(--paper); color: var(--ink); border: 1px solid var(--line); box-shadow: none; }
  .btn.alt:hover { filter: brightness(0.98); box-shadow: 0 4px 14px rgba(29, 43, 54, 0.12); }
  .btn .label { font-weight: 400; color: rgba(255,255,255,0.88); }
  .btn.alt .label { color: var(--muted); }
  .contact-note { margin-top: 14px; color: var(--muted); font-size: 14px; }
  footer { color: var(--muted); font-size: 13px; text-align: center; margin-top: 44px; }
  @media (max-width: 520px) {
    h1 { font-size: 24px; }
    .card { padding: 20px 18px; }
  }
</style>
</head>
<body>

<header>
  <div class="wrap">
    <h1>Шахов Павел</h1>
    <p class="role">Консультант по путешествиям — Россия, Таиланд, Китай, Узбекистан и другие страны</p>
  </div>
</header>

<div class="wrap">

  <div class="card">
    <h2>Помогу подобрать путешествие</h2>
    <p class="lead">
      Я консультант по путешествиям по России, в Таиланд, Китай, Узбекистан —
      по местам, где я сам бывал с помощью <strong>Слетать.ру</strong>.
      Помогу найти путешествие и в другую страну.
    </p>
  </div>

  <div class="card">
    <h2>Куда подбираем</h2>
    <div class="grid">
      <div class="item"><div class="where">Россия</div><div class="note">Свои маршруты, проверенные лично</div></div>
      <div class="item"><div class="where">Таиланд</div><div class="note">Пляжный отдых, острова, сезонные рейсы</div></div>
      <div class="item"><div class="where">Китай</div><div class="note">Города и природа, сезонные рейсы</div></div>
      <div class="item"><div class="where">Узбекистан</div><div class="note">Самарканд, Бухара, Хива — по личным поездкам</div></div>
      <div class="item"><div class="where">Другие страны</div><div class="note">Подбор по запросу, не только из списка</div></div>
    </div>
  </div>

  <div class="card">
    <h2>Срочные путёвки и подбор по e-mail</h2>
    <p class="lead">Напишите адрес — пришлю свежие предложения и подберу вариант под ваши даты и бюджет.</p>
    <form action="mailto:shakhov-sletat@bk.ru" method="post" enctype="text/plain">
      <input type="email" name="email" placeholder="Ваш электронный адрес" required>
      <button type="submit">Подписаться</button>
    </form>
  </div>

  <div class="card">
    <h2>Индивидуальный план отдыха</h2>
    <p class="lead">
      Готов к путешествию или просто спросить — напишите мне.
      Расскажите, куда хотите и когда, — соберу план под вас.
    </p>
    <div class="contact-actions">
      <a class="btn alt" href="https://max.ru/channel_shakhovpavel_travel">
        <span>MAX</span><span class="label">канал о путешествиях</span>
      </a>
      <a class="btn" href="mailto:shakhov-sletat@bk.ru">
        <span>Письмо</span><span class="label">shakhov-sletat@bk.ru</span>
      </a>
      <a class="btn alt" href="https://vk.ru/pavelshakhov_travel">
        <span>ВКонтакте</span><span class="label">pavelshakhov_travel</span>
      </a>
    </div>
    <p class="contact-note">Откроется почта, MAX или ВКонтакте — в один клик.</p>
  </div>

  <footer>Шахов Павел · консультант по путешествиям · подбор по России и за рубежом</footer>

</div>

</body>
</html>
