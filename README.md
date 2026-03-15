<!DOCTYPE html>
<html lang="en">

<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Capybara Productivity World</title>

<script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

<style>

*{
box-sizing:border-box;
}

body{
margin:0;
font-family:Segoe UI;
background-image:url(""C:\Users\tadik\OneDrive\Desktop\capybara-productivity\To do list notebook_ To do list aesthetic. To do list ideas. Cute to do list ideas"");
background-size:cover;
background-position:center;
background-attachment:fixed;
}

.overlay{
background:rgba(255,255,255,0.9);
min-height:100vh;
padding-bottom:40px;
}

header{
text-align:center;
font-size:28px;
font-weight:bold;
padding:20px;
}

nav{
display:flex;
justify-content:center;
gap:10px;
flex-wrap:wrap;
}

nav button{
padding:10px 18px;
border:none;
border-radius:10px;
background:#333;
color:white;
cursor:pointer;
}

.card{
max-width:650px;
margin:auto;
background:white;
padding:20px;
border-radius:15px;
box-shadow:0 10px 20px rgba(0,0,0,0.2);
margin-top:20px;
}

input{
padding:10px;
border-radius:8px;
border:1px solid #ccc;
width:70%;
}

button.action{
padding:10px 15px;
background:#ffb347;
border:none;
border-radius:8px;
cursor:pointer;
font-weight:bold;
}

.task{
display:flex;
justify-content:space-between;
margin:10px 0;
}

.badge{
background:gold;
padding:5px 10px;
border-radius:8px;
margin:4px;
display:inline-block;
}

.capy{
font-size:70px;
text-align:center;
}

#welcomeScreen{
display:flex;
flex-direction:column;
align-items:center;
justify-content:center;
height:100vh;
text-align:center;
background:rgba(255,255,255,0.9);
}

footer{
text-align:center;
margin-top:30px;
font-weight:bold;
}

#app{
display:none;
}

</style>

</head>

<body>

<!-- Welcome Screen -->

<div id="welcomeScreen">

<h1>TADIKAMALLA WELCOMES YOU</h1>

<p>I wish you to complete all your tasks</p>

<p><b>ALL THE BEST CUTIE</b></p>

<div id="nameSection">

<input id="nameInput" placeholder="Enter your name">

<br><br>

<button class="action" onclick="saveName()">Start</button>

</div>

<h2 id="returnUser"></h2>

<br>

<button class="action" onclick="enterApp()">Enter App</button>

</div>


<!-- Main App -->

<div id="app" class="overlay">

<header id="greeting"></header>

<nav>

<button onclick="showPage('home')">Home</button>

<button onclick="showPage('tasks')">Tasks</button>

<button onclick="showPage('questions')">Cute Questions</button>

<button onclick="showPage('progress')">Progress</button>

</nav>


<!-- Home -->

<div id="home" class="card">

<h2>Welcome</h2>

<p>This is your productivity world 🌱</p>

<p>Complete tasks to make your capybara happy 🦫</p>

<p>Earn points and unlock achievements 🏆</p>

</div>


<!-- Tasks -->

<div id="tasks" class="card" style="display:none">

<h2>Your Tasks</h2>

<input id="taskInput" placeholder="New task">

<button class="action" onclick="addTask()">Add</button>

<div id="taskList"></div>

<h3>Capybara</h3>

<div class="capy" id="capyMood">😴</div>

<p>Happiness: <span id="happy">0</span>%</p>

<h3>Badges</h3>

<div id="badges"></div>

</div>


<!-- Questions -->

<div id="questions" class="card" style="display:none">

<h2>Cute Question</h2>

<p>How do you feel today?</p>

<button class="action" onclick="reward()">Happy</button>

<button class="action" onclick="reward()">Okay</button>

<button class="action" onclick="reward()">Tired</button>

<br><br>

<p>Or write your own:</p>

<input id="customAnswer">

<button class="action" onclick="reward()">Submit</button>

</div>


<!-- Progress -->

<div id="progress" class="card" style="display:none">

<h2>Productivity Chart</h2>

<canvas id="chart"></canvas>

</div>

<footer>

Designed by Tadikamalla

</footer>

</div>


<script>

let username=localStorage.getItem("username")

let tasks=JSON.parse(localStorage.getItem("tasks")||"[]")

let points=parseInt(localStorage.getItem("points")||0)



window.onload=function(){

document.getElementById("welcomeScreen").style.display="flex"

document.getElementById("app").style.display="none"

if(username){

document.getElementById("nameSection").style.display="none"

document.getElementById("returnUser").innerText="Welcome back "+username+"!"

}

}



function saveName(){

let name=document.getElementById("nameInput").value

if(name==="")return

localStorage.setItem("username",name)

username=name

enterApp()

}



function enterApp(){

document.getElementById("welcomeScreen").style.display="none"

document.getElementById("app").style.display="block"

document.getElementById("greeting").innerText="Hello "+username

renderTasks()

updateCapy()

renderChart()

}



function showPage(p){

document.getElementById("home").style.display="none"

document.getElementById("tasks").style.display="none"

document.getElementById("questions").style.display="none"

document.getElementById("progress").style.display="none"

document.getElementById(p).style.display="block"

}



function addTask(){

let text=document.getElementById("taskInput").value

if(text==="")return

tasks.push({text:text,done:false})

save()

renderTasks()

}



function completeTask(i){

tasks[i].done=true

points+=10

confetti()

save()

renderTasks()

updateCapy()

updateBadges()

}



function renderTasks(){

let list=document.getElementById("taskList")

list.innerHTML=""

tasks.forEach((t,i)=>{

let div=document.createElement("div")

div.className="task"

div.innerHTML=t.text+(t.done?" ✅":" <button onclick='completeTask("+i+")'>Done</button>")

list.appendChild(div)

})

document.getElementById("happy").innerText=Math.min(points,100)

}



function updateCapy(){

let mood="😴"

if(points>20)mood="🦫"

if(points>50)mood="😊"

if(points>80)mood="💃"

document.getElementById("capyMood").innerText=mood

}



function reward(){

points+=5

confetti()

save()

updateCapy()

}



function updateBadges(){

let b=document.getElementById("badges")

b.innerHTML=""

let completed=tasks.filter(t=>t.done).length

if(completed>=3)b.innerHTML+="<span class='badge'>Starter</span>"

if(completed>=10)b.innerHTML+="<span class='badge'>Focused</span>"

if(completed>=20)b.innerHTML+="<span class='badge'>Master</span>"

}



function renderChart(){

let ctx=document.getElementById("chart")

new Chart(ctx,{

type:"bar",

data:{

labels:["Tasks Completed"],

datasets:[{

data:[tasks.filter(t=>t.done).length]

}]

}

})

}



function save(){

localStorage.setItem("tasks",JSON.stringify(tasks))

localStorage.setItem("points",points)

}

</script>

</body>

</html>
