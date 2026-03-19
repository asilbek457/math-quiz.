# math-quiz.
<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Random Savolli Matematika Testi</title>
<style>
body {
    font-family: Arial, sans-serif;
    background-color: #121212;
    color: #ffffff;
    display: flex;
    justify-content: center;
    padding: 20px;
    min-height: 100vh;
}
.container {
    background-color: #1e1e1e;
    padding: 25px;
    border-radius: 15px;
    box-shadow: 0 10px 25px rgba(0,0,0,0.7);
    width: 100%;
    max-width: 500px;
}
h1 {
    text-align: center;
    margin-bottom: 15px;
}
.progress-container {
    width: 100%;
    background-color: #333;
    border-radius: 10px;
    margin-bottom: 20px;
    height: 15px;
    overflow: hidden;
}
.progress-bar {
    height: 100%;
    width: 0%;
    background-color: #4CAF50;
    border-radius: 10px;
    transition: width 0.4s ease;
}
.question {
    margin-bottom: 20px;
    display: none;
    opacity: 0;
    transition: opacity 0.5s;
}
.question.active {
    display: block;
    opacity: 1;
}
label {
    display: block;
    margin-bottom: 5px;
    padding: 5px 10px;
    border-radius: 8px;
    cursor: pointer;
    transition: 0.2s;
}
label:hover {
    background-color: #333333;
}
input[type="radio"] {
    margin-right: 10px;
}
.correct {
    background-color: #4CAF50;
    color: #ffffff;
}
.wrong {
    background-color: #f44336;
    color: #ffffff;
}
.unanswered {
    border: 2px solid #f44336;
    padding: 3px 7px;
    border-radius: 8px;
}
button {
    display: block;
    width: 100%;
    padding: 12px;
    margin-top: 15px;
    font-size: 16px;
    font-weight: bold;
    color: #ffffff;
    background-color: #4CAF50;
    border: none;
    border-radius: 8px;
    cursor: pointer;
}
button:hover {
    background-color: #45a049;
}
#result {
    margin-top: 20px;
    text-align: center;
    font-weight: bold;
    font-size: 18px;
}
</style>
</head>
<body>
<div class="container">
<h1>Random Savolli Matematika Testi</h1>

<div class="progress-container">
    <div class="progress-bar" id="progressBar"></div>
</div>

<form id="quizForm"></form>
<div id="result"></div>
<button id="restartBtn" style="display:none;">Testni Qayta Boshlash</button>
</div>

<script>
const quizData = [
    {q: "1. 5 + 3 = ?", a:["6","8","9","7"], correct:"8"},
    {q: "2. 12 - 4 = ?", a:["6","7","8","9"], correct:"8"},
    {q: "3. 3 × 3 = ?", a:["6","9","12","8"], correct:"9"},
    {q: "4. 16 ÷ 4 = ?", a:["2","4","8","6"], correct:"4"},
    {q: "5. 7 + 2 = ?", a:["8","9","10","7"], correct:"9"},
    {q: "6. 10 - 7 = ?", a:["2","3","4","5"], correct:"3"},
    {q: "7. 2 × 6 = ?", a:["10","12","14","8"], correct:"12"},
    {q: "8. 18 ÷ 3 = ?", a:["5","6","7","8"], correct:"6"},
    {q: "9. 9 + 6 = ?", a:["14","15","16","13"], correct:"15"},
    {q: "10. 20 - 5 = ?", a:["14","15","16","18"], correct:"15"}
];

const quizForm = document.getElementById("quizForm");
const progressBar = document.getElementById("progressBar");
const result = document.getElementById("result");
const restartBtn = document.getElementById("restartBtn");

let current = 0;
let correctCount = 0;
let wrongCount = 0;

function shuffleArray(arr){
    for(let i = arr.length - 1; i > 0; i--){
        const j = Math.floor(Math.random()*(i+1));
        [arr[i], arr[j]] = [arr[j], arr[i]];
    }
}

function loadQuiz(){
    quizForm.innerHTML = "";
    result.textContent = "";
    restartBtn.style.display = "none";
    current = 0;
    correctCount = 0;
    wrongCount = 0;
    progressBar.style.width = "0%";

    let data = [...quizData];
    shuffleArray(data);

    data.forEach((item, idx)=>{
        const div = document.createElement("div");
        div.classList.add("question");
        if(idx===0) div.classList.add("active");
        div.dataset.answer = item.correct;
        div.innerHTML = `<p>${item.q}</p>` +
            item.a.map(opt=>`<label><input type="radio" name="q${idx}"> ${opt}</label>`).join("");
        quizForm.appendChild(div);

        const radios = div.querySelectorAll("input[type=radio]");
        radios.forEach((radio,labelIdx)=>{
            radio.value = item.a[labelIdx];
            radio.addEventListener("change", ()=>{
                div.querySelectorAll("label").forEach(l=>l.classList.remove("correct","wrong","unanswered"));
                if(radio.value === div.dataset.answer){
                    correctCount++;
                    radio.parentElement.classList.add("correct");
                } else {
                    wrongCount++;
                    radio.parentElement.classList.add("wrong");
                }
                setTimeout(()=>{
                    div.classList.remove("active");
                    current++;
                    progressBar.style.width = ((current)/data.length*100)+"%";
                    if(current < data.length){
                        quizForm.children[current].classList.add("active");
                    } else {
                        progressBar.style.width = "100%";
                        result.textContent = `Siz ${correctCount} ta savolni to‘g‘ri, ${wrongCount} ta savolni noto‘g‘ri javob berdingiz. Foiz: ${Math.round(correctCount/data.length*100)}%`;
                        restartBtn.style.display = "block";
                    }
                },400);
            });
        });
    });
}

restartBtn.addEventListener("click", loadQuiz);

loadQuiz();
</script>
</body>
</html>
