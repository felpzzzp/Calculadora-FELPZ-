<!DOCTYPE html>
<html lang="pt">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Calculadora</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, sans-serif;
      background: #1b2430;
      color: #eef2f7;
      min-height: 100dvh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 16px;
    }
    .calc {
      width: 100%;
      max-width: 340px;
      background: #141b24;
      border: 1px solid #2a3646;
      border-radius: 16px;
      padding: 16px;
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.35);
    }
    .display {
      width: 100%;
      background: #232f3e;
      color: #fff;
      border: 1px solid #3a4b60;
      border-radius: 10px;
      padding: 16px;
      font-size: 28px;
      text-align: right;
      margin-bottom: 14px;
      overflow-x: auto;
      min-height: 64px;
    }
    .grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 10px;
    }
    button {
      background: #243142;
      color: #eef2f7;
      border: none;
      border-radius: 10px;
      padding: 16px;
      font-size: 18px;
      font-weight: 600;
      cursor: pointer;
    }
    button:active { opacity: 0.8; }
    .op { background: #2d4057; color: #7dd3fc; }
    .eq { background: #29b6f6; color: #08131c; grid-column: span 2; }
    .clear { background: #3b2630; color: #fca5a5; }
  </style>
</head>
<body>
  <div class="calc">
    <div id="display" class="display">0</div>
    <div class="grid">
      <button class="clear" onclick="limpar()">C</button>
      <button class="op" onclick="apagar()">⌫</button>
      <button class="op" onclick="adicionar('/')">÷</button>
      <button class="op" onclick="adicionar('*')">×</button>

      <button onclick="adicionar('7')">7</button>
      <button onclick="adicionar('8')">8</button>
      <button onclick="adicionar('9')">9</button>
      <button class="op" onclick="adicionar('-')">−</button>

      <button onclick="adicionar('4')">4</button>
      <button onclick="adicionar('5')">5</button>
      <button onclick="adicionar('6')">6</button>
      <button class="op" onclick="adicionar('+')">+</button>

      <button onclick="adicionar('1')">1</button>
      <button onclick="adicionar('2')">2</button>
      <button onclick="adicionar('3')">3</button>
      <button onclick="adicionar('.')">.</button>

      <button onclick="adicionar('0')">0</button>
      <button onclick="adicionar('00')">00</button>
      <button class="eq" onclick="calcular()">=</button>
    </div>
  </div>

  <script>
    const display = document.getElementById("display");
    let expressao = "";

    function atualizar() {
      display.textContent = expressao || "0";
    }

    function adicionar(valor) {
      expressao += valor;
      atualizar();
    }

    function limpar() {
      expressao = "";
      atualizar();
    }

    function apagar() {
      expressao = expressao.slice(0, -1);
      atualizar();
    }

    function calcular() {
      if (!expressao) return;
      try {
        const resultado = Function('"use strict"; return (' + expressao + ')')();
        expressao = Number.isFinite(resultado) ? String(resultado) : "";
        display.textContent = expressao || "Erro";
      } catch {
        expressao = "";
        display.textContent = "Erro";
      }
    }
  </script>
</body>
</html>
