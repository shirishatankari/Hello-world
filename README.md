<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Expense Tracker</title>

<style>
*{
  margin:0;
  padding:0;
  box-sizing:border-box;
  font-family:Arial, sans-serif;
}

body{
  background:#f4f6f9;
  display:flex;
  justify-content:center;
  align-items:center;
  min-height:100vh;
}

.container{
  background:#fff;
  width:95%;
  max-width:400px;
  padding:20px;
  border-radius:10px;
  box-shadow:0 5px 15px rgba(0,0,0,0.1);
}

h2{
  text-align:center;
  margin-bottom:15px;
}

.balance{
  text-align:center;
  margin-bottom:15px;
}

.balance h3{
  font-size:18px;
  color:#333;
}

.balance h1{
  color:#27ae60;
}

.form-control{
  margin-bottom:10px;
}

.form-control input{
  width:100%;
  padding:8px;
  border:1px solid #ccc;
  border-radius:5px;
}

button{
  width:100%;
  padding:10px;
  background:#27ae60;
  color:white;
  border:none;
  border-radius:5px;
  cursor:pointer;
  margin-top:5px;
}

button:hover{
  background:#219150;
}

.list{
  list-style:none;
  margin-top:15px;
  max-height:200px;
  overflow-y:auto;
}

.list li{
  background:#f9f9f9;
  padding:8px;
  margin-bottom:8px;
  display:flex;
  justify-content:space-between;
  align-items:center;
  border-left:5px solid #27ae60;
}

.delete-btn{
  background:#e74c3c;
  padding:5px 8px;
  border:none;
  color:white;
  border-radius:4px;
  cursor:pointer;
}

.delete-btn:hover{
  background:#c0392b;
}

@media(max-width:480px){
  .container{
    padding:15px;
  }
}
</style>
</head>
<body>

<div class="container">
  <h2>Expense Tracker</h2>

  <div class="balance">
    <h3>Total Balance</h3>
    <h1 id="balance">₹0</h1>
  </div>

  <div class="form-control">
    <input type="text" id="text" placeholder="Enter expense name">
  </div>

  <div class="form-control">
    <input type="number" id="amount" placeholder="Enter amount">
  </div>

  <button onclick="addTransaction()">Add Expense</button>

  <ul id="list" class="list"></ul>
</div>

<script>
let transactions = JSON.parse(localStorage.getItem("transactions")) || [];

const list = document.getElementById("list");
const balance = document.getElementById("balance");
const text = document.getElementById("text");
const amount = document.getElementById("amount");

function addTransaction(){
  if(text.value.trim() === "" || amount.value.trim() === ""){
    alert("Please enter all fields");
    return;
  }

  const transaction = {
    id: Date.now(),
    text: text.value,
    amount: +amount.value
  };

  transactions.push(transaction);
  updateLocalStorage();
  displayTransactions();
  text.value="";
  amount.value="";
}

function displayTransactions(){
  list.innerHTML="";
  let total=0;

  transactions.forEach(transaction=>{
    total += transaction.amount;

    const li = document.createElement("li");
    li.innerHTML = `
      ${transaction.text} - ₹${transaction.amount}
      <button class="delete-btn" onclick="deleteTransaction(${transaction.id})">X</button>
    `;
    list.appendChild(li);
  });

  balance.innerText = "₹" + total;
}

function deleteTransaction(id){
  transactions = transactions.filter(transaction => transaction.id !== id);
  updateLocalStorage();
  displayTransactions();
}

function updateLocalStorage(){
  localStorage.setItem("transactions", JSON.stringify(transactions));
}

displayTransactions();
</script>

</body>
</html>
