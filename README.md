# nepotvurd3n0
<!DOCTYPE html>
<html lang="bg">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>nepotvurd3no</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Comfortaa:wght@400;700&family=Rubik:wght@400;700;900&display=swap');

*{margin:0;padding:0;box-sizing:border-box}

body{
min-height:100vh;
background:radial-gradient(circle at top,#263b63,#050814 70%);
color:white;
font-family:Rubik,sans-serif;
}

header{
position:sticky;
top:0;
z-index:10;
padding:18px 8%;
display:flex;
justify-content:space-between;
align-items:center;
background:rgba(5,8,20,.85);
backdrop-filter:blur(15px);
border-bottom:1px solid rgba(255,255,255,.12);
}

.logo{
font-family:Comfortaa;
font-size:27px;
font-weight:900;
}

.logo span{color:#7dd3fc}

button{
cursor:pointer;
border:none;
border-radius:25px;
padding:10px 18px;
font-weight:800;
transition:.3s;
}

nav button{
background:transparent;
color:white;
border:1px solid #7dd3fc;
margin-left:8px;
}

nav button:hover,.category-btn:hover{
background:#7dd3fc;
color:#07101f;
}

.hero{
text-align:center;
padding:70px 8% 40px;
}

.hero h1{
font-family:Comfortaa;
font-size:52px;
background:linear-gradient(90deg,#7dd3fc,#c084fc,#f0abfc);
-webkit-background-clip:text;
color:transparent;
}

.hero p{
color:#cbd5e1;
margin-top:15px;
font-size:18px;
}

main{padding:30px 8% 70px}

.categories{
display:flex;
gap:12px;
flex-wrap:wrap;
margin-bottom:30px;
}

.category-btn{
background:rgba(255,255,255,.1);
color:white;
border:1px solid rgba(255,255,255,.1);
}

.grid{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
gap:25px;
}

.card,.article-page,.admin-box{
background:rgba(255,255,255,.08);
border:1px solid rgba(255,255,255,.13);
border-radius:26px;
padding:28px;
box-shadow:0 25px 55px rgba(0,0,0,.35);
}

.card{
cursor:pointer;
transition:.35s;
}

.card:hover{
transform:translateY(-8px) scale(1.02);
border-color:#7dd3fc;
}

.card small,.article-page small{color:#7dd3fc}

.card h2,.article-page h1{
font-family:Comfortaa;
margin:12px 0;
color:#7dd3fc;
}

.card p{
color:#cbd5e1;
line-height:1.6;
}

.article-page{
max-width:980px;
margin:auto;
line-height:1.9;
font-size:18px;
}

.article-text{
white-space:pre-line;
color:#f1f5f9;
font-family:"Times New Roman",Times,serif;
font-size:21px;
line-height:2;
text-align:justify;
}

.reactions{
display:flex;
gap:12px;
margin:25px 0;
flex-wrap:wrap;
}

.reactions button{
background:rgba(255,255,255,.12);
color:white;
border:1px solid rgba(255,255,255,.12);
}

.reactions .active{
background:#7dd3fc;
color:#07101f;
}

.comments{margin-top:30px}

.comment{
background:rgba(0,0,0,.28);
padding:15px;
border-radius:16px;
margin:12px 0;
}

.comment b{color:#7dd3fc}

.comment p{
font-family:"Times New Roman",Times,serif;
font-size:18px;
line-height:1.8;
}

.back{
margin-bottom:20px;
background:white;
color:#07101f;
}

input,textarea,select{
width:100%;
margin:8px 0 15px;
padding:13px;
border-radius:14px;
border:none;
outline:none;
font-family:Rubik;
}

textarea{
min-height:150px;
resize:vertical;
}

.admin-box{
max-width:980px;
margin:auto;
}

.admin-box button{
background:#7dd3fc;
color:#07101f;
margin:5px;
}

.danger{background:#fb7185!important}
.edit{background:#c084fc!important}

.item{
background:rgba(0,0,0,.25);
padding:15px;
border-radius:16px;
margin:12px 0;
}

hr{
border:0;
border-top:1px solid rgba(255,255,255,.15);
margin:25px 0;
}

.media{
margin:18px 0;
border-radius:18px;
max-width:100%;
overflow:hidden;
}

.media img,.media video{
width:100%;
max-height:480px;
object-fit:cover;
border-radius:18px;
}
</style>
</head>

<body>

<header>
  <div class="logo">nepotvurd<span>3</span>no</div>
  <nav>
    <button onclick="showHome()">Статии</button>
    <button onclick="showAdmin()">Админ</button>
  </nav>
</header>

<section class="hero">
  <h1>nepotvurd3no</h1>
  <p>Истории, слухове, мнения и публикации, които още чакат своята истина.</p>
</section>

<main id="app"></main>

<script>
const ADMIN_PASSWORD="1234";

let categories=JSON.parse(localStorage.getItem("categories"))||[
"Училище",
"Мистерии",
"Технологии",
"Мнения"
];

let reactions=JSON.parse(localStorage.getItem("reactions"))||{};

let articles=JSON.parse(localStorage.getItem("articles"))||[
{
id:1,
title:"Първата непотвърдена история",
category:"Мистерии",
date:"2026-06-12",
text:"Това е примерна статия. Всеки може да чете, лайква, дислайква и коментира, но само създателят управлява съдържанието.",
likes:0,
dislikes:0,
comments:[],
media:null
}
];

let isAdmin=localStorage.getItem("isAdmin")==="true";
let editId=null;

function saveData(){
localStorage.setItem("articles",JSON.stringify(articles));
localStorage.setItem("categories",JSON.stringify(categories));
localStorage.setItem("reactions",JSON.stringify(reactions));
}

function mediaHTML(media){
if(!media)return "";

if(media.type.startsWith("image")){
return `<div class="media"><img src="${media.data}"></div>`;
}

if(media.type.startsWith("video")){
return `<div class="media"><video src="${media.data}" controls></video></div>`;
}

return "";
}

function readFile(input){
return new Promise(resolve=>{
const file=input.files[0];

if(!file){
resolve(null);
return;
}

const reader=new FileReader();

reader.onload=()=>{
resolve({
name:file.name,
type:file.type,
data:reader.result
});
};

reader.readAsDataURL(file);
});
}

function showHome(filter="Всички"){
let filtered=filter==="Всички"?articles:articles.filter(a=>a.category===filter);

filtered.sort((a,b)=>new Date(b.date)-new Date(a.date));

document.getElementById("app").innerHTML=`
<div class="categories">
<button class="category-btn" onclick="showHome('Всички')">Всички</button>
${categories.map(c=>`<button class="category-btn" onclick="showHome('${c}')">${c}</button>`).join("")}
</div>

<div class="grid">
${filtered.map(a=>`
<div class="card" onclick="openArticle(${a.id})">
<small>${a.category} • ${a.date}</small>
<h2>${a.title}</h2>
${mediaHTML(a.media)}
<p>${a.text.substring(0,130)}...</p>
<br>
<small>👍 ${a.likes||0} 👎 ${a.dislikes||0} 💬 ${(a.comments||[]).length}</small>
</div>
`).join("")}
</div>
`;
}

function openArticle(id){
const a=articles.find(x=>x.id===id);

if(!a.comments)a.comments=[];
if(!a.likes)a.likes=0;
if(!a.dislikes)a.dislikes=0;

const userReaction=reactions[id];

document.getElementById("app").innerHTML=`
<button class="back" onclick="showHome()">← Назад</button>

<article class="article-page">
<small>${a.category} • ${a.date}</small>
<h1>${a.title}</h1>

${mediaHTML(a.media)}

<div class="article-text">${a.text}</div>

<div class="reactions">
<button class="${userReaction==="like"?"active":""}" onclick="reactArticle(${id},'like')">👍 Харесвам ${a.likes}</button>
<button class="${userReaction==="dislike"?"active":""}" onclick="reactArticle(${id},'dislike')">👎 Не харесвам ${a.dislikes}</button>
</div>

<div class="comments">
<h3>Коментари</h3>

<input id="commentName" placeholder="Твоето име">
<textarea id="commentText" placeholder="Напиши коментар..."></textarea>
<input id="commentMedia" type="file" accept="image/*,video/*">
<button onclick="addComment(${id})">Публикувай коментар</button>

${a.comments.length===0?"<p>Все още няма коментари.</p>":""}

${a.comments.map(c=>`
<div class="comment">
<b>${c.name}</b>
<p>${c.text}</p>
${mediaHTML(c.media)}
</div>
`).join("")}
</div>
</article>
`;
}

function reactArticle(id,type){
const a=articles.find(x=>x.id===id);
const previous=reactions[id];

if(previous==="like")a.likes--;
if(previous==="dislike")a.dislikes--;

if(previous===type){
delete reactions[id];
saveData();
openArticle(id);
return;
}

if(type==="like")a.likes++;
if(type==="dislike")a.dislikes++;

reactions[id]=type;

saveData();
openArticle(id);
}

async function addComment(id){
const a=articles.find(x=>x.id===id);

const name=document.getElementById("commentName").value.trim();
const text=document.getElementById("commentText").value.trim();
const media=await readFile(document.getElementById("commentMedia"));

if(!name||!text){
alert("Попълни име и коментар.");
return;
}

a.comments.push({
name,
text,
media
});

saveData();
openArticle(id);
}

function showAdmin(){
const app=document.getElementById("app");

if(!isAdmin){
app.innerHTML=`
<div class="admin-box">
<h2>Вход за създателя</h2>
<input type="password" id="password" placeholder="Въведи парола">
<button onclick="login()">Влез</button>
</div>
`;
return;
}

app.innerHTML=`
<div class="admin-box">
<h2>Админ панел</h2>
<button class="danger" onclick="logout()">Изход</button>

<hr>

<h3>${editId?"Редактирай статия":"Добави нова статия"}</h3>

<input id="title" placeholder="Заглавие">

<select id="category">
${categories.map(c=>`<option value="${c}">${c}</option>`).join("")}
</select>

<input id="date" type="date">

<textarea id="text" placeholder="Пълен текст на статията"></textarea>

<label>Снимка или видео към статията:</label>
<input id="articleMedia" type="file" accept="image/*,video/*">

<button onclick="saveArticle()">${editId?"Запази промените":"Добави статия"}</button>

<hr>

<h3>Категории</h3>
<input id="newCategory" placeholder="Нова категория">
<button onclick="addCategory()">Добави категория</button>

${categories.map(c=>`
<div class="item">
<b>${c}</b><br>
<button class="edit" onclick="renameCategory('${c}')">Преименувай</button>
<button class="danger" onclick="deleteCategory('${c}')">Изтрий</button>
</div>
`).join("")}

<hr>

<h3>Всички статии</h3>

${articles.map((a,index)=>`
<div class="item">
<b>${a.title}</b><br>
<small>${a.category} • ${a.date}</small><br>
<small>👍 ${a.likes||0} 👎 ${a.dislikes||0} 💬 ${(a.comments||[]).length}</small><br>

<button onclick="moveArticle(${index},-1)">⬆ Нагоре</button>
<button onclick="moveArticle(${index},1)">⬇ Надолу</button>
<button class="edit" onclick="editArticle(${a.id})">Редактирай</button>
<button class="danger" onclick="deleteArticle(${a.id})">Изтрий</button>
</div>
`).join("")}
</div>
`;

if(editId)fillEditForm();
}

function login(){
const password=document.getElementById("password").value;

if(password===ADMIN_PASSWORD){
isAdmin=true;
localStorage.setItem("isAdmin","true");
showAdmin();
}else{
alert("Грешна парола!");
}
}

function logout(){
isAdmin=false;
localStorage.removeItem("isAdmin");
showHome();
}

async function saveArticle(){
const title=document.getElementById("title").value.trim();
const category=document.getElementById("category").value;
const date=document.getElementById("date").value;
const text=document.getElementById("text").value.trim();
const media=await readFile(document.getElementById("articleMedia"));

if(!title||!category||!date||!text){
alert("Попълни всички полета.");
return;
}

if(editId){
const a=articles.find(x=>x.id===editId);

a.title=title;
a.category=category;
a.date=date;
a.text=text;

if(media){
a.media=media;
}

editId=null;
}else{
articles.push({
id:Date.now(),
title,
category,
date,
text,
media,
likes:0,
dislikes:0,
comments:[]
});
}

saveData();
showAdmin();
}

function editArticle(id){
editId=id;
showAdmin();
}

function fillEditForm(){
const a=articles.find(x=>x.id===editId);

document.getElementById("title").value=a.title;
document.getElementById("category").value=a.category;
document.getElementById("date").value=a.date;
document.getElementById("text").value=a.text;
}

function deleteArticle(id){
if(confirm("Сигурна ли си, че искаш да изтриеш статията?")){
articles=articles.filter(a=>a.id!==id);
delete reactions[id];
saveData();
showAdmin();
}
}

function moveArticle(index,direction){
const newIndex=index+direction;

if(newIndex<0||newIndex>=articles.length)return;

[articles[index],articles[newIndex]]=[articles[newIndex],articles[index]];

saveData();
showAdmin();
}

function addCategory(){
const c=document.getElementById("newCategory").value.trim();

if(!c)return;

if(categories.includes(c)){
alert("Тази категория вече съществува.");
return;
}

categories.push(c);

saveData();
showAdmin();
}

function renameCategory(oldName){
const newName=prompt("Ново име на категорията:",oldName);

if(!newName)return;

categories=categories.map(c=>c===oldName?newName:c);

articles.forEach(a=>{
if(a.category===oldName){
a.category=newName;
}
});

saveData();
showAdmin();
}

function deleteCategory(name){
const used=articles.some(a=>a.category===name);

if(used){
alert("Не можеш да изтриеш категория, която се използва от статии.");
return;
}

categories=categories.filter(c=>c!==name);

saveData();
showAdmin();
}

showHome();
</script>

</body>
</html>
