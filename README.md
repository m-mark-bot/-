#<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Тренажёр по математике: числа от 1 до 20</title>
<style>
  * { box-sizing: border-box; }
  body {
    font-family: Arial, sans-serif; background: #f0f4ff;
    display: flex; justify-content: center;
    min-height: 100vh; margin: 0; padding: 20px;
  }
  .card {
    background: #fff; border-radius: 20px;
    box-shadow: 0 4px 20px rgba(0,0,0,.1);
    padding: 30px; max-width: 440px; width: 100%;
    text-align: center; height: fit-content;
  }
  h1 { color: #3b5bdb; font-size: 24px; margin-top: 0; }
  select { font-size: 16px; padding: 8px 12px; border-radius: 8px;
    border: 2px solid #3b5bdb; min-width: 220px; }
  .row { margin: 10px 0; }
  .row label { display: block; margin-bottom: 5px; font-weight: bold; color: #333; }
  .settings button {
    margin-top: 15px; font-size: 18px; padding: 10px 30px;
    border: none; border-radius: 12px;
    background: #3b5bdb; color: #fff; cursor: pointer;
  }
  .example { font-size: 44px; font-weight: bold; margin: 20px 0; }
  input {
    font-size: 32px; width: 110px; text-align: center;
    padding: 8px; border: 3px solid #ccc; border-radius: 10px;
  }
  input:focus { outline: none; border-color: #3b5bdb; }
  .check {
    display: block; margin: 15px auto; font-size: 20px;
    padding: 10px 30px; border: none; border-radius: 12px;
    background: #3b5bdb; color: #fff; cursor: pointer;
  }
  .check:hover { background: #2f4bc0; }
  .feedback { min-height: 28px; font-size: 20px; font-weight: bold; }
  .good { color: #2e9e44; } .bad { color: #d6336c; }
  .score { margin-top: 15px; font-size: 18px; color: #555; }
  .big {
    font-size: 56px; border: 3px dashed #3b5bdb; border-radius: 15px;
    padding: 10px 30px; margin: 10px auto; width: fit-content;
  }
  .hidden { display: none; }
  .opts { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-top: 10px; }
  .opts button {
    font-size: 28px; padding: 15px 0; font-weight: bold;
    border: 3px solid #3b5bdb; border-radius: 12px;
    background: #fff; color: #3b5bdb; cursor: pointer;
  }
  .opts button:hover { background: #e7efff; }
</style>
</head>
<body>
<div class="card">
  <h1>🧮 Тренажёр: числа от 1 до 20</h1>

  <!-- Экран настройки -->
  <div id="setup">
    <div class="row">
      <label>Режим</label>
      <select id="mode">
        <option value="examples">Примеры — вводишь ответ</option>
        <option value="quiz">Викторина — выбираешь ответ</option>
      </select>
    </div>
    <div class="row">
      <label>Сложность</label>
      <select id="diff">
        <option value="easy">Лёгкий — числа до 10</option>
        <option value="medium">Средний — числа до 20</option>
        <option value="hard">Сложный — два действия и «?»</option>
      </select>
    </div>
    <div class="row">
      <label>Действие</label>
      <select id="op">
        <option value="plus">Сложение (+)</option>
        <option value="minus">Вычитание (−)</option>
        <option value="mix">Сложение и вычитание</option>
      </select>
    </div>
    <div class="row">
      <label>Сколько примеров</label>
      <select id="count">
        <option>10</option><option selected>20</option><option>30</option>
      </select>
    </div>
    <button onclick="start()">Начать!</button>
  </div>

  <!-- Экран игры -->
  <div id="game" class="hidden">
    <p>Вопрос <span id="num"></span> из <span id="total"></span></p>
    <div class="example" id="task"></div>
    <div id="inputBlock">
      <input type="number" id="answer" autocomplete="off">
      <button class="check" onclick="checkInput()">Ответить</button>
    </div>
    <div id="optsBlock" class="opts hidden"></div>
    <div class="feedback" id="feedback"></div>
    <div class="score">✅ Правильно: <span id="right">0</span> | ❌ Ошибок: <span id="wrong">0</span></div>
  </div>

  <!-- Экран результата -->
  <div id="result" class="hidden">
    <p>Ты справился! Твой результат:</p>
    <div class="big" id="mark"></div>
    <p id="praise"></p>
    <button class="check" onclick="location.reload()">Ещё раз</button>
  </div>
</div>

<script>
let mode, diff, op, total, current, right, wrong, correctAnswer, locked = false;

function start() {
  mode = document.getElementById('mode').value;
  diff = document.getElementById('diff').value;
  op   = document.getElementById('op').value;
  total = +document.getElementById('count').value;
  current = right = wrong = 0;
  show('setup', false); show('game', true);
  document.getElementById('total').textContent = total;
  next();
}

function show(id, on) { document.getElementById(id).classList.toggle('hidden', !on); }
function rnd(n) { return 1 + Math.floor(Math.random() * n); }
function shuffle(arr) {
  for (let i = arr.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [arr[i], arr[j]] = [arr[j], arr[i]];
  }
  return arr;
}

// Генерация задания в зависимости от режима и сложности
function genTask() {
  const max = diff === 'easy' ? 10 : 20;
  const hard = diff === 'hard';
  const sign = (op === 'plus' || (op === 'mix' && Math.random() < 0.5)) ? '+' : '−';

  // В викторине иногда встречается вопрос «продолжи ряд чисел»
  if (mode === 'quiz' && Math.random() < 0.25) {
    const step = diff === 'easy' ? 1
               : diff === 'medium' ? (Math.random() < 0.5 ? 1 : 2)
               : (Math.random() < 0.5 ? 2 : 3);
    const s = rnd(20 - 3 * step);
    return { text: `${s}, ${s + step}, ?, ${s + 3 * step}`, answer: s + 2 * step };
  }

  if (hard) {
    // Сложный: либо цепочка из двух действий, либо «найди пропущенное число»
    if (Math.random() < 0.5) {
      const a = rnd(max - 1);
      if (sign === '+') {
        const b = rnd(max - a), s = a + b, c = rnd(s);
        return { text: `${a} + ${b} − ${c} = ?`, answer: s - c };
      } else {
        const b = rnd(a), s = a - b, c = rnd(max - s);
        return { text: `${a} − ${b} + ${c} = ?`, answer: s + c };
      }
    }
    if (sign === '+') {
      const res = rnd(max), a = rnd(res - 1);
      return { text: `${a} + ? = ${res}`, answer: res - a };
    }
    if (Math.random() < 0.5) {
      const c = rnd(max - 1), a = c + rnd(max - c);
      return { text: `${a} − ? = ${c}`, answer: a - c };
    }
    const b = rnd(max - 1), c = rnd(max - b);
    return { text: `? − ${b} = ${c}`, answer: b + c };
  }

  // Лёгкий и средний: обычные примеры в пределах 10 или 20
  if (sign === '+') {
    const a = rnd(max - 1), b = rnd(max - a);
    return { text: `${a} + ${b} = ?`, answer: a + b };
  }
  const a = rnd(max), b = rnd(a);
  return { text: `${a} − ${b} = ?`, answer: a - b };
}

// 4 варианта ответа для викторины: правильный + похожие числа рядом
function makeOptions(ans) {
  const set = new Set([ans]);
  let guard = 0;
  while (set.size < 4 && guard++ < 100) {
    const d = ans + (Math.random() < 0.5 ? -1 : 1) * rnd(4);
    if (d >= 0 && d <= 20) set.add(d);
  }
  for (let d = 0; d <= 20 && set.size < 4; d++) set.add(d);
  return [...set];
}

function next() {
  if (current >= total) return finish();
  locked = false;
  const t = genTask();
  correctAnswer = t.answer;
  document.getElementById('num').textContent = current + 1;
  document.getElementById('task').textContent = t.text;
  const fb = document.getElementById('feedback');
  fb.textContent = ''; fb.className = 'feedback';

  if (mode === 'quiz') {
    show('inputBlock', false); show('optsBlock', true);
    const box = document.getElementById('optsBlock');
    box.innerHTML = '';
    makeOptions(correctAnswer).forEach(v => {
      const b = document.createElement('button');
      b.textContent = v;
      b.onclick = () => checkOption(v, b);
      box.appendChild(b);
    });
  } else {
    show('optsBlock', false); show('inputBlock', true);
    const inp = document.getElementById('answer');
    inp.value = ''; inp.focus();
  }
}

function checkInput() {
  const val = document.getElementById('answer').value;
  if (val === '') return;
  grade(+val === correctAnswer, null);
}

function checkOption(v, btn) {
  if (locked) return;   // после первого клика кнопки блокируются
  locked = true;
  grade(v === correctAnswer, btn);
}

function grade(ok, btn) {
  const fb = document.getElementById('feedback');
  if (ok) {
    right++; fb.textContent = '✅ Верно!'; fb.className = 'feedback good';
  } else {
    wrong++;
    fb.textContent = `❌ Неверно. Правильный ответ: ${correctAnswer}`;
    fb.className = 'feedback bad';
    if (btn) { btn.style.borderColor = '#d6336c'; btn.style.color = '#d6336c'; }
  }
  // В викторине подсвечиваем правильный вариант зелёным
  if (mode === 'quiz') {
    [...document.getElementById('optsBlock').children].forEach(b => {
      if (+b.textContent === correctAnswer) {
        b.style.borderColor = '#2e9e44'; b.style.color = '#2e9e44';
      }
    });
  }
  document.getElementById('right').textContent = right;
  document.getElementById('wrong').textContent = wrong;
  current++;
  setTimeout(next, 1000);
}

function finish() {
  show('game', false); show('result', true);
  const mark = right >= total * 0.9 ? '5' : right >= total * 0.7 ? '4' : '3';
  document.getElementById('mark').textContent = mark;
  document.getElementById('praise').textContent =
    right === total ? 'Идеально! 🏆'
    : right >= total * 0.7 ? 'Хорошая работа!'
    : 'Попробуй ещё раз — получится!';
}

document.getElementById('answer').addEventListener('keydown', e => {
  if (e.key === 'Enter') checkInput();
});
</script>
</body>
</html>
 -
