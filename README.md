# calculator
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Calculator - Register</title>

  <style>

    *{
      margin:0;
      padding:0;
      box-sizing:border-box;
    }

    body{
      font-family:'Segoe UI',Tahoma,sans-serif;
      background:linear-gradient(135deg,#1e293b,#334155,#475569);
      min-height:100vh;
      display:flex;
      justify-content:center;
      align-items:center;
      padding:20px;
    }

    .container{
      background:#ffffff;
      width:100%;
      max-width:520px;
      padding:30px;
      border-radius:24px;
      box-shadow:0 15px 40px rgba(0,0,0,0.25);
    }

    h1{
      text-align:center;
      margin-bottom:20px;
      color:#334155;
      font-size:28px;
    }

    h1 span{
      color:#2563eb;
    }

    .tabs{
      display:flex;
      gap:10px;
      margin-bottom:20px;
    }

    .tabs button{
      flex:1;
      padding:12px;
      border:none;
      border-radius:12px;
      background:#e2e8f0;
      color:#475569;
      font-weight:bold;
      cursor:pointer;
      transition:0.3s;
    }

    .tabs button.active{
      background:#2563eb;
      color:white;
    }

    .section{
      display:none;
    }

    .section.active{
      display:block;
    }

    form{
      display:flex;
      flex-direction:column;
      gap:14px;
    }

    .form-group{
      display:flex;
      flex-direction:column;
      gap:5px;
    }

    .form-group label{
      font-size:14px;
      font-weight:bold;
      color:#334155;
    }

    .form-group input{
      padding:12px;
      border:2px solid #cbd5e1;
      border-radius:10px;
      font-size:15px;
      outline:none;
      transition:0.3s;
    }

    .form-group input:focus{
      border-color:#2563eb;
    }

    form button{
      padding:12px;
      border:none;
      border-radius:10px;
      background:#2563eb;
      color:white;
      font-size:16px;
      font-weight:bold;
      cursor:pointer;
      transition:0.3s;
    }

    form button:hover{
      background:#1d4ed8;
    }

    .form-footer{
      text-align:center;
      color:#64748b;
      font-size:14px;
    }

    .form-footer a{
      color:#2563eb;
      text-decoration:none;
      font-weight:bold;
    }

    .calc-display{
      margin-bottom:15px;
    }

    .calc-display input{
      width:100%;
      padding:20px;
      border:2px solid #cbd5e1;
      border-radius:14px;
      font-size:28px;
      text-align:right;
      background:#f8fafc;
      color:#1e293b;
      outline:none;
    }

    .buttons{
      display:grid;
      grid-template-columns:repeat(5,1fr);
      gap:10px;
    }

    .buttons button{
      padding:16px;
      border:none;
      border-radius:12px;
      font-size:20px;
      font-weight:bold;
      cursor:pointer;
      background:#e2e8f0;
      color:#1e293b;
      transition:0.2s;
    }

    .buttons button:hover{
      background:#0d72ec;
      color:white;
    }

    .buttons button:active{
      transform:scale(0.95);
    }

    .operator{
      background:#dbeafe !important;
      color:#2563eb !important;
    }

    .operator:hover{
      background:#2563eb !important;
      color:white !important;
    }

    .operator:active{
      background:#1d4ed8 !important;
      transform:scale(0.95);
    }

    .equals{
      background:#2563eb !important;
      color:white !important;
    }

    .clear{
      background:#fee2e2 !important;
      color:#dc2626 !important;
    }

    .span-2{
      grid-column:span 2;
    }

    .success-msg{
      display:none;
      text-align:center;
      padding:20px;
      border-radius:12px;
      background:#dcfce7;
      color:#166534;
      font-weight:bold;
    }

    .success-msg.show{
      display:block;
    }

    .success-msg span{
      display:block;
      font-size:40px;
      margin-bottom:10px;
    }

  </style>
</head>

<body>

  <div class="container">

    <h1>🧮 <span>Calculator</span></h1>

    <div class="tabs">
      <button class="active" data-tab="register">Register</button>
      <button data-tab="calculator">Calculator</button>
    </div>

    <div class="section active" id="registerSection">

      <form id="registerForm">

        <div class="form-group">
          <label>Username</label>
          <input type="text" id="name" placeholder="Enter your name" required>
        </div>

        <div class="form-group">
          <label>Email</label>
          <input type="email" id="email" placeholder="example@mail.com" required>
        </div>

        <div class="form-group">
          <label>Password</label>
          <input type="password" id="password" placeholder="••••••••" minlength="6" required>
        </div>

        <button type="submit">Register</button>

        <div class="form-footer">
          Already have an account?
          <a href="#">Login</a>
        </div>

      </form>

      <div class="success-msg" id="successMsg">
        <span>🎉</span>
        Registration Successful!
      </div>

    </div>


    <div class="section" id="calculatorSection">

      <div class="calc-display">
        <input type="text" id="display" value="0" readonly>
      </div>

      <div class="buttons">

        <button class="clear" data-action="clear">AC</button>
        <button class="operator" data-action="toggle-sign">±</button>
        <button class="operator" data-action="percent">%</button>
        <button class="operator" data-action="open-bracket">(</button>
        <button class="operator" data-action="close-bracket">)</button>

        <button data-action="7">7</button>
        <button data-action="8">8</button>
        <button data-action="9">9</button>
        <button class="operator" data-action="divide">÷</button>
        <button class="operator" data-action="multiply">×</button>

        <button data-action="4">4</button>
        <button data-action="5">5</button>
        <button data-action="6">6</button>
        <button class="operator" data-action="subtract">−</button>
        <button class="operator" data-action="add">+</button>

        <button data-action="1">1</button>
        <button data-action="2">2</button>
        <button data-action="3">3</button>
        <button data-action="decimal">.</button>
        <button class="equals" data-action="calculate">=</button>

        <button class="span-2" data-action="0">0</button>

      </div>

    </div>

  </div>

<script>

  const tabBtns = document.querySelectorAll('.tabs button');

  const sections = {
    register: document.getElementById('registerSection'),
    calculator: document.getElementById('calculatorSection')
  };

  tabBtns.forEach(btn => {

    btn.addEventListener('click', () => {

      tabBtns.forEach(b => b.classList.remove('active'));

      sections.register.classList.remove('active');
      sections.calculator.classList.remove('active');

      btn.classList.add('active');

      const tab = btn.dataset.tab;

      if(tab === 'register'){
        sections.register.classList.add('active');
      }else{
        sections.calculator.classList.add('active');
      }

    });

  });

  const registerForm = document.getElementById('registerForm');
  const successMsg = document.getElementById('successMsg');

  registerForm.addEventListener('submit', (e) => {

    e.preventDefault();

    const name = document.getElementById('name').value.trim();
    const email = document.getElementById('email').value.trim();
    const password = document.getElementById('password').value.trim();

    if(!name || !email || !password) return;

    if(password.length < 6) return;

    registerForm.style.display = 'none';
    successMsg.classList.add('show');

  });

  const display = document.getElementById('display');

  let currentInput = '0';

  function updateDisplay(){
    display.value = currentInput;
  }

  function appendNumber(num){

    if(currentInput === '0' && num !== '.'){
      currentInput = num;
    }else{
      currentInput += num;
    }

    updateDisplay();
  }

  function chooseOperation(op){

    if(op === 'add'){
      currentInput += '+';
    }

    else if(op === 'subtract'){
      currentInput += '-';
    }

    else if(op === 'multiply'){
      currentInput += '×';
    }

    else if(op === 'divide'){
      currentInput += '÷';
    }

    updateDisplay();
  }

  function calculate(){

    try{

      let expression = currentInput
        .replace(/×/g, '*')
        .replace(/÷/g, '/');

      let result = eval(expression);

      currentInput = String(result);

      updateDisplay();

    }catch{

      currentInput = 'Error';

      updateDisplay();
    }

  }

  function clearAll(){

    currentInput = '0';

    updateDisplay();
  }

  function toggleSign(){

    currentInput = String(parseFloat(currentInput) * -1);

    updateDisplay();
  }

  function percent(){

    currentInput = String(parseFloat(currentInput) / 100);

    updateDisplay();
  }

  document.querySelectorAll('.buttons button').forEach(btn => {

    btn.addEventListener('click', () => {

      const action = btn.dataset.action;

      if(!isNaN(action) || action === 'decimal'){

        appendNumber(action === 'decimal' ? '.' : action);

      }

      else if(['add','subtract','multiply','divide'].includes(action)){

        chooseOperation(action);

      }

      else if(action === 'open-bracket'){

        currentInput += '(';

        updateDisplay();

      }

      else if(action === 'close-bracket'){

        currentInput += ')';

        updateDisplay();

      }

      else if(action === 'calculate'){

        calculate();

      }

      else if(action === 'clear'){

        clearAll();

      }

      else if(action === 'toggle-sign'){

        toggleSign();

      }

      else if(action === 'percent'){

        percent();

      }

    });

  });

  updateDisplay();

</script>

</body>
</html>
