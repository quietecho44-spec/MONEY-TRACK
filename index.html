
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MoneyTrack — Personal Finance</title>
<style>
:root{--bg:#f4f7fb;--panel:#fff;--ink:#172033;--muted:#738096;--line:#e8edf4;--green:#16a36a;--red:#e45b68;--blue:#536dfe;--shadow:0 12px 35px rgba(28,43,71,.07)}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font-family:Inter,system-ui,-apple-system,Segoe UI,Roboto,Arial,sans-serif}
header{background:#111d35;color:white;padding:22px max(22px,calc((100% - 1120px)/2));display:flex;align-items:center;justify-content:space-between;gap:16px}
.brand{font-size:22px;font-weight:800;letter-spacing:-.6px}.brand span{color:#71e0ad}.tag{color:#c2ccdc;font-size:13px}
main{max-width:1120px;margin:30px auto;padding:0 20px 40px}
.welcome{display:flex;justify-content:space-between;align-items:end;gap:15px;margin-bottom:22px}.welcome h1{font-size:27px;margin:0 0 5px;letter-spacing:-.7px}.welcome p{margin:0;color:var(--muted);font-size:14px}
.date{font-size:13px;color:var(--muted);background:white;border:1px solid var(--line);padding:10px 13px;border-radius:12px}
.cards{display:grid;grid-template-columns:repeat(3,1fr);gap:16px;margin-bottom:20px}
.card,.panel{background:var(--panel);border:1px solid var(--line);border-radius:18px;box-shadow:var(--shadow)}
.card{padding:19px}.card-top{display:flex;justify-content:space-between;align-items:center;color:var(--muted);font-size:13px}.symbol{width:34px;height:34px;border-radius:11px;display:grid;place-items:center;font-size:17px;background:#eff3ff}.amount{font-size:27px;font-weight:800;margin-top:13px;letter-spacing:-.8px}.sub{font-size:12px;color:var(--muted);margin-top:5px}.income .symbol{background:#e9f8f0}.expense .symbol{background:#fff0f0}
.content{display:grid;grid-template-columns:1.1fr .9fr;gap:18px}.panel{padding:20px}.panel h2{font-size:16px;margin:0 0 17px}.form-grid{display:grid;grid-template-columns:1fr 1fr;gap:12px}.field{display:flex;flex-direction:column;gap:6px}.field.full{grid-column:1/-1}label{font-size:12px;color:var(--muted);font-weight:650}input,select{width:100%;padding:12px;border:1px solid var(--line);border-radius:11px;background:#fbfcfe;color:var(--ink);font:inherit;font-size:14px;outline:none}input:focus,select:focus{border-color:#8394ff;box-shadow:0 0 0 3px #536dfe18}
button{border:0;border-radius:11px;padding:12px 16px;font:inherit;font-size:14px;font-weight:700;cursor:pointer}.primary{background:#536dfe;color:white}.primary:hover{background:#4059e8}.delete{background:#fff0f0;color:#d94b59;padding:7px 10px;font-size:12px}
.actions{display:flex;gap:9px;margin-top:14px}.actions button{flex:1}.hint{font-size:11px;color:var(--muted);line-height:1.5;margin-top:12px}
.transactions{margin-top:18px}.transaction{display:flex;align-items:center;gap:12px;padding:12px 0;border-bottom:1px solid var(--line)}.transaction:last-child{border-bottom:0}.tx-icon{width:38px;height:38px;border-radius:12px;background:#f0f3fa;display:grid;place-items:center}.tx-info{flex:1;min-width:0}.tx-title{font-size:13px;font-weight:700;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}.tx-meta{font-size:11px;color:var(--muted);margin-top:3px}.tx-right{text-align:right}.tx-amount{font-size:13px;font-weight:800}.positive{color:var(--green)}.negative{color:var(--red)}.empty{padding:25px 8px;text-align:center;color:var(--muted);font-size:13px}
.bar-wrap{display:flex;align-items:end;gap:12px;height:145px;padding:8px 2px 0;border-bottom:1px solid var(--line)}.bar-col{flex:1;height:100%;display:flex;flex-direction:column;justify-content:end;align-items:center;gap:7px}.bar{width:min(34px,70%);min-height:3px;border-radius:7px 7px 2px 2px;background:linear-gradient(180deg,#7d91ff,#536dfe)}.bar-label{font-size:10px;color:var(--muted)}.chart-note{font-size:11px;color:var(--muted);margin-top:12px}
footer{text-align:center;color:#8a96a8;font-size:11px;margin-top:24px}
@media(max-width:760px){.cards{grid-template-columns:1fr}.content{grid-template-columns:1fr}.welcome{align-items:start;flex-direction:column}.date{align-self:flex-start}.amount{font-size:25px}header{padding:18px 20px}}
@media(min-width:761px){.cards{grid-template-columns:repeat(3,1fr)}}
</style>
</head>
<body>
<header><div class="brand">Money<span>Track</span></div><div class="tag">Your money, made clearer.</div></header>
<main>
  <section class="welcome">
    <div><h1>Your dashboard</h1><p>A simple view of your personal finances.</p></div>
    <div class="date" id="today"></div>
  </section>
  <section class="cards">
    <article class="card"><div class="card-top">Available balance <span class="symbol">💳</span></div><div class="amount" id="balance">KSh 0</div><div class="sub">Income minus expenses</div></article>
    <article class="card income"><div class="card-top">Total income <span class="symbol">↗</span></div><div class="amount positive" id="income">KSh 0</div><div class="sub">Money received</div></article>
    <article class="card expense"><div class="card-top">Total expenses <span class="symbol">↘</span></div><div class="amount negative" id="expenses">KSh 0</div><div class="sub">Money spent</div></article>
  </section>
  <section class="content">
    <div>
      <article class="panel">
        <h2>Add a transaction</h2>
        <form id="transactionForm">
          <div class="form-grid">
            <div class="field full"><label for="description">Description</label><input id="description" placeholder="e.g. Lunch, allowance, bus fare" maxlength="60" required></div>
            <div class="field"><label for="amount">Amount (KSh)</label><input id="amount" type="number" min="1" step="1" placeholder="e.g. 500" required></div>
            <div class="field"><label for="type">Transaction type</label><select id="type"><option value="expense">Expense</option><option value="income">Income</option></select></div>
            <div class="field full"><label for="category">Category</label><select id="category"><option>Food</option><option>Transport</option><option>School</option><option>Shopping</option><option>Bills</option><option>Salary / Allowance</option><option>Other</option></select></div>
          </div>
          <div class="actions"><button class="primary" type="submit">＋ Add transaction</button><button type="button" id="clearAll" class="delete">Clear all</button></div>
        </form>
        <p class="hint">Demo project: entries stay in this browser on this device. Avoid entering bank details, passwords or other sensitive information.</p>
      </article>
      <article class="panel transactions">
        <h2>Recent transactions</h2>
        <div id="transactionList"><div class="empty">No transactions yet. Add one above to get started.</div></div>
      </article>
    </div>
    <div>
      <article class="panel">
        <h2>Spending overview</h2>
        <div class="bar-wrap" id="chart"></div>
        <p class="chart-note">Your expenses grouped by category. The chart updates when you add or remove entries.</p>
      </article>
      <article class="panel" style="margin-top:18px">
        <h2>Money tips</h2>
        <div style="font-size:13px;line-height:1.8;color:#657187">
          <p>• Record expenses soon after you make them.</p>
          <p>• Check your balance before planning purchases.</p>
          <p>• Set a realistic savings goal.</p>
          <p>• Review your spending every week.</p>
        </div>
      </article>
    </div>
  </section>
  <footer>MoneyTrack · A beginner web development project · Demo only, not a banking service</footer>
</main>
<script>
const KEY = "moneytrack_demo_transactions_v1";
let transactions = [];
try { transactions = JSON.parse(localStorage.getItem(KEY) || "[]"); if (!Array.isArray(transactions)) transactions=[]; } catch(e) { transactions=[]; }
const money = n => "KSh " + Math.round(n).toLocaleString("en-KE");
const today = new Date();
document.getElementById("today").textContent = today.toLocaleDateString("en-KE",{weekday:"short",day:"numeric",month:"short",year:"numeric"});
function save(){ try { localStorage.setItem(KEY,JSON.stringify(transactions)); } catch(e) {} }
function render(){
  const income=transactions.filter(t=>t.type==="income").reduce((s,t)=>s+t.amount,0);
  const expenses=transactions.filter(t=>t.type==="expense").reduce((s,t)=>s+t.amount,0);
  document.getElementById("balance").textContent=money(income-expenses);
  document.getElementById("income").textContent=money(income);
  document.getElementById("expenses").textContent=money(expenses);
  const list=document.getElementById("transactionList");
  if(!transactions.length){list.innerHTML='<div class="empty">No transactions yet. Add one above to get started.</div>';}
  else{
    list.innerHTML="";
    [...transactions].reverse().forEach(t=>{
      const row=document.createElement("div");row.className="transaction";
      const icon=document.createElement("div");icon.className="tx-icon";icon.textContent=t.type==="income"?"↗":"↘";
      const info=document.createElement("div");info.className="tx-info";
      const title=document.createElement("div");title.className="tx-title";title.textContent=t.description;
      const meta=document.createElement("div");meta.className="tx-meta";meta.textContent=t.category+" · "+t.date;
      info.append(title,meta);
      const right=document.createElement("div");right.className="tx-right";
      const amount=document.createElement("div");amount.className="tx-amount "+(t.type==="income"?"positive":"negative");amount.textContent=(t.type==="income"?"+":"−")+money(t.amount);
      const del=document.createElement("button");del.className="delete";del.textContent="Delete";del.type="button";del.setAttribute("aria-label","Delete "+t.description);
      del.addEventListener("click",()=>{transactions=transactions.filter(x=>x.id!==t.id);save();render();});
      right.append(amount,del);row.append(icon,info,right);list.append(row);
    });
  }
  const categories=["Food","Transport","School","Shopping","Bills","Other"];
  const totals=categories.map(c=>transactions.filter(t=>t.type==="expense"&&t.category===c).reduce((s,t)=>s+t.amount,0));
  const max=Math.max(...totals,1);const chart=document.getElementById("chart");chart.innerHTML="";
  categories.forEach((c,i)=>{const col=document.createElement("div");col.className="bar-col";const bar=document.createElement("div");bar.className="bar";bar.style.height=(totals[i]===0?3:Math.max(7,totals[i]/max*100))+"%";bar.title=c+": "+money(totals[i]);const label=document.createElement("div");label.className="bar-label";label.textContent=c;col.append(bar,label);chart.append(col);});
}
document.getElementById("transactionForm").addEventListener("submit",e=>{
  e.preventDefault();
  const description=document.getElementById("description").value.trim();
  const amount=Number(document.getElementById("amount").value);
  if(!description||!Number.isFinite(amount)||amount<=0){alert("Enter a description and an amount greater than zero.");return;}
  transactions.push({id:Date.now().toString()+Math.random().toString(16).slice(2),description,amount,type:document.getElementById("type").value,category:document.getElementById("category").value,date:new Date().toLocaleDateString("en-KE")});
  save();render();e.target.reset();
});
document.getElementById("clearAll").addEventListener("click",()=>{
  if(!transactions.length)return;
  if(confirm("Delete all transactions saved in this browser?")){transactions=[];save();render();}
});
render();
</script>
</body>
</html>


