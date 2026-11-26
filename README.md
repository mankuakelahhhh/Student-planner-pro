<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Student Planner</title>
<style>
*{box-sizing:border-box}body{margin:0;font-family:Arial,sans-serif;background:#f4f6fb;color:#243047}
header{background:#263d68;color:white;padding:20px;text-align:center}header h1{margin:0 0 5px}
main{max-width:950px;margin:20px auto;padding:0 14px}.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:12px}
.card,.panel{background:white;padding:16px;border-radius:12px;box-shadow:0 2px 8px #0000000d;margin-bottom:14px}
.card strong{font-size:24px;display:block;margin-top:6px}.panel h2{margin-top:0;font-size:19px}
form{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:9px}
input,select,button{font:inherit;padding:10px;border:1px solid #ccd3df;border-radius:7px;background:white}
button{background:#315b9b;color:white;border:0;cursor:pointer}button:hover{opacity:.9}.secondary{background:#65748b}
.item{border:1px solid #e1e6ef;padding:10px;border-radius:8px;margin:8px 0;display:flex;gap:10px;justify-content:space-between;align-items:center;flex-wrap:wrap}
.item small{display:block;color:#667085;margin-top:4px}.done{opacity:.55;text-decoration:line-through}
footer{text-align:center;padding:16px;color:#667}
</style>
</head>
<body>
<header><h1>Student Planner</h1><div>Classes • Assignments • Reminders</div></header>
<main>
<div class="cards">
<div class="card">Today's Classes<strong id="classCount">0</strong></div>
<div class="card">Pending Assignments<strong id="assignmentCount">0</strong></div>
<div class="card">Notifications<strong id="notifyStatus">Off</strong></div>
</div>
<section class="panel">
<h2>Add Class</h2>
<form id="classForm">
<input id="subject" placeholder="Subject name" required>
<select id="day" required><option value="">Choose day</option><option>Monday</option><option>Tuesday</option><option>Wednesday</option><option>Thursday</option><option>Friday</option><option>Saturday</option><option>Sunday</option></select>
<input id="start" type="time" required><input id="end" type="time" required>
<input id="room" placeholder="Room / teacher (optional)">
<button>Add Class</button>
</form>
</section>
<section class="panel">
<h2>Weekly Timetable</h2><div id="classes"></div>
</section>
<section class="panel">
<h2>Add Assignment</h2>
<form id="assignmentForm">
<input id="task" placeholder="Assignment title" required>
<input id="taskSubject" placeholder="Subject" required>
<label>Received date <input id="received" type="date" required></label>
<label>Due date <input id="due" type="date" required></label>
<select id="priority"><option>Normal</option><option>High</option></select>
<button>Add Assignment</button>
</form>
</section>
<section class="panel"><h2>Assignments</h2><div id="assignments"></div></section>
<section class="panel">
<h2>Reminder Settings</h2>
<p>Browser notifications can alert you while this page is open. Allow notifications and keep the page open for scheduled reminders.</p>
<button id="notify" type="button">Enable Notifications</button>
<label style="margin-left:8px">Class reminder
<select id="classLead"><option value="5">5 minutes before</option><option value="10">10 minutes before</option><option value="15" selected>15 minutes before</option><option value="30">30 minutes before</option></select></label>
</section>
</main><footer>Made for student planning</footer>
<script>
const DAYS=["Monday","Tuesday","Wednesday","Thursday","Friday","Saturday","Sunday"];
let classList=JSON.parse(localStorage.getItem("plannerClasses")||"[]");
let assignmentList=JSON.parse(localStorage.getItem("plannerAssignments")||"[]");
let notified=JSON.parse(localStorage.getItem("plannerNotified")||"[]");
const todayName=()=>DAYS[(new Date().getDay()+6)%7];
const save=()=>{localStorage.setItem("plannerClasses",JSON.stringify(classList));localStorage.setItem("plannerAssignments",JSON.stringify(assignmentList));localStorage.setItem("plannerNotified",JSON.stringify(notified));};
function render(){
 document.getElementById("classCount").textContent=classList.filter(x=>x.day===todayName()).length;
 document.getElementById("assignmentCount").textContent=assignmentList.filter(x=>!x.done).length;
 document.getElementById("notifyStatus").textContent=("Notification" in window&&Notification.permission==="granted")?"On":"Off";
 let ce=document.getElementById("classes");ce.innerHTML="";
 DAYS.forEach(d=>{let arr=classList.filter(x=>x.day===d).sort((a,b)=>a.start.localeCompare(b.start));if(!arr.length)return;
 ce.insertAdjacentHTML("beforeend",`<h3>${d}</h3>`);
 arr.forEach(x=>ce.insertAdjacentHTML("beforeend",`<div class="item"><div><b>${esc(x.subject)}</b><small>${x.start}–${x.end} · ${esc(x.room||"No room/teacher")}</small></div><button class="secondary" onclick="deleteClass('${x.id}')">Delete</button></div>`));
 });
 let ae=document.getElementById("assignments");ae.innerHTML="";
 assignmentList.sort((a,b)=>a.due.localeCompare(b.due)).forEach(x=>{
 ae.insertAdjacentHTML("beforeend",`<div class="item ${x.done?'done':''}"><div><b>${esc(x.title)}</b> (${esc(x.subject)})<small>Received: ${x.received} · Due: ${x.due} · ${x.priority} priority</small></div><div><button onclick="toggleDone('${x.id}')">${x.done?'Undo':'Done'}</button> <button class="secondary" onclick="deleteAssignment('${x.id}')">Delete</button></div></div>`);
 });
}
function esc(s){return String(s).replace(/[&<>"']/g,m=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[m]));}
document.getElementById("classForm").onsubmit=e=>{e.preventDefault();classList.push({id:Date.now().toString(),subject:subject.value,day:day.value,start:start.value,end:end.value,room:room.value});save();e.target.reset();render();};
document.getElementById("assignmentForm").onsubmit=e=>{e.preventDefault();assignmentList.push({id:Date.now().toString(),title:task.value,subject:taskSubject.value,received:received.value,due:due.value,priority:priority.value,done:false});save();e.target.reset();render();};
window.deleteClass=id=>{classList=classList.filter(x=>x.id!==id);save();render();};
window.deleteAssignment=id=>{assignmentList=assignmentList.filter(x=>x.id!==id);save();render();};
window.toggleDone=id=>{let a=assignmentList.find(x=>x.id===id);a.done=!a.done;save();render();};
document.getElementById("notify").onclick=async()=>{if(!("Notification"in window)){alert("Notifications are not supported in this browser.");return;}let p=await Notification.requestPermission();render();if(p==="granted")new Notification("Student Planner",{body:"Notifications are enabled. Keep this page open for reminders."});};
function sendReminder(key,title,body){if(Notification.permission==="granted"&&!notified.includes(key)){new Notification(title,{body});notified.push(key);save();}}
function checkReminders(){
 const now=new Date(),day=todayName(),lead=Number(document.getElementById("classLead").value);
 classList.forEach(c=>{if(c.day!==day)return;let [h,m]=c.start.split(":").map(Number);let t=new Date();t.setHours(h,m,0,0);let diff=Math.round((t-now)/60000);if(diff===lead)sendReminder("class-"+c.id+"-"+now.toDateString(), "Upcoming class",`${c.subject} starts in ${lead} minutes (${c.start}).`);});
 const date=now.toISOString().slice(0,10);
 assignmentList.forEach(a=>{if(a.done)return;let due=new Date(a.due+"T00:00:00");let days=Math.round((due-new Date(date+"T00:00:00"))/86400000);if(days===1)sendReminder("assignment-1-"+a.id+"-"+date,"Assignment due tomorrow",`${a.title} (${a.subject}) is due tomorrow.`);if(days===0)sendReminder("assignment-0-"+a.id+"-"+date,"Assignment due today",`${a.title} (${a.subject}) is due today.`);});
}
setInterval(checkReminders,30000);render();
</script></body></html>

