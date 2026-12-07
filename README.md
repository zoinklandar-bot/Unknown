# Unknown
Warning this is not for idiot

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>UNKNOWN PROJECT 3301</title>

<style>
* {
  box-sizing: border-box;
}

body {
  background: #050505;
  color: #00ff66;
  font-family: monospace;
  text-align: center;
  padding: 20px;
}

h1 {
  text-shadow: 0 0 12px #00ff66;
  letter-spacing: 3px;
}

.box {
  border: 1px solid #00ff66;
  padding: 25px;
  max-width: 450px;
  margin: 30px auto;
  box-shadow: 0 0 15px #003311;
}

input, button {
  padding: 12px;
  margin: 10px;
  background: black;
  color: #00ff66;
  border: 1px solid #00ff66;
  font-family: monospace;
  max-width: 100%;
}

button {
  cursor: pointer;
}

button:hover {
  background: #003311;
}

#result {
  min-height: 25px;
}

.secret {
  color: white;
  letter-spacing: 3px;
  font-size: 18px;
  line-height: 2;
}

.footer {
  margin-top: 40px;
  color: #666;
  font-size: 12px;
}
</style>
</head>

<body>

<h1>UNKNOWN PROJECT 3301</h1>

<p>ONLY THE CURIOUS WILL CONTINUE.</p>
<p>10 LEVELS. ONE FINAL SECRET.</p>

<div class="box">

<h2 id="level">LEVEL 1</h2>

<p id="question">
I speak without a mouth.
I hear without ears.
What am I?
</p>

<input
id="answer"
type="text"
placeholder="ENTER PASSWORD"
autocomplete="off"
>

<br>

<button id="submit" onclick="check()">SUBMIT</button>

<p id="result"></p>

<p id="clue"></p>

</div>

<p class="footer">
UNKNOWN PROJECT 3301 | MYSTERY ARCHIVE
</p>

<script>

let current = 0;
let collected = [];

const puzzles = [

{
q: "I speak without a mouth. I hear without ears. What am I?",
a: "echo",
c: "R"
},

{
q: "I have hands but cannot clap. What am I?",
a: "clock",
c: "E"
},

{
q: "I have cities but no houses, forests but no trees. What am I?",
a: "map",
c: "A"
},

{
q: "The more you take, the more you leave behind. What are they?",
a: "footsteps",
c: "D"
},

{
q: "I follow you in the light but disappear in darkness. What am I?",
a: "shadow",
c: "T"
},

{
q: "I am tall when young and short when old. What am I?",
a: "candle",
c: "H"
},

{
q: "I show your face but have no eyes. What am I?",
a: "mirror",
c: "E"
},

{
q: "I have pages but I am not a website. What am I?",
a: "book",
c: "K"
},

{
q: "I have teeth but cannot bite. What am I?",
a: "comb",
c: "E"
},

{
q: "FINAL LEVEL: Enter the master password. Hint: There is no hint.",
a: "v7#ql9@xp2!mr8$zk4&nt6",
c: "MASTER ACCESS GRANTED"
}

];

function showLevel() {

document.getElementById("level").innerText =
"LEVEL " + (current + 1);

document.getElementById("question").innerText =
puzzles[current].q;

document.getElementById("answer").value = "";

document.getElementById("result").innerText = "";

document.getElementById("clue").innerText = "";

}

function check() {

let answer = document.getElementById("answer")
.value.trim().toLowerCase();

if (answer === puzzles[current].a) {

document.getElementById("result").innerText =
"CORRECT. ACCESS GRANTED.";

if (current < 9) {

collected.push(puzzles[current].c);

document.getElementById("clue").innerText =
"SECRET LETTER: " + puzzles[current].c;

current++;

setTimeout(showLevel, 1800);

} else {

document.getElementById("level").innerText =
"MISSION COMPLETE";

document.getElementById("question").innerText =
"YOU HAVE COMPLETED UNKNOWN PROJECT 3301.";

document.getElementById("result").innerText =
"CONGRATULATIONS! YOU SOLVED THE MYSTERY.";

document.getElementById("clue").innerHTML = `
<div class="secret">
<br>
MISSION COMPLETE
<br><br>
ALL LEVELS SOLVED
<br><br>
CREATED BY
<br>
ROLAND JR ESTRERA
<br><br>
THE UNKNOWN NEVER ENDS.
</div>
`;

document.getElementById("answer").style.display = "none";

document.getElementById("submit").style.display = "none";

}

} else {

document.getElementById("result").innerText =
"ACCESS DENIED. TRY AGAIN.";

}

}

</script>

</body>
</html>
