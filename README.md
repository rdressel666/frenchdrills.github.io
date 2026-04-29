<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>French Master v1.0</title>
    <style>
        html, body { margin: 0; padding: 0; min-height: 100%; background: #f0f2f5; overflow-x: hidden; -webkit-overflow-scrolling: touch; }
        body { font-family: -apple-system, sans-serif; display: flex; flex-direction: column; align-items: center; }
        .card { background: white; width: 100%; max-width: 500px; margin-top: 20px; padding: 10px; box-sizing: border-box; border-radius: 15px; box-shadow: 0 4px 12px rgba(0,0,0,0.1); }
        .top-row { display: flex; justify-content: space-between; align-items: center; margin-bottom: 8px; }
        .header-box { display: flex; align-items: baseline; justify-content: center; gap: 8px; }
        #pLabel { color: #002395; font-size: 1.1rem; font-weight: bold; text-transform: uppercase; }
        h1 { margin: 0; font-size: 2.3rem; line-height: 1; color: #1a1a1a; }
        #mLabel { color: #ed2939; font-weight: bold; font-size: 1.1rem; font-style: italic; margin-bottom: 5px; text-align: center; }
        input { width: 100%; padding: 12px; margin: 5px 0; border: 3px solid #ddd; border-radius: 10px; font-size: 1.6rem; text-align: center; outline: none; box-sizing: border-box; -webkit-appearance: none; }
        .accent-bar { display: flex; justify-content: center; gap: 5px; margin: 5px 0; flex-wrap: wrap; }
        .accent-btn { padding: 10px; border: 1px solid #ccc; border-radius: 8px; background: white; font-size: 1.3rem; min-width: 44px; touch-action: manipulation; }
        .btn-main { width: 100%; padding: 16px; background: #002395; color: white; border: none; border-radius: 12px; font-size: 1.5rem; font-weight: bold; margin-top: 5px; touch-action: manipulation; }
        .feedback { font-weight: bold; min-height: 25px; font-size: 1.1rem; margin: 4px 0; text-align: center; }
        .tab-btn { padding: 8px 12px; border: none; background: #ccc; border-radius: 8px; font-weight: bold; font-size: 0.9rem; }
        .active-tab { background: #002395; color: white; }
    </style>
</head>
<body onclick="forceFocus()">

<div class="card">
    <div class="top-row">
        <div>
            <button id="t1" class="tab-btn active-tab" onclick="showDrill()">Drill</button>
            <button id="t2" class="tab-btn" onclick="showRef()">List</button>
        </div>
        <select id="tenseSelect" onchange="resetTask()" style="padding:5px; font-size: 0.9rem; border-radius: 6px;">
            <option value="present">Présent</option>
            <option value="passe_compose">Passé Composé</option>
            <option value="imparfait">Imparfait</option>
        </select>
    </div>

    <div id="drillBox">
        <div class="header-box"><div id="pLabel">...</div><h1 id="vLabel">---</h1></div>
        <div id="mLabel">---</div>
        <div id="feedback" class="feedback"></div>
        <input type="text" id="userInput" autocomplete="off" autocapitalize="none" spellcheck="false" placeholder="Tapez ici...">
        
        <div class="accent-bar">
            <button type="button" class="accent-btn" onclick="addAcc('é')">é</button>
            <button type="button" class="accent-btn" onclick="addAcc('à')">à</button>
            <button type="button" class="accent-btn" onclick="addAcc('è')">è</button>
            <button type="button" class="accent-btn" onclick="addAcc('ê')">ê</button>
            <button type="button" class="accent-btn" onclick="addAcc('ç')">ç</button>
            <button type="button" class="accent-btn" onclick="addAcc('î')">î</button>
            <button type="button" class="accent-btn" onclick="addAcc('ô')">ô</button>
            <button type="button" class="accent-btn" onclick="addAcc('û')">û</button>
        </div>

        <button class="btn-main" id="mainBtn" onclick="doAction()">Vérifier</button>
    </div>

    <div id="refBox" style="display:none;">
        <select id="vSelect" onchange="updateTable()" style="width:100%; padding:10px; border-radius: 8px; font-size: 1rem;"></select>
        <div style="overflow-y:auto; margin-top:10px; max-height: 350px;">
            <table style="width:100%; border-collapse:collapse; font-size:0.9rem; text-align:left;">
                <thead><tr style="background:#eee;"><th>Sujet</th><th>Près</th><th>P.C.</th><th>Imp</th></tr></thead>
                <tbody id="rt"></tbody>
            </table>
        </div>
    </div>
</div>

<script>
    var rawVerbs = [
        {inf:"Parler", eng:"speak", type:"reg", group:"er", p_part:"parlé"},
        {inf:"Finir", eng:"finish", type:"reg", group:"ir", p_part:"fini"},
        {inf:"Vendre", eng:"sell", type:"reg", group:"re", p_part:"vendu"},
        {inf:"Manger", eng:"eat", type:"g_er", group:"er", p_part:"mangé"},
        {inf:"Lancer", eng:"throw", type:"c_er", group:"er", p_part:"lancé"},
        {inf:"Être", eng:"be", type:"ir", p_part:"été", present:["suis","es","est","sommes","êtes","sont"], imp_stem:"ét"},
        {inf:"Avoir", eng:"have", type:"ir", p_part:"eu", present:["ai","as","a","avons","avez","ont"], imp_stem:"av"},
        {inf:"Aller", eng:"go", type:"ir", p_part:"allé", present:["vais","vas","va","allons","allez","vont"], imp_stem:"all"},
        {inf:"Faire", eng:"do", type:"ir", p_part:"fait", present:["fais","fais","fait","faisons","faites","font"], imp_stem:"fais"},
        {inf:"Pouvoir", eng:"can", type:"ir", p_part:"pu", present:["peux","peux","peut","pouvons","pouvez","peuvent"], imp_stem:"pouv"},
        {inf:"Vouloir", eng:"want", type:"ir", p_part:"voulu", present:["veux","veux","veut","voulons","voulez","veulent"], imp_stem:"voul"}
    ];

    var verbs = rawVerbs.sort((a,b) => a.inf.localeCompare(b.inf));
    var sujets = [{it:"Je",en:"I"},{it:"Tu",en:"You"},{it:"Il/Elle",en:"He/She"},{it:"Nous",en:"We"},{it:"Vous",en:"You (pl)"},{it:"Ils/Elles",en:"They"}];
    
    function getConj(v, si, tn) {
        if (tn === 'present') {
            if (v.type === 'ir') return v.present[si];
            let s = v.inf.slice(0, -2);
            if (v.group === 'er') {
                let endings = ["e","es","e","ons","ez","ent"];
                let res = s + endings[si];
                if (v.type === 'g_er' && si === 3) res = s + "eons";
                if (v.type === 'c_er' && si === 3) res = s.slice(0,-1) + "çons";
                return res;
            }
            if (v.group === 'ir') {
                let endings = ["is","is","it","issons","issez","issent"];
                return s + endings[si];
            }
            if (v.group === 're') {
                let endings = ["s","s","","ons","ez","ent"];
                return s + endings[si];
            }
        }
        if (tn === 'passe_compose') {
            let aux = (v.inf === "Aller" || v.inf === "Être") ? ["suis","es","est","sommes","êtes","sont"] : ["ai","as","a","avons","avez","ont"];
            return aux[si] + " " + v.p_part;
        }
        if (tn === 'imparfait') {
            let stem = v.imp_stem || v.inf.slice(0, -2);
            if (v.group === 'ir' && v.type !== 'ir') stem += "iss";
            let endings = ["ais","ais","ait","ions","iez","aient"];
            return stem + endings[si];
        }
    }

    var task = null, wait = false;
    var inputEl = document.getElementById('userInput');

    function forceFocus() { if(!wait) inputEl.focus(); }

    function resetTask() {
        wait = false;
        let tn = document.getElementById('tenseSelect').value;
        let v = verbs[Math.floor(Math.random() * verbs.length)];
        let si = Math.floor(Math.random() * 6);
        task = { ans: getConj(v, si, tn).toLowerCase() };
        document.getElementById('pLabel').innerText = sujets[si].it;
        document.getElementById('vLabel').innerText = v.inf;
        document.getElementById('mLabel').innerText = '"' + sujets[si].en + " " + v.eng + '"';
        inputEl.value = ""; inputEl.readOnly = false; inputEl.style.background = "white";
        document.getElementById('feedback').innerText = ""; document.getElementById('mainBtn').innerText = "Vérifier";
        setTimeout(forceFocus, 50);
    }

    function doAction() {
        if (wait) { resetTask(); return; }
        let inp = inputEl.value.toLowerCase().trim();
        if (inp === task.ans || (sujets[0].it === "Je" && inp === task.ans.replace(/^j'/, ""))) {
            document.getElementById('feedback').innerHTML = "<span style='color:green'>Bon travail! ✅</span>";
            setTimeout(resetTask, 500);
        } else {
            document.getElementById('feedback').innerHTML = "Non: <b style='color:#ed2939'>" + task.ans + "</b>";
            inputEl.readOnly = true; inputEl.style.background = "#ffd6d6";
            document.getElementById('mainBtn').innerText = "Suivant";
            wait = true;
        }
    }

    function showDrill() { document.getElementById('drillBox').style.display = 'block'; document.getElementById('refBox').style.display = 'none'; document.getElementById('t1').className = "tab-btn active-tab"; document.getElementById('t2').className = "tab-btn"; forceFocus(); }
    function showRef() { document.getElementById('drillBox').style.display = 'none'; document.getElementById('refBox').style.display = 'block'; document.getElementById('t1').className = "tab-btn"; document.getElementById('t2').className = "tab-btn active-tab"; updateTable(); }

    function updateTable() {
        let v = verbs[document.getElementById('vSelect').value], h = "";
        for(let i=0; i<6; i++) { h += "<tr><td><b>" + sujets[i].it + "</b></td>" + "<td>" + getConj(v,i,'present') + "</td>" + "<td>" + getConj(v,i,'passe_compose') + "</td>" + "<td>" + getConj(v,i,'imparfait') + "</td></tr>"; }
        document.getElementById('rt').innerHTML = h;
    }

    let vs = document.getElementById('vSelect');
    verbs.forEach((v, i) => { let o = document.createElement('option'); o.value = i; o.innerText = v.inf + " (" + v.eng + ")"; vs.appendChild(o); });
    document.addEventListener('keydown', (e) => { if(e.keyCode === 13) doAction(); });
    resetTask();
</script>
</body>
</html>
