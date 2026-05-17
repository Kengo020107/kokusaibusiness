<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>国際ビジネス翻訳社</title>
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@400;600;700&display=swap" rel="stylesheet">

<style>
*{margin:0;padding:0;box-sizing:border-box}
body{
  font-family:'Noto Sans JP',sans-serif;
  background:#f8fafc;
  color:#1c1c1c;
  line-height:1.8;
}

/* ================= HEADER ================= */
header{
  position:fixed;
  top:0;
  width:100%;
  background:#ffffff;
  box-shadow:0 4px 20px rgba(0,0,0,0.05);
  z-index:1000;
}
.nav{
  display:flex;
  justify-content:space-between;
  align-items:center;
  padding:14px 8%;
}
.nav img{
  height:100px;
}
.nav ul{
  list-style:none;
  display:flex;
  gap:35px;
}
.nav a{
  text-decoration:none;
  color:#333;
  font-weight:600;
  transition:.3s;
}
.nav a:hover{
  color:#e10600;
}

/* ================= HERO ================= */
.hero{
  padding:190px 8% 160px;
  background:linear-gradient(135deg,#ffffff 0%,#eef2f7 100%);
  text-align:center;
}
.hero h1{
  font-size:48px;
  font-weight:700;
  margin-bottom:30px;
}
.hero p{
  font-size:20px;
  color:#555;
  margin-bottom:45px;
}
.btn{
  display:inline-block;
  padding:16px 42px;
  background:#e10600;
  color:#fff;
  text-decoration:none;
  border-radius:40px;
  font-weight:600;
  transition:.3s;
}
.btn:hover{
  background:#b80000;
  transform:translateY(-3px);
}

/* ================= SECTIONS ================= */
section{
  padding:150px 8%;
}
.section-title{
  font-size:34px;
  margin-bottom:70px;
  text-align:center;
  font-weight:700;
}

.cards, .pricing{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
  gap:60px;
}

.card, .plan{
  background:#ffffff;
  padding:60px 45px;
  border-radius:24px;
  box-shadow:0 25px 60px rgba(0,0,0,0.06);
  transition:.3s;
}
.card:hover, .plan:hover{
  transform:translateY(-8px);
  box-shadow:0 30px 60px rgba(225,6,0,0.12);
}

.card h3, .plan h3{
  margin-bottom:25px;
  font-size:22px;
  color:#e10600;
}
.card p, .plan ul li{
  color:#555;
}

.plan{
  text-align:center;
  position:relative;
}
.plan.featured{
  border:2px solid #e10600;
  transform:scale(1.05);
}
.badge{
  position:absolute;
  top:-18px;
  left:50%;
  transform:translateX(-50%);
  background:#e10600;
  color:#fff;
  padding:8px 22px;
  border-radius:30px;
  font-size:13px;
}
.plan .price{
  font-size:30px;
  margin:25px 0;
  font-weight:700;
  color:#e10600;
}
.plan ul{
  list-style:none;
  margin-bottom:35px;
}

/* ================= FLOW ================= */
.flow-step{
  margin-bottom:70px;
  text-align:center;
}
.flow-step h3{
  margin-bottom:15px;
  font-size:22px;
  color:#e10600;
}

/* ================= COMPANY ================= */
.company{
  max-width:700px;
  margin:0 auto;
  font-size:18px;
}
.company p{
  margin-bottom:18px;
}

/* ================= CTA ================= */
.cta{
  text-align:center;
  padding:150px 8%;
  background:#ffffff;
}
.cta h2{
  font-size:36px;
  margin-bottom:40px;
}

footer{
  text-align:center;
  padding:40px;
  font-size:13px;
  color:#777;
}

@media(max-width:900px){
  .nav ul{display:none}
  .hero h1{font-size:36px}
}
</style>
</head>

<body>

<header>
  <div class="nav">
    <img src="logo.PNG" alt="">
    <ul>
      <li><a href="#service">サービス</a></li>
      <li><a href="#pricing">料金プラン</a></li>
      <li><a href="#flow">導入の流れ</a></li>
      <li><a href="#company">会社概要</a></li>
      <li><a href="#contact">お問い合わせ</a></li>
    </ul>
  </div>
</header>

<!-- HERO -->
<section class="hero">
  <h1>
    言葉を変えるのではない。<br>
    市場に響く形へ変える。
  </h1>
  <p>
    売上と採用を加速させる、次世代の海外向けローカライズサービス。
  </p>

  <a href="https://docs.google.com/forms/d/e/1FAIpQLSdlufWkgNPSx8T_Bp51PmmtUAtzvFpWJA0oeaTFrPafQorZsw/viewform?usp=header"
     class="btn"
     target="_blank"
     rel="noopener">
     今すぐ問い合わせる
  </a>
</section>

<!-- SERVICE -->
<section id="service">
  <h2 class="section-title">サービス</h2>
  <div class="cards">
    <div class="card">
      <h3>グローバル採用・進出支援</h3>
      <p>求人票・契約書・IR資料などを成果に直結する形へ再構築します。</p>
    </div>
    <div class="card">
      <h3>観光・インバウンド最適化</h3>
      <p>メニュー・販促物・Webサイトを購買に繋がる表現へ再設計します。</p>
    </div>
  </div>
</section>

<!-- PRICING -->
<section id="pricing">
  <h2 class="section-title">料金プラン</h2>
  <div class="pricing">
    <div class="plan">
      <h3>スタンダード</h3>
      <div class="price">¥100,000〜</div>
      <ul>
        <li>翻訳＋ローカライズ</li>
        <li>ネイティブチェック</li>
      </ul>
    </div>

    <div class="plan featured">
      <div class="badge">最も選ばれています</div>
      <h3>ビジネス強化</h3>
      <div class="price">¥180,000〜</div>
      <ul>
        <li>成果重視ローカライズ</li>
        <li>構成再設計</li>
        <li>プレゼン原稿作成</li>
      </ul>
    </div>

    <div class="plan">
      <h3>戦略パッケージ</h3>
      <div class="price">¥300,000〜</div>
      <ul>
        <li>IR・採用・販促統合支援</li>
        <li>競合比較資料作成</li>
        <li>ストーリー再構築</li>
      </ul>
    </div>
  </div>
</section>

<!-- FLOW -->
<section id="flow">
  <h2 class="section-title">導入の流れ</h2>

  <div class="flow-step">
    <h3>STEP 1：無料相談</h3>
    <p>現状課題と目的をヒアリングします。</p>
  </div>

  <div class="flow-step">
    <h3>STEP 2：戦略設計</h3>
    <p>ターゲット市場に合わせた構成を再設計します。</p>
  </div>

  <div class="flow-step">
    <h3>STEP 3：制作・実装</h3>
    <p>成果につながるローカライズを実行します。</p>
  </div>
</section>

<!-- COMPANY -->
<section id="company">
  <h2 class="section-title">会社概要</h2>
  <div class="company">
    <p><strong>会社名：</strong>合同会社 国剤ビジネス翻訳社</p>
    <p><strong>設立日：</strong>2022年05月17日</p>
    <p><strong>住所：</strong>大阪府大阪市中央区肥後町3丁目６</p>
    <p><strong>代表名：</strong>岡崎 軒閨</p>
  </div>
</section>

<!-- CTA -->
<section class="cta" id="contact">
  <h2>海外展開を、本気で成功させませんか？</h2>

  <a href="https://docs.google.com/forms/d/e/1FAIpQLSdlufWkgNPSx8T_Bp51PmmtUAtzvFpWJA0oeaTFrPafQorZsw/viewform?usp=header"
     class="btn"
     target="_blank"
     rel="noopener">
     今すぐ問い合わせる
  </a>
</section>

<footer>
© 2026 合同会社 国剤ビジネス翻訳社 All Rights Reserved.
</footer>

</body>
</html>
