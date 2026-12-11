
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#172554">
<title>My Study Tracker</title>

<style>
*{box-sizing:border-box;margin:0;padding:0}

body{
 font-family:Arial,sans-serif;
 background:#f3f5fb;
 color:#1e293b;
 padding-bottom:85px;
}

header{
 background:linear-gradient(135deg,#172554,#3b60aa);
 color:white;
 padding:25px 18px;
 border-radius:0 0 24px 24px;
}

header h1{font-size:25px;margin-bottom:8px}
header p{font-size:13px;color:#dbeafe}
#today{font-size:12px;margin-top:14px;color:#dbeafe}

main{padding:16px;max-width:650px;margin:auto}

.section{display:none}
.section.active{display:block}

h2{font-size:20px;margin:15px 0}

.grid{
 display:grid;
 grid-template-columns:1fr 1fr;
 gap:12px;
}

.card{
 background:white;
 padding:17px;
 border-radius:15px;
 box-shadow:0 3px 12px #00000008;
 margin-bottom:13px;
}

.card h3{font-size:12px;color:#64748b;margin-bottom:12px}
.number{font-size:25px;font-weight:bold;color:#3458a5}

input,select,textarea{
 width:100%;
 padding:14px;
 margin:7px 0 14px;
 border:1px solid #dce2ed;
 border-radius:10px;
 background:white;
 font-size:16px;
 color:#1e293b;
}

textarea{min-height:95px;resize:vertical}
label{font-size:13px;font-weight:bold}

button{
 padding:13px 16px;
 border:0;
 border-radius:10px;
 background:#3458a5;
 color:white;
 font-size:14px;
 font-weight:bold;
 cursor:pointer;
}

button:active{transform:scale(.98)}
.full{width:100%}
.green{background:#168653}
.red{background:#dc4545}
.gray{background:#64748b}

.timer{
 font-size:40px;
 font-weight:bold;
 text-align:center;
 color:#3458a5;
 padding:20px 0;
}

.progress{
 height:11px;
 background:#e5eaf2;
 border-radius:20px;
 overflow:hidden;
 margin-top:12px;
}

.bar{
 height:100%;
 background:#3b65c4;
 width:0%;
}

.bottom-nav{
 position:fixed;
 bottom:0;
 left:0;
 right:0;
 display:grid;
 grid-template-columns:repeat(4,1fr);
 background:white;
 box-shadow:0 -3px 15px #00000012;
 padding:9px 3px calc(9px + env(safe-area-inset-bottom));
 z-index:10;
}

.bottom-nav button{
 background:transparent;
 color:#64748b;
 padding:8px 2px;
 font-size:11px;
 border-radius:9px;
}

.bottom-nav button.active{
 color:#3458a5;
 background:#edf2ff;
}

.bottom-nav span{
 display:block;
 font-size:20px;
 margin-bottom:4px;
}

.task{
 display:flex;
 align-items:center;
 gap:10px;
 border-bottom:1px solid #eee;
 padding:13px 0;
}

.task input{width:20px;margin:0}
.done{text-decoration:line-through;color:#999}

.history-item{
 border:1px solid #e8edf5;
 border-radius:12px;
 padding:13px;
 margin-bottom:10px;
 font-size:13px;
 line-height:1.8;
}

.history-item button{padding:8px 12px}

table{border-collapse:collapse;width:100%;font-size:12px}
td,th{padding:10px;border-bottom:1px solid #eee;text-align:left}
.table-wrap{overflow-x:auto}

.small{font-size:12px;color:#64748b;margin-top:8px}

@media(min-width:700px){
 header{border-radius:0 0 24px 24px}
 main{padding-top:25px}
}
</style>
</head>

<body>

<header>
 <h1>📚 My Study Tracker</h1>
 <p>Study with discipline. Track your progress.</p>
 <div id="today"></div>
</header>

<main>

<!-- DASHBOARD -->
<div class="section active" id="dashboard">

 <h2>📊 Dashboard</h2>

 <div class="grid">
  <div class="card">
   <h3>TOTAL STUDY</h3>
   <div class="number" id="total">0h 0m</div>
  </div>
  <div class="card">
   <h3>TODAY'S STUDY</h3>
   <div class="number" id="todayHours">0h 0m</div>
  </div>
  <div class="card">
   <h3>SESSIONS</h3>
   <div class="number" id="sessions">0</div>
  </div>
  <div class="card">
   <h3>TASKS DONE</h3>
   <div class="number" id="tasksDone">0/0</div>
  </div>
 </div>

 <h2>🎯 Daily Goal</h2>
 <div class="card">
  <label>Daily target (hours)</label>
  <input type="number" id="goal" min="1" max="24" value="8">
  <button class="full" onclick="saveGoal()">Save Goal</button>
  <p id="goalText" class="small">0% completed</p>
  <div class="progress"><div class="bar" id="goalBar"></div></div>
 </div>

 <h2>⏱️ Study Timer</h2>
 <div class="card">
  <div class="timer" id="timer">00:00:00</div>
  <div class="grid">
   <button class="green" onclick="startTimer()">▶ Start</button>
   <button class="gray" onclick="pauseTimer()">Ⅱ Pause</button>
  </div>
  <button class="red full" style="margin-top:8px" onclick="resetTimer()">Reset</button>
  <p class="small">Use the Sessions tab to record your completed study time.</p>
 </div>

 <h2>📅 Last 7 Days</h2>
 <div class="card" id="weekly"></div>
</div>

<!-- SESSIONS -->
<div class="section" id="session">

 <h2>📝 Record Study Session</h2>

 <div class="card">
  <label>Date</label>
  <input type="date" id="date">

  <label>Subject</label>
  <select id="subject">
   <option>Mathematics</option>
   <option>Science</option>
   <option>Social Science</option>
   <option>English</option>
   <option>Hindi</option>
   <option>Computer Applications</option>
   <option>Other</option>
  </select>

  <label>Chapter</label>
  <input id="chapter" placeholder="Chapter name">

  <label>Topic</label>
  <input id="topic" placeholder="What topic did you study?">

  <label>Study Method</label>
  <select id="method">
   <option>Textbook / Books</option>
   <option>Handwritten Notes</option>
   <option>Computer Lecture</option>
   <option>Online Learning</option>
   <option>Question Practice</option>
   <option>Revision</option>
   <option>Mock Test</option>
  </select>

  <label>Start Time</label>
  <input type="time" id="start">

  <label>End Time</label>
  <input type="time" id="end">

  <label>Actual Study Minutes (optional)</label>
  <input type="number" id="minutes" min="1" placeholder="Enter minutes">

  <label>What did you learn?</label>
  <textarea id="learning" placeholder="Write what you understood..."></textarea>

  <label>Self Assessment</label>
  <select id="rating">
   <option>Excellent</option>
   <option>Good</option>
   <option>Average</option>
   <option>Needs Revision</option>
  </select>

  <button class="full" onclick="addSession()">+ Save Study Session</button>
 </div>

 <h2>📖 My History</h2>
 <div id="history"></div>

</div>

<!-- TASKS -->
<div class="section" id="tasks">

 <h2>✅ Daily Tasks</h2>

 <div class="card">
  <label>Add a new task</label>
  <input id="taskInput" placeholder="e.g. Complete NCERT Chapter 1">
  <button class="full" onclick="addTask()">+ Add Task</button>
 </div>

 <div class="card">
  <h3>YOUR TASK LIST</h3>
  <div id="taskList"></div>
 </div>

 <h2>💡 Study Notes</h2>
 <div class="card">
  <textarea id="notes" placeholder="Doubts, important points and revision reminders..."></textarea>
  <button class="full" onclick="saveNotes()">Save Notes</button>
 </div>
</div>

<!-- REPORTS -->
<div class="section" id="reports">

 <h2>📈 Study Reports</h2>

 <div class="card">
  <h3>SUBJECT-WISE STUDY HOURS</h3>
  <div id="subjectStats"></div>
 </div>

 <div class="card">
  <h3>WEEKLY PERFORMANCE</h3>
  <div id="reportWeek"></div>
 </div>

 <div class="card">
  <h3>DATA BACKUP</h3>
  <button class="full" onclick="backup()">Download JSON Backup</button>
  <button class="full gray" style="margin-top:10px" onclick="csv()">Export CSV</button>
  <button class="full red" style="margin-top:10px" onclick="clearAll()">Delete All Data</button>
  <p class="small">Save backups regularly. Data is stored locally on this browser.</p>
 </div>
</div>

</main>

<!-- BOTTOM NAVIGATION -->
<nav class="bottom-nav">
 <button class="active" onclick="show('dashboard',this)">
  <span>🏠</span>Home
 </button>
 <button onclick="show('session',this)">
  <span>📚</span>Sessions
 </button>
 <button onclick="show('tasks',this)">
  <span>✅</span>Tasks
 </button>
 <button onclick="show('reports',this)">
  <span>📊</span>Reports
 </button>
</nav>

<script>
let data = JSON.parse(localStorage.getItem("studyData") || '{"sessions":[],"tasks":[],"goal":8}');
let sessions = data.sessions || [];
let tasks = data.tasks || [];
let goal = data.goal || 8;

const $ = id => document.getElementById(id);

function today(){
 return new Date().toLocaleDateString("en-CA");
}

$("today").textContent = new Date().toLocaleDateString("en-IN",{
 weekday:"long",day:"numeric",month:"long",year:"numeric"
});

$("date").value=today();
$("goal").value=goal;
$("notes").value=localStorage.getItem("studyNotes")||"";

function show(id,btn){
 document.querySelectorAll(".section").forEach(x=>x.classList.remove("active"));
 $(id).classList.add("active");
 document.querySelectorAll(".bottom-nav button").forEach(x=>x.classList.remove("active"));
 btn.classList.add("active");
 window.scrollTo(0,0);
}

function persist(){
 localStorage.setItem("studyData",JSON.stringify({sessions,tasks,goal}));
 render();
}

function safe(s){
 return String(s??"").replace(/[&<>"']/g,c=>({
 "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"
 }[c]));
}

function fmt(m){
 return Math.floor(m/60)+"h "+(m%60)+"m";
}

// TIMER
let seconds=0,interval=null;

function timerDisplay(){
 let h=Math.floor(seconds/3600);
 let m=Math.floor(seconds%3600/60);
 let s=seconds%60;
 $("timer").textContent=[h,m,s].map(x=>String(x).padStart(2,"0")).join(":");
}

function startTimer(){
 if(interval)return;
 interval=setInterval(()=>{seconds++;timerDisplay()},1000);
}
function pauseTimer(){clearInterval(interval);interval=null}
function resetTimer(){pauseTimer();seconds=0;timerDisplay()}

// GOAL
function saveGoal(){
 goal=Math.max(1,Math.min(24,Number($("goal").value)||8));
 $("goal").value=goal;
 persist();
}

// ADD SESSION
function addSession(){
 let mins=Number($("minutes").value);
 let date=$("date").value;
 let start=$("start").value;
 let end=$("end").value;

 if(!date||!$("chapter").value.trim()){
  alert("Enter date and chapter.");return;
 }

 if(!mins){
  if(!start||!end){alert("Enter study minutes or start and end times.");return}
  let a=start.split(":").map(Number);
  let b=end.split(":").map(Number);
  mins=b[0]*60+b[1]-(a[0]*60+a[1]);
  if(mins<=0)mins+=1440;
 }

 if(mins<=0||mins>1440){alert("Enter valid minutes.");return}

 sessions.push({
  id:Date.now(),date,
  subject:$("subject").value,
  chapter:$("chapter").value.trim(),
  topic:$("topic").value,
  method:$("method").value,
  minutes:mins,
  learning:$("learning").value,
  rating:$("rating").value
 });

 persist();

 ["chapter","topic","start","end","minutes","learning"].forEach(x=>$(x).value="");
 alert("Study session saved!");
}

function removeSession(id){
 if(confirm("Delete this session?")){
  sessions=sessions.filter(s=>s.id!==id);
  persist();
 }
}

// TASKS
function addTask(){
 let v=$("taskInput").value.trim();
 if(!v)return;
 tasks.push({id:Date.now(),name:v,done:false});
 $("taskInput").value="";
 persist();
}
function toggleTask(id){
 tasks=tasks.map(t=>t.id===id?{...t,done:!t.done}:t);
 persist();
}
function removeTask(id){
 tasks=tasks.filter(t=>t.id!==id);
 persist();
}

// NOTES
function saveNotes(){
 localStorage.setItem("studyNotes",$("notes").value);
 alert("Notes saved!");
}

// RENDER
function render(){
 let total=sessions.reduce((a,s)=>a+s.minutes,0);
 let daily=sessions.filter(s=>s.date===today()).reduce((a,s)=>a+s.minutes,0);
 let done=tasks.filter(t=>t.done).length;

 $("total").textContent=fmt(total);
 $("todayHours").textContent=fmt(daily);
 $("sessions").textContent=sessions.length;
 $("tasksDone").textContent=done+"/"+tasks.length;

 let p=Math.min(100,Math.round(daily/(goal*60)*100));
 $("goalText").textContent=p+"% of "+goal+" hours completed";
 $("goalBar").style.width=p+"%";

 $("history").innerHTML=sessions.slice().reverse().map(s=>`
 <div class="history-item">
 <b>${safe(s.subject)}</b> · ${safe(s.date)}<br>
 <b>Chapter:</b> ${safe(s.chapter)}<br>
 <b>Topic:</b> ${safe(s.topic)}<br>
 <b>Method:</b> ${safe(s.method)}<br>
 <b>Duration:</b> ${fmt(s.minutes)}<br>
 <b>Assessment:</b> ${safe(s.rating)}
 <br><button class="red" onclick="removeSession(${s.id})">Delete</button>
 </div>`).join("")||"No study sessions yet.";

 $("taskList").innerHTML=tasks.map(t=>`
 <div class="task">
 <input type="checkbox" ${t.done?"checked":""} onchange="toggleTask(${t.id})">
 <span style="flex:1" class="${t.done?"done":""}">${safe(t.name)}</span>
 <button class="red" onclick="removeTask(${t.id})">X</button>
 </div>`).join("")||"No tasks added.";

 let subs=[...new Set(sessions.map(s=>s.subject))];
 $("subjectStats").innerHTML=subs.map(sub=>{
  let m=sessions.filter(s=>s.subject===sub).reduce((a,s)=>a+s.minutes,0);
  return `<p style="margin:13px 0"><b>${safe(sub)}</b> — ${fmt(m)}</p>`;
 }).join("")||"No data available.";

 let weekly="";
 for(let i=6;i>=0;i--){
  let d=new Date();
  d.setDate(d.getDate()-i);
  let key=d.toLocaleDateString("en-CA");
  let m=sessions.filter(s=>s.date===key).reduce((a,s)=>a+s.minutes,0);
  weekly+=`<p style="margin:12px 0">${d.toLocaleDateString("en-IN",{weekday:"short",day:"numeric"})} — ${fmt(m)}</p>
  <div class="progress"><div class="bar" style="width:${Math.min(100,m/(goal*60)*100)}%"></div></div>`;
 }
 $("weekly").innerHTML=weekly;
 $("reportWeek").innerHTML=weekly;
}

// EXPORT
function download(blob,name){
 let a=document.createElement("a");
 let url=URL.createObjectURL(blob);
 a.href=url;a.download=name;a.click();
 setTimeout(()=>URL.revokeObjectURL(url),1000);
}

function backup(){
 download(new Blob([JSON.stringify({
 sessions,tasks,goal,notes:$("notes").value
 },null,2)],{type:"application/json"}),"study-backup.json");
}

function csv(){
 let rows=[["Date","Subject","Chapter","Topic","Method","Minutes","Assessment","Learning"]];
 sessions.forEach(s=>rows.push([
 s.date,s.subject,s.chapter,s.topic,s.method,s.minutes,s.rating,s.learning
 ]));
 let content=rows.map(r=>r.map(v=>'"'+String(v??"").replace(/"/g,'""')+'"').join(",")).join("\n");
 download(new Blob(["\uFEFF"+content],{type:"text/csv;charset=utf-8"}),"study-report.csv");
}

function clearAll(){
 if(confirm("Delete all study data permanently?")){
  sessions=[];tasks=[];goal=8;
  localStorage.removeItem("studyNotes");
  $("notes").value="";
  $("goal").value=8;
  persist();
 }
}

render();
</script>

</body>
</html>
