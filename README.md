<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">

  <link rel="icon" type="image/x-icon" href="logo.ico">
  <title>Cadastro de Colaboradores</title>

  <!-- Biblioteca para gerar QR Codes -->
  <script src="https://cdn.jsdelivr.net/npm/qrcode/build/qrcode.min.js"></script>

  <style>
  :root {
    --accent:#2196F3;
    --dark:#111;
  }

  *{box-sizing:border-box;margin:0;padding:0;}

  body{
    font-family:Inter, Arial, sans-serif;
    background: url('fundo.jpg') no-repeat center center fixed;
    background-size: cover;
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    color: var(--dark);
  }

  .container{
    max-width:500px;
    width: 100%;
    background: rgba(255,255,255,0.7);
    backdrop-filter: blur(8px);
    padding: 30px 24px;
    border-radius: 12px;
    box-shadow: 0 6px 25px rgba(0,0,0,0.2);
  }

  label{display:block;margin-top:10px;color:var(--dark);}
  input, select{
    width:100%;
    padding:10px;
    margin-top:6px;
    border-radius:6px;
    border:1px solid #ccc;
    font-size:15px;
    background: #fff;
  }

  button{
    width:100%;
    padding:10px;
    margin-top:12px;
    border-radius:8px;
    border:0;
    background: var(--accent);
    color:#fff;
    cursor:pointer;
    font-weight:bold;
  }
  button:hover{opacity:.95;}

  .msg{
    margin-top:12px;
    text-align:center;
    font-weight:600;
  }
  .msg.success{color:green;}
  .msg.err{color:#c62828;}

  #qrcodeContainer{
    text-align:center;
    margin-top:20px;
    display:none;
  }
  </style>
</head>
<body>

<div class="container">
  <form id="formCadastro">
    <label for="nome">Nome completo</label>
    <input id="nome" type="text" required>

    <label for="matricula">Matrícula (4–11 dígitos)</label>
    <input id="matricula" type="text" pattern="\d{4,11}" required placeholder="Somente números">

    <label for="cargo">Cargo</label>
    <input id="cargo" type="text" required>

    <label for="turno">Turno</label>
    <select id="turno" required>
      <option value="">Selecione</option>
      <option>Manhã</option>
      <option>Tarde</option>
      <option>Noite</option>
    </select>

    <label for="email">E-mail (obrigatório)</label>
    <input id="email" type="email" required placeholder="seu@exemplo.com">

    <button type="submit">Cadastrar</button>
    <p id="msg" class="msg" style="display:none"></p>
  </form>

  <!-- Área do QR Code -->
  <div id="qrcodeContainer">
    <h3>QR Code da Matrícula</h3>
    <canvas id="qrcodeCanvas"></canvas>
  </div>
</div>

<script type="module">
import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-app.js";
import { 
  getFirestore, collection, addDoc, query, where, getDocs, serverTimestamp 
} from "https://www.gstatic.com/firebasejs/10.12.0/firebase-firestore.js";

// Firebase Config
const firebaseConfig = {
  apiKey: "AIzaSyCiZXZ9vW-4L471ej9jWg_1MAStD44pTqo",
  authDomain: "ponto-qrcode-29f9d.firebaseapp.com",
  projectId: "ponto-qrcode-29f9d",
  storageBucket: "ponto-qrcode-29f9d.firebasestorage.app",
  messagingSenderId: "900058332385",
  appId: "1:900058332385:web:2ecdabb9b4027bc3748ba0"
};

const app = initializeApp(firebaseConfig);
const db = getFirestore(app);

const form = document.getElementById('formCadastro');
const msgEl = document.getElementById('msg');

form.addEventListener('submit', async (e)=>{
  e.preventDefault();
  msgEl.style.display='none';

  const nome = form.nome.value.trim();
  const matricula = form.matricula.value.trim();
  const cargo = form.cargo.value.trim();
  const turno = form.turno.value;
  const email = form.email.value.trim();

  if (!nome || !matricula || !cargo || !turno || !email) {
    showMsg('Preencha todos os campos.', true);
    return;
  }

  try {
    const colRef = collection(db, 'colaboradores');
    const q = query(colRef, where('matricula', '==', matricula));
    const q2 = query(colRef, where('email', '==', email));

    const [snapMat, snapEmail] = await Promise.all([getDocs(q), getDocs(q2)]);

    if (!snapMat.empty) return showMsg('❌ Matrícula já cadastrada.', true);
    if (!snapEmail.empty) return showMsg('❌ E-mail já cadastrado.', true);

    await addDoc(colRef, {
      nome, matricula, cargo, turno, email, criadoEm: serverTimestamp()
    });

    showMsg('✅ Cadastro realizado com sucesso!', false);
    form.reset();

    // 🔹 Gera o QR Code da matrícula
    const qrContainer = document.getElementById('qrcodeContainer');
    const qrCanvas = document.getElementById('qrcodeCanvas');
    qrContainer.style.display = 'block';

    QRCode.toCanvas(qrCanvas, matricula, { width: 180 }, (err)=>{
      if (err) console.error(err);
    });

  } catch (err) {
    console.error(err);
    showMsg('Erro ao cadastrar: ' + err.message, true);
  }
});

function showMsg(text, isError){
  msgEl.textContent = text;
  msgEl.className = isError ? 'msg err' : 'msg success';
  msgEl.style.display = 'block';
  setTimeout(()=> msgEl.style.display='none', 5000);
}
</script>

</body>
</html>
