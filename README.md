<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>To-Do App - Module 02</title>
<style>
* { margin:0; padding:0; box-sizing:border-box; font-family:Arial; }
body { background:#f0f2f5; }
.header { background:#7c3aed; color:white; padding:20px; text-align:center; }
.header h1 { font-size:22px; }
.header p { font-size:13px; opacity:0.9; }
.nav { display:flex; background:white; }
.nav button { flex:1; padding:14px; border:none; background:white; font-weight:bold; cursor:pointer; }
.nav button.active { color:#7c3aed; border-bottom:3px solid #7c3aed; }
.screen { display:none; padding:16px; }
.screen.active { display:block; }
.card { background:white; padding:14px; border-radius:12px; margin-bottom:12px; display:flex; justify-content:space-between; align-items:center; box-shadow:0 2px 6px #ddd; }
.card.done span { text-decoration:line-through; color:grey; }
.cat { font-size:11px; background:#ede9fe; color:#7c3aed; padding:4px 8px; border-radius:20px; }
.btn { padding:6px 10px; border:none; border-radius:6px; cursor:pointer; }
.doneBtn { background:#22c55e; color:white; }
.delBtn { background:#ef4444; color:white; }
input, select { width:100%; padding:12px; margin-bottom:12px; border-radius:10px; border:1px solid #ddd; }
.addBtn { width:100%; padding:13px; background:#7c3aed; color:white; border:none; border-radius:10px; font-size:16px; }
.catCard { background:white; padding:20px; border-radius:12px; margin-bottom:12px; text-align:center; }
</style>
</head>
<body>

<div class="header">
  <h1>✅ My To-Do App</h1>
  <p>Module 02 - UI Development & Navigation</p>
</div>

<div class="nav">
  <button id="btnHome" class="active" onclick="showScreen('home')">Home</button>
  <button id="btnAdd" onclick="showScreen('add')">Add Task</button>
  <button id="btnCat" onclick="showScreen('cat')">Categories</button>
</div>

<!-- SCREEN 1: HOME -->
<div id="home" class="screen active">
  <div id="taskList"></div>
  <p id="emptyMsg" style="text-align:center; color:grey; margin-top:30px;">No tasks yet. Add a new task!</p>
</div>

<!-- SCREEN 2: ADD TASK -->
<div id="add" class="screen">
  <h3>Add New Task</h3><br>
  <input type="text" id="taskInput" placeholder="Enter your task...">
  <select id="catInput">
    <option value="Work">Work</option>
    <option value="Personal">Personal</option>
    <option value="Study">Study</option>
  </select>
  <button class="addBtn" onclick="addTask()">+ Add Task</button>
  <p id="errorMsg" style="color:red; text-align:center; margin-top:10px;"></p>
</div>

<!-- SCREEN 3: CATEGORIES -->
<div id="cat" class="screen">
  <div class="catCard"><h3>💼 Work</h3><p id="workCount">0 Tasks</p></div>
  <div class="catCard"><h3>🏠 Personal</h3><p id="personalCount">0 Tasks</p></div>
  <div class="catCard"><h3>📚 Study</h3><p id="studyCount">0 Tasks</p></div>
</div>

<script>
let tasks = [];

function showScreen(name){
  document.querySelectorAll('.screen').forEach(s=>s.classList.remove('active'));
  document.querySelectorAll('.nav button').forEach(b=>b.classList.remove('active'));
  document.getElementById(name).classList.add('active');
  if(name=='home') document.getElementById('btnHome').classList.add('active');
  if(name=='add') document.getElementById('btnAdd').classList.add('active');
  if(name=='cat') document.getElementById('btnCat').classList.add('active');
}

function addTask(){
  let task = document.getElementById('taskInput').value;
  let cat = document.getElementById('catInput').value;
  // VALIDATION
  if(task.trim() == ""){
    document.getElementById('errorMsg').innerText = "Please enter a task!";
    return;
  }
  document.getElementById('errorMsg').innerText = "";
  tasks.push({text:task, cat:cat, done:false});
  document.getElementById('taskInput').value = "";
  render();
  showScreen('home');
}

function render(){
  let list = document.getElementById('taskList');
  list.innerHTML = "";
  document.getElementById('emptyMsg').style.display = tasks.length==0 ? "block" : "none";
  tasks.forEach((t,i)=>{
    list.innerHTML += `<div class="card ${t.done?'done':''}">
      <div><span>${t.text}</span><br><span class="cat">${t.cat}</span></div>
      <div>
        <button class="btn doneBtn" onclick="toggleDone(${i})">✓</button>
        <button class="btn delBtn" onclick="deleteTask(${i})">X</button>
      </div>
    </div>`;
  });
  document.getElementById('workCount').innerText = tasks.filter(t=>t.cat=='Work').length + " Tasks";
  document.getElementById('personalCount').innerText = tasks.filter(t=>t.cat=='Personal').length + " Tasks";
  document.getElementById('studyCount').innerText = tasks.filter(t=>t.cat=='Study').length + " Tasks";
}

function toggleDone(i){ tasks[i].done = !tasks[i].done; render(); }
function deleteTask(i){ tasks.splice(i,1); render(); }
</script>
</body>
</html>