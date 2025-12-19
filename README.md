<!DOCTYPE html>
<html lang="ar">
<head>
  <meta charset="UTF-8">
  <title>تأملات فلسفية</title>

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Tahoma;
    }

    body {
      background: linear-gradient(135deg, #141e30, #243b55);
      color: #fff;
      min-height: 100vh;
    }

    header {
      text-align: center;
      padding: 40px;
      font-size: 30px;
      letter-spacing: 1px;
    }

    header span {
      font-size: 16px;
      display: block;
      margin-top: 10px;
      opacity: 0.8;
    }

    .container {
      width: 90%;
      max-width: 1000px;
      margin: auto;
    }

    .cards {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 25px;
    }

    .card {
      background: rgba(255,255,255,0.08);
      border-radius: 18px;
      overflow: hidden;
      transition: 0.4s;
    }

    .card:hover {
      transform: translateY(-10px);
      box-shadow: 0 15px 30px rgba(0,0,0,0.4);
    }

    .card img {
      width: 100%;
      height: 200px;
      object-fit: cover;
    }

    .content {
      padding: 20px;
      text-align: center;
    }

    .content h3 {
      margin-bottom: 10px;
      color: #fbc531;
    }

    .content p {
      font-size: 15px;
      line-height: 1.8;
      opacity: 0.9;
    }

    button {
      margin-top: 15px;
      padding: 10px 22px;
      border: none;
      border-radius: 25px;
      background: #fbc531;
      color: #000;
      font-size: 15px;
      cursor: pointer;
      transition: 0.3s;
    }

    button:hover {
      background: #00c6ff;
    }

    /* Modal */
    .modal {
      position: fixed;
      inset: 0;
      background: rgba(0,0,0,0.75);
      display: none;
      justify-content: center;
      align-items: center;
    }

    .modal-content {
      background: #fff;
      color: #000;
      padding: 35px;
      border-radius: 18px;
      text-align: center;
      width: 85%;
      max-width: 400px;
      animation: scaleUp 0.4s;
    }

    @keyframes scaleUp {
      from { transform: scale(0.6); }
      to { transform: scale(1); }
    }
  </style>
</head>

<body>

<header>
  🧠 تأملات فلسفية
  <span>فكّر… لأن التفكير حياة</span>
</header>

<div class="container">
  <div class="cards">

    <div class="card">
      <img src="https://picsum.photos/500/400?philo1">
      <div class="content">
        <h3>سقراط</h3>
        <p>الحياة غير المفحوصة لا تستحق أن تُعاش.</p>
        <button onclick="openModal('اعرف نفسك بنفسك.')">تأمل</button>
      </div>
    </div>

    <div class="card">
      <img src="https://picsum.photos/500/400?philo2">
      <div class="content">
        <h3>أفلاطون</h3>
        <p>الحكمة الحقيقية هي معرفة أنك لا تعرف شيئًا.</p>
        <button onclick="openModal('العقل نور.')">تأمل</button>
      </div>
    </div>

    <div class="card">
      <img src="https://picsum.photos/500/400?philo3">
      <div class="content">
        <h3>ديكارت</h3>
        <p>أنا أفكر، إذن أنا موجود.</p>
        <button onclick="openModal('التفكير دليل الوجود.')">تأمل</button>
      </div>
    </div>

  </div>
</div>

<!-- Modal -->
<div class="modal" id="modal">
  <div class="modal-content">
    <h2>💭 فكرة</h2>
    <p id="modalText"></p>
    <button onclick="closeModal()">إغلاق</button>
  </div>
</div>

<script>
  function openModal(text) {
    document.getElementById("modalText").innerText = text;
    document.getElementById("modal").style.display = "flex";
  }

  function closeModal() {
    document.getElementById("modal").style.display = "none";
  }
</script>

</body>
