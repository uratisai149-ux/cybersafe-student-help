# cybersafe-student-help
Cyber Safety and Student Help

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#10264a">
<meta name="description" content="SmartHelp India - Free education, cyber safety, career guidance and useful tools for everyone.">
<title>SmartHelp India - Your Helpful World</title>

<style>
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{
 margin:0;
 font-family:Arial,sans-serif;
 background:#f3f6fb;
 color:#172b46;
 line-height:1.6
}
header{
 background:#10264a;
 color:white;
 padding:17px 5%;
 display:flex;
 justify-content:space-between;
 align-items:center;
 flex-wrap:wrap;
 gap:10px
}
.logo{font-size:23px;font-weight:bold}
.logo span{color:#35d4df}
button,input{font:inherit}
button{cursor:pointer}
.lang{
 background:#20b8c9;color:#10264a;
 border:0;border-radius:8px;padding:10px 15px;
 font-weight:bold
}
nav{
 background:#19385e;
 padding:13px 5%;
 display:flex;gap:20px;flex-wrap:wrap
}
nav a{color:white;text-decoration:none;font-size:14px}
.hero{
 background:linear-gradient(130deg,#10264a,#1769aa,#087f9e);
 color:white;text-align:center;padding:55px 15px
}
.hero h1{font-size:clamp(30px,6vw,46px);margin:0}
.hero p{max-width:650px;margin:12px auto}
.search{
 max-width:680px;margin:25px auto;
 display:flex;background:white;padding:7px;
 border-radius:12px;gap:5px
}
.search input{
 flex:1;min-width:0;border:0;outline:0;
 padding:12px;color:#172b46
}
.search button{
 background:#087eaa;color:white;border:0;
 border-radius:8px;padding:10px 18px
}
.popular{font-size:13px}
.popular button{
 background:transparent;color:white;
 border:1px solid #ffffff99;
 border-radius:20px;padding:5px 10px;margin:4px
}
main{max-width:1100px;margin:auto;padding:30px 17px}
.heading{text-align:center;margin-bottom:20px}
.heading p{color:#68788c}
.filters{
 display:flex;gap:8px;flex-wrap:wrap;
 justify-content:center;margin-bottom:23px
}
.filter{
 background:white;border:1px solid #d8e1ed;
 padding:9px 14px;border-radius:22px
}
.filter.active{background:#10264a;color:white}
.grid{
 display:grid;
 grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
 gap:16px
}
.card{
 background:white;padding:20px;
 border:1px solid #e2e9f2;
 border-radius:13px;
 box-shadow:0 3px 12px #10264a0c
}
.card .emoji{font-size:30px}
.card h3{color:#1769aa;margin:8px 0}
.card p{font-size:14px;color:#68788c}
.card a{
 color:#087eaa;text-decoration:none;font-weight:bold
}
.card a:hover{text-decoration:underline}
.empty{
 display:none;text-align:center;
 padding:25px;background:white;border-radius:12px
}
.panel{
 margin-top:35px;padding:24px;
 background:#e0f2fe;border-radius:13px
}
.panel h2{margin-top:0}
.calculator{
 background:white;padding:20px;
 border-radius:12px;margin-top:18px
}
.calculator input{
 width:100%;padding:12px;margin:7px 0;
 border:1px solid #ccd6e4;border-radius:8px
}
.calculator button{
 background:#1769aa;color:white;
 border:0;border-radius:8px;padding:10px 17px
}
#calcResult{font-weight:bold;margin-top:12px}
footer{
 background:#10264a;color:white;
 text-align:center;padding:30px 15px;margin-top:35px
}
footer a{color:#50d6e2}
footer p{font-size:14px}
.hidden{display:none!important}
@media(max-width:500px){
 header{padding:14px}
 nav{gap:13px;padding:12px}
 .hero{padding:42px 12px}
 .search button{padding:9px}
}
</style>
</head>

<body>

<header>
 <div class="logo">🌐 SmartHelp <span>India</span></div>
 <button class="lang" onclick="toggleLanguage()" id="langBtn">
  తెలుగు
 </button>
</header>

<nav>
 <a href="#home" data-en="Home" data-te="హోమ్">Home</a>
 <a href="#resources" data-en="Resources" data-te="వనరులు">Resources</a>
 <a href="#tools" data-en="Free Tools" data-te="ఉచిత టూల్స్">Free Tools</a>
 <a href="#about" data-en="About" data-te="మా గురించి">About</a>
 <a href="#contact" data-en="Contact" data-te="సంప్రదించండి">Contact</a>
</nav>

<section class="hero" id="home">
 <h1 data-en="How Can We Help You?"
 data-te="మేము మీకు ఎలా సహాయం చేయగలం?">
 How Can We Help You?
 </h1>

 <p data-en="Learn new skills, find helpful information and discover useful resources in one place."
 data-te="కొత్త నైపుణ్యాలను నేర్చుకోండి. ఉపయోగకరమైన సమాచారాన్ని ఒకే చోట కనుగొనండి.">
 Learn new skills, find helpful information and discover useful resources in one place.
 </p>

 <div class="search">
  <input id="searchInput" type="search"
  placeholder="Search education, jobs, cyber safety..."
  oninput="searchCards()">
  <button onclick="searchCards()" data-en="Search"
  data-te="వెతకండి">Search</button>
 </div>

 <div class="popular">
  <span data-en="Popular:" data-te="ప్రసిద్ధమైనవి:">Popular:</span>
  <button onclick="quickSearch('Maths')">Maths</button>
  <button onclick="quickSearch('Cyber')">Cyber</button>
  <button onclick="quickSearch('Jobs')">Jobs</button>
  <button onclick="quickSearch('Calculator')">Calculator</button>
 </div>
</section>

<main>

<section id="resources">
 <div class="heading">
  <h2 data-en="Explore Helpful Resources"
  data-te="ఉపయోగకరమైన వనరులను అన్వేషించండి">
  Explore Helpful Resources</h2>
  <p data-en="Choose a category and start learning."
  data-te="ఒక విభాగాన్ని ఎంచుకుని నేర్చుకోవడం ప్రారంభించండి.">
  Choose a category and start learning.</p>
 </div>

 <div class="filters">
  <button class="filter active" onclick="filterCategory('all',this)">All</button>
  <button class="filter" onclick="filterCategory('education',this)">Education</button>
  <button class="filter" onclick="filterCategory('cyber',this)">Cyber Safety</button>
  <button class="filter" onclick="filterCategory('career',this)">Careers</button>
  <button class="filter" onclick="filterCategory('tools',this)">Tools</button>
  <button class="filter" onclick="filterCategory('government',this)">Government</button>
  <button class="filter" onclick="filterCategory('health',this)">Health</button>
  <button class="filter" onclick="filterCategory('technology',this)">Technology</button>
 </div>

 <div class="grid" id="resourceGrid">

  <article class="card" data-category="education">
   <div class="emoji">📚</div>
   <h3>Education & Learning</h3>
   <p>Learn school subjects, mathematics, science and more.</p>
   <a href="https://www.khanacademy.org/" target="_blank" rel="noopener">Explore learning →</a>
  </article>

  <article class="card" data-category="education">
   <div class="emoji">📐</div>
   <h3>Mathematics</h3>
   <p>Practice mathematics and understand difficult concepts.</p>
   <a href="https://www.khanacademy.org/math" target="_blank" rel="noopener">Learn Maths →</a>
  </article>

  <article class="card" data-category="education">
   <div class="emoji">⚡</div>
   <h3>Physics</h3>
   <p>Learn physics concepts with educational lessons.</p>
   <a href="https://www.khanacademy.org/science/physics" target="_blank" rel="noopener">Learn Physics →</a>
  </article>

  <article class="card" data-category="cyber">
   <div class="emoji">🛡️</div>
   <h3>Cyber Safety</h3>
   <p>Learn how to protect yourself from online threats.</p>
   <a href="https://www.cisa.gov/secure-our-world" target="_blank" rel="noopener">Learn safety →</a>
  </article>

  <article class="card" data-category="cyber">
   <div class="emoji">🎣</div>
   <h3>Scam & Phishing Awareness</h3>
   <p>Understand suspicious messages, fake links and scams.</p>
   <a href="https://cybercrime.gov.in/" target="_blank" rel="noopener">India cybercrime portal →</a>
  </article>

  <article class="card" data-category="career">
   <div class="emoji">💼</div>
   <h3>Jobs & Careers</h3>
   <p>Explore career guidance and job preparation resources.</p>
   <a href="https://www.linkedin.com/jobs/" target="_blank" rel="noopener">Explore jobs →</a>
  </article>

  <article class="card" data-category="career">
   <div class="emoji">📝</div>
   <h3>Resume Preparation</h3>
   <p>Learn how to prepare a professional resume.</p>
   <a href="https://www.canva.com/resumes/" target="_blank" rel="noopener">Resume resources →</a>
  </article>

  <article class="card" data-category="tools">
   <div class="emoji">🧮</div>
   <h3>Percentage Calculator</h3>
   <p>Calculate percentages quickly with our free tool.</p>
   <button class="filter" onclick="document.getElementById('tools').scrollIntoView()">Open calculator ↓</button>
  </article>

  <article class="card" data-category="tools">
   <div class="emoji">🔤</div>
   <h3>Text Counter</h3>
   <p>Count the words and characters in your text.</p>
   <a href="#tools">Open text tools ↓</a>
  </article>

  <article class="card" data-category="government">
   <div class="emoji">🏛️</div>
   <h3>Government Services - India</h3>
   <p>Find official Indian government services and information.</p>
   <a href="https://www.india.gov.in/" target="_blank" rel="noopener">Official portal →</a>
  </article>

  <article class="card" data-category="government">
   <div class="emoji">🎓</div>
   <h3>Scholarships - India</h3>
   <p>Find information about Indian student scholarships.</p>
   <a href="https://scholarships.gov.in/" target="_blank" rel="noopener">Scholarship portal →</a>
  </article>

  <article class="card" data-category="health">
   <div class="emoji">❤️</div>
   <h3>Health Information</h3>
   <p>Read reliable general health information and guidance.</p>
   <a href="https://www.who.int/health-topics" target="_blank" rel="noopener">WHO health topics →</a>
  </article>

  <article class="card" data-category="technology">
   <div class="emoji">💻</div>
   <h3>Programming</h3>
   <p>Start learning HTML, CSS, C and other technologies.</p>
   <a href="https://www.w3schools.com/" target="_blank" rel="noopener">Learn programming →</a>
  </article>

  <article class="card" data-category="technology">
   <div class="emoji">🌐</div>
   <h3>Web Development</h3>
   <p>Learn to build websites from the beginning.</p>
   <a href="https://developer.mozilla.org/" target="_blank" rel="noopener">Developer learning →</a>
  </article>

  <article class="card" data-category="technology">
   <div class="emoji">🐧</div>
   <h3>Computer & Linux Basics</h3>
   <p>Understand computers, operating systems and Linux.</p>
   <a href="https://ubuntu.com/tutorials" target="_blank" rel="noopener">Linux tutorials →</a>
  </article>

 </div>

 <div class="empty" id="noResults">
  No matching resources found. Try another search.
 </div>
</section>

<section class="panel" id="tools">
 <h2>🧮 Free Percentage Calculator</h2>
 <p>Enter your value and total marks.</p>
 <div class="calculator">
  <input id="obtained" type="number" placeholder="Obtained marks">
  <input id="total" type="number" placeholder="Total marks">
  <button onclick="calculate()">Calculate</button>
  <div id="calcResult" aria-live="polite"></div>
 </div>

 <h2 style="margin-top:30px">🔤 Free Word Counter</h2>
 <p>Type or paste your text below.</p>
 <div class="calculator">
  <textarea id="textInput" rows="5"
  placeholder="Enter your text here..."
  style="width:100%;padding:12px;border:1px solid #ccd6e4;border-radius:8px"
  oninput="countText()"></textarea>
  <div id="wordResult">Words: 0 | Characters: 0</div>
 </div>
</section>

<section class="panel" id="about">
 <h2>About SmartHelp India</h2>
 <p>SmartHelp India is an educational information platform designed to help people find useful learning resources, digital safety information, career guidance and free online tools.</p>
 <p>We aim to provide information in English and Telugu and gradually expand to serve visitors around the world.</p>
 <p><strong>Our mission:</strong> Learn. Discover. Stay Safe. Grow.</p>
</section>

<section class="panel" id="contact">
 <h2>Contact & Feedback</h2>
 <p>Have a suggestion or found incorrect information? We welcome feedback.</p>
 <p>Contact: <a href="mailto:YOUR_EMAIL@example.com">YOUR_EMAIL@example.com</a></p>
 <p>Replace this placeholder with a real project contact email before publishing.</p>
</section>

</main>

<footer>
 <h2>🌐 SmartHelp India</h2>
 <p>Useful Information for Everyone.</p>
 <p>English + తెలుగు</p>
 <p>© 2026 SmartHelp India</p>
 <p><a href="#home">Back to top ↑</a></p>
</footer>

<script>
let currentLanguage = "en";
let currentCategory = "all";

function toggleLanguage(){
 currentLanguage = currentLanguage === "en" ? "te" : "en";

 document.querySelectorAll("[data-en]").forEach(element=>{
  element.textContent = element.dataset[currentLanguage];
 });

 document.getElementById("langBtn").textContent =
  currentLanguage === "en" ? "తెలుగు" : "English";

 document.getElementById("searchInput").placeholder =
  currentLanguage === "en"
  ? "Search education, jobs, cyber safety..."
  : "విద్య, ఉద్యోగాలు, సైబర్ భద్రత వెతకండి...";
}

function filterCategory(category,button){
 currentCategory = category;

 document.querySelectorAll(".filter").forEach(item=>{
  if(item.dataset.category){
   item.classList.remove("active");
  }
 });

 button.classList.add("active");
 searchCards();
}

function searchCards(){
 const query = document.getElementById("searchInput")
  .value.toLowerCase().trim();

 let visible = 0;

 document.querySelectorAll("#resourceGrid .card").forEach(card=>{
  const category = card.dataset.category;
  const matchesCategory =
   currentCategory === "all" || category === currentCategory;

  const matchesText = card.textContent.toLowerCase()
   .includes(query);

  const show = matchesCategory && matchesText;
  card.classList.toggle("hidden",!show);

  if(show) visible++;
 });

 document.getElementById("noResults").style.display =
  visible ? "none" : "block";
}

function quickSearch(value){
 document.getElementById("searchInput").value = value;
 currentCategory = "all";
 document.querySelectorAll(".filter").forEach(item=>
  item.classList.remove("active"));
 document.querySelector('.filter[data-category="all"]')
  .classList.add("active");
 searchCards();
 document.getElementById("resources").scrollIntoView();
}

function calculate(){
 const obtained = Number(document.getElementById("obtained").value);
 const total = Number(document.getElementById("total").value);
 const result = document.getElementById("calcResult");

 if(!Number.isFinite(obtained) || !Number.isFinite(total) ||
    total <= 0 || obtained < 0 || obtained > total){
  result.textContent = "Enter valid marks. Obtained marks cannot exceed total marks.";
  return;
 }

 result.textContent =
  "Percentage: " + ((obtained/total)*100).toFixed(2) + "%";
}

function countText(){
 const value = document.getElementById("textInput").value;
 const words = value.trim() ? value.trim().split(/\s+/).length : 0;
 document.getElementById("wordResult").textContent =
  "Words: " + words + " | Characters: " + value.length;
}
</script>

</body>
</html>
