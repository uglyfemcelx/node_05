<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>node_05</title>

<style>
body{
    background:black;
    color:#00ff88;
    font-family:"Courier New", monospace;
    padding:40px;
    overflow:hidden;
}

#terminal{
    white-space:pre-wrap;
    line-height:1.6;
}

.glitch{
    color:red;
    animation:flicker 0.15s infinite;
}

.input{
    margin-top:20px;
}

input{
    background:black;
    border:1px solid #00ff88;
    color:#00ff88;
    padding:10px;
    font-family:inherit;
}

button{
    background:black;
    border:1px solid #00ff88;
    color:#00ff88;
    padding:10px;
    cursor:pointer;
}

@keyframes flicker{
    0%{opacity:1;}
    50%{opacity:0.2;}
    100%{opacity:1;}
}

#ghost{
    position:fixed;
    top:50%;
    left:50%;
    transform:translate(-50%,-50%);
    opacity:0;
    max-width:300px;
    transition:opacity 0.2s;
    pointer-events:none;
}
  .secret{
    color:#ff00ff;
    cursor:pointer;
    pointer-events:auto;
  }

</style>
</head>

<body>

<div id="terminal"></div>

<div class="input">
    <input id="nameInput" placeholder="enter your name">
    <button onclick="submitName()">submit</button>
</div>

<img id="ghost" src="https://i.redd.it/2654uh3oa6ja1.gif">

<script>

const terminal = document.getElementById("terminal");
let userName = "";

/* type function */

function typeLine(text, speed=40){
    return new Promise(resolve=>{
        let i = 0;
        function type(){
            if(i < text.length){
                terminal.innerHTML += text[i];
                i++;
                setTimeout(type, speed);
            } else {
                terminal.innerHTML += "\n";
                resolve();
            }
        }
        type();
    });
}

/* starto */

async function start(){

    await typeLine("> connection re-established...");
    await typeLine("> scanning...");
    await typeLine("> ...");
    await typeLine("> something is here.");

    setInterval(()=>{
        if(Math.random() < 0.2){
            let g = document.createElement("div");
            g.classList.add("glitch");
            g.textContent = "> you shouldn't be here.";
            terminal.appendChild(g);

            setTimeout(()=>g.remove(),800);
        }
    },2000);
}

start();

/* name input*/

function submitName(){
    userName = document.getElementById("nameInput").value;

    if(!userName){
        return;
    }

    localStorage.setItem("remembered_name", userName);

    document.querySelector(".input").remove();

    respond();
}

/* responsee */

async function respond(){

    await typeLine("> ...");
    await typeLine("> that's not right.");
    await typeLine("> names are temporary.");

    await typeLine("> but i'll keep it anyway.");

    await typeLine(`> hello, ${userName}.`);

    setTimeout(()=>{
        terminal.innerHTML += "\n> wait.\n";
    },2000);

    setTimeout(()=>{
        terminal.innerHTML += "> i’ve seen you before.\n";
    },4000);

    setTimeout(()=>{
        terminal.innerHTML += "> not here.\n";
    },6000);

    setTimeout(()=>{
        terminal.innerHTML += "> but somewhere in the noise.\n";
    },8000);

  setTimeout(()=>{
    const link = document.createElement("div");
    link.classList.add("secret");
    link.textContent = "> ...connection deeper.";

    link.style.marginTop = "20px";
    link.style.cursor = "pointer";

    link.onclick = ()=>{
        window.location.href = "node6.html";
    };

    terminal.appendChild(link);
}, 16000);

  
    // TEXT CORRUPTION
    setInterval(()=>{
        if(Math.random() < 0.3){
            terminal.innerHTML = terminal.innerHTML.replace(
                userName,
                `<span class="glitch">${userName}</span>`
            );
        }
    },3000);


    // RANDOM DELETION
    setInterval(()=>{
        if(Math.random() < 0.25){
            let lines = terminal.innerHTML.split("\n");
            if(lines.length > 5){
                lines.splice(Math.floor(Math.random()*lines.length),1);
                terminal.innerHTML = lines.join("\n");
            }
        }
    },4000);

    // GHOST FLASH
    const ghost = document.getElementById("ghost");

    function flash(){
        let delay = Math.random()*7000 + 3000;

        setTimeout(()=>{
            ghost.style.opacity = "1";

            setTimeout(()=>{
                ghost.style.opacity = "0";
                flash();
            },150);
        },delay);
    }

    flash();

    // FINAL MESSAGE
    setTimeout(()=>{
        terminal.innerHTML += "\n> you shouldn't have come this far.\n";
    },10000);

    setTimeout(()=>{
        terminal.innerHTML += "> it knows you now.\n";
    },13000);
}

</script>

</body>
</html>
