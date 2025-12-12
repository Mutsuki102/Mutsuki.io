# Mutsuki.io
Quiz
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Okinawa Quiz — Step-by-Step</title>
<style>
  body {
    font-family: Arial, sans-serif;
    background: #f0f8ff;
    padding: 20px;
    color: #333;
  }
  h1 {
    text-align: center;
    margin-bottom: 20px;
    color: #2c3e50;
  }
  .question {
    display: none;
    margin: 20px 0;
    padding: 20px;
    background: #fff;
    border-radius: 10px;
    box-shadow: 0 2px 5px rgba(0,0,0,0.1);
  }
  .question.active { display: block; }
  .answers button {
    display: block;
    margin: 10px 0;
    padding: 10px;
    width: 100%;
    border: none;
    border-radius: 5px;
    background: #3498db;
    color: #fff;
    cursor: pointer;
    font-size: 16px;
  }
  .answers button:hover { background: #2980b9; }
  .result {
    margin-top: 10px;
    font-weight: bold;
  }
  #nextBtn, #restartBtn {
    display: none;
    margin-top: 15px;
    padding: 10px 20px;
    font-size: 16px;
    border: none;
    border-radius: 5px;
    color: white;
    cursor: pointer;
  }
  #nextBtn { background-color: #2ecc71; }
  #nextBtn:hover { background-color: #27ae60; }
  #restartBtn { background-color: #e67e22; }
  #restartBtn:hover { background-color: #d35400; }
  #score {
    text-align: center;
    margin-top: 30px;
    font-size: 20px;
    font-weight: bold;
  }
</style>
</head>
<body>

<h1>Okinawa Quiz</h1>
<div id="quiz-container"></div>
<button id="nextBtn" onclick="nextQuestion()">Next</button>
<button id="restartBtn" onclick="restartQuiz()">Restart Quiz</button>
<div id="score"></div>

<script>
const questions = [
  {q:"Which area shows Okinawa’s history from the past to today?",
   a:[{text:"General Exhibition — history displays", correct:true},
      {text:"Arts & Crafts Gallery", correct:false},
      {text:"Natural History Gallery", correct:false}],
   explanation:"The General Exhibition shows Okinawa's history from old times to today."},

  {q:"Which everyday object related to transport might you see on display?",
   a:[{text:"Vehicle licence plate", correct:true},
      {text:"Ancient sword", correct:false},
      {text:"Old coin", correct:false}],
   explanation:"Licence plates show changes in transport and society."},

  {q:"What traditional items show daily life in the Folklore Gallery?",
   a:[{text:"Tools, clothes, farming equipment, ritual items", correct:true},
      {text:"Modern electronics", correct:false},
      {text:"Sports gear", correct:false}],
   explanation:"Tools, clothes and ritual items show traditional life."},

  {q:"Which gallery shows traditional kilns and local pottery?",
   a:[{text:"Folklore Gallery — kilns and pottery", correct:true},
      {text:"Natural History Gallery", correct:false},
      {text:"History Gallery", correct:false}],
   explanation:"This gallery has pottery and kiln models."},

  {q:"What does the Natural History Gallery mainly show?",
   a:[{text:"Local plants, animals and rocks", correct:true},
      {text:"Historic weapons", correct:false},
      {text:"Modern art", correct:false}],
   explanation:"The gallery shows wildlife, plants and the land."},

  {q:"Which display shows Okinawa’s coral reefs and sea life?",
   a:[{text:"Coral reef and marine exhibits", correct:true},
      {text:"Traditional houses", correct:false},
      {text:"Old documents", correct:false}],
   explanation:"There are exhibits on coral reefs and marine life."},

  {q:"Which craft is shown in the Arts & Crafts Gallery?",
   a:[{text:"Ryukyuan textiles and weaving", correct:true},
      {text:"Pottery only", correct:false},
      {text:"Modern sculptures", correct:false}],
   explanation:"The gallery shows weaving and textiles from Okinawa."},

  {q:"Which gallery shows lacquerware and woodcrafts?",
   a:[{text:"Arts & Crafts Gallery — lacquerware and woodwork", correct:true},
      {text:"Natural History Gallery", correct:false},
      {text:"Archives Gallery", correct:false}],
   explanation:"Traditional woodcraft and lacquerware are displayed here."},

  {q:"Which items in the History Gallery show trade and seafaring?",
   a:[{text:"Maps, port models and trade-route displays", correct:true},
      {text:"Ancient instruments", correct:false},
      {text:"Modern paintings", correct:false}],
   explanation:"Maps and port models explain maritime trade."},

  {q:"Which gallery shows Okinawa’s modern history including war and recovery?",
   a:[{text:"History Gallery — war and recovery", correct:true},
      {text:"Archaeology Gallery", correct:false},
      {text:"Arts & Crafts Gallery", correct:false}],
   explanation:"This gallery shows wartime and post-war recovery."},

  {q:"What can researchers find in the Archives Gallery?",
   a:[{text:"Documents, photos and records", correct:true},
      {text:"Pottery", correct:false},
      {text:"Textiles", correct:false}],
   explanation:"Archives have documents, photos and official records."},

  {q:"Which items are shown in the Archaeology Gallery?",
   a:[{text:"Pottery, stone tools and excavation finds", correct:true},
      {text:"Modern paintings", correct:false},
      {text:"Clothing", correct:false}],
   explanation:"The gallery shows tools and pottery found in excavations."},

  {q:"What can visitors do in hands-on areas?",
   a:[{text:"Try workshops, crafts and touch exhibits", correct:true},
      {text:"Look at old maps", correct:false},
      {text:"Read historic books", correct:false}],
   explanation:"Visitors can try crafts and touch replicas."},

  {q:"Why show natural and social history together?",
   a:[{text:"It helps understand both land and people", correct:true},
      {text:"Just to fill space", correct:false},
      {text:"For decoration", correct:false}],
   explanation:"Showing both helps understand how land and humans shaped each other."},

  {q:"Which craft was used for Ryukyuan royal clothes?",
   a:[{text:"Bingata textiles", correct:true},
      {text:"Pottery", correct:false},
      {text:"Woodcraft", correct:false}],
   explanation:"Bingata is a traditional dyeing method for royal garments."},

  {q:"Which castle is known for Shuri-style architecture?",
   a:[{text:"Shuri Castle", correct:true},
      {text:"Nakijin Castle", correct:false},
      {text:"Katsuren Castle", correct:false}],
   explanation:"Shuri Castle has the famous Shuri-style architecture."},

  {q:"Which ocean surrounds Okinawa?",
   a:[{text:"East China Sea", correct:true},
      {text:"Sea of Japan", correct:false},
      {text:"Pacific Ocean", correct:false}],
   explanation:"Okinawa lies in the East China Sea."},

  {q:"What traditional music is Okinawa known for?",
   a:[{text:"Sanshin music", correct:true},
      {text:"Taiko drums", correct:false},
      {text:"Koto music", correct:false}],
   explanation:"Okinawan music uses the three-stringed Sanshin."},

  {q:"Which plant is used in Okinawan cooking?",
   a:[{text:"Goya (bitter melon)", correct:true},
      {text:"Bamboo shoots", correct:false},
      {text:"Lotus root", correct:false}],
   explanation:"Goya is commonly used in Okinawan dishes."},

  {q:"Which festival has dragon dances and parades in Okinawa?",
   a:[{text:"Naha Tug-of-War Festival", correct:true},
      {text:"Obon Festival", correct:false},
      {text:"Tanabata", correct:false}],
   explanation:"The Naha Tug-of-War Festival features parades and celebrations."}
];

let currentQ = 0;
let score = 0;

function shuffle(array) {
  for(let i=array.length-1;i>0;i--){
    const j = Math.floor(Math.random()*(i+1));
    [array[i], array[j]] = [array[j], array[i]];
  }
  return array;
}

function renderQuestion() {
  const container = document.getElementById('quiz-container');
  container.innerHTML = '';
  if(currentQ >= questions.length) return;

  const q = questions[currentQ];
  const card = document.createElement('div');
  card.className = 'question active';
  card.innerHTML = `<p>${currentQ+1}. ${q.q}</p><div class="answers"></div><div class="result"></div>`;
  
  const answersDiv = card.querySelector('.answers');
  const shuffledAnswers = shuffle([...q.a]);
  shuffledAnswers.forEach(ans => {
    const btn = document.createElement('button');
    btn.textContent = ans.text;
    btn.onclick = () => checkAnswer(btn, ans.correct, q.explanation);
    answersDiv.appendChild(btn);
  });
  
  container.appendChild(card);
  document.getElementById('nextBtn').style.display = 'none';
}

function checkAnswer(button, correct, explanation) {
  const resultDiv = button.parentElement.nextElementSibling;
  if(resultDiv.textContent !== "") return;

  if(correct) {
    resultDiv.textContent = "Correct!";
    resultDiv.style.color = "green";
    score++;
  } else {
    resultDiv.textContent = "Wrong! " + explanation;
    resultDiv.style.color = "red";
  }
  document.getElementById('nextBtn').style.display = "inline-block";
}

function nextQuestion() {
  currentQ++;
  if(currentQ >= questions.length) {
    document.getElementById('quiz-container').innerHTML = '';
    document.getElementById('nextBtn').style.display = 'none';
    document.getElementById('restartBtn').style.display = 'inline-block';
    document.getElementById('score').textContent = `Your final score: ${score} out of ${questions.length}`;
    return;
  }
  renderQuestion();
}

function restartQuiz() {
  currentQ = 0;
  score = 0;
  document.getElementById('score').textContent = '';
  document.getElementById('restartBtn').style.display = 'none';
  renderQuestion();
}

renderQuestion();
</script>

</body>
</html>
