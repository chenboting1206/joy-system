<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>佳音英語雲端學院線評自我檢查系統 V7 雲端獨立版</title>
    <style>
        :root {
            --primary-color: #3b82f6;
            --success-color: #10b981;
            --danger-color: #ef4444;
            --bg-color: #f1f5f9;
            --panel-bg: #ffffff;
        }

        body {
            font-family: 'Segoe UI', Microsoft JhengHei, sans-serif;
            background-color: var(--bg-color);
            margin: 0;
            padding: 20px;
            color: #334155;
        }

        /* 🔒 登入區塊樣式 */
        #login-overlay {
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(15, 23, 42, 0.85);
            display: flex;
            justify-content: center;
            align-items: center;
            z-index: 9999;
        }

        .login-box {
            background: white;
            padding: 40px;
            border-radius: 16px;
            box-shadow: 0 10px 25px -5px rgba(0,0,0,0.3);
            text-align: center;
            width: 350px;
        }

        .login-box h2 { color: #1e3a8a; margin-bottom: 20px; }
        .login-box input {
            width: 100%; padding: 12px; margin: 10px 0;
            border: 1px solid #cbd5e1; border-radius: 8px;
            box-sizing: border-box; font-size: 16px;
        }
        .login-box button {
            width: 100%; padding: 12px; margin-top: 15px;
            background: var(--primary-color); color: white;
            border: none; border-radius: 8px; font-size: 16px; cursor: pointer;
        }
        .login-box button:hover { opacity: 0.9; }
        #login-error { color: var(--danger-color); font-size: 14px; margin-top: 10px; display: none; }

        /* 🔄 全域雲端讀取狀態遮罩 */
        #cloud-sync-status {
            position: fixed; top: 20px; right: 20px;
            background: #1e293b; color: white; padding: 10px 20px;
            border-radius: 30px; font-size: 13px; display: none;
            box-shadow: 0 4px 10px rgba(0,0,0,0.2); z-index: 10000;
        }

        /* 🖥️ 主系統區塊樣式 */
        #main-system { display: none; }
        .container { max-width: 1700px; margin: 0 auto; }
        
        header { 
            display: flex; justify-content: space-between; align-items: center;
            margin-bottom: 25px; background: #ffffff; padding: 15px 30px;
            border-radius: 12px; box-shadow: 0 4px 6px -1px rgba(0,0,0,0.05);
        }
        header h1 { color: #1e3a8a; margin: 0 0 5px 0; font-size: 24px; }

        .summary-cards {
            display: grid; grid-template-columns: repeat(4, 1fr);
            gap: 15px; margin-bottom: 25px;
        }

        .card {
            background: var(--panel-bg); padding: 15px; border-radius: 12px;
            box-shadow: 0 4px 6px -1px rgba(0,0,0,0.05); text-align: center;
            border-top: 5px solid var(--primary-color);
        }
        .card.target { border-top-color: #f59e0b; }
        .card.remain { border-top-color: var(--danger-color); }
        .card.other { border-top-color: #8b5cf6; }
        .card h3 { margin: 0 0 5px 0; color: #64748b; font-size: 15px; }
        .card .value { font-size: 28px; font-weight: bold; color: #1e293b; }
        .card input { font-size: 20px; width: 80px; text-align: center; border: 1px solid #cbd5e1; border-radius: 6px; padding: 3px; }

        .main-layout { display: grid; grid-template-columns: 1.25fr 1fr; gap: 25px; }
        .left-column { display: flex; flex-direction: column; gap: 25px; }
        .panel { background: var(--panel-bg); border-radius: 12px; box-shadow: 0 4px 6px -1px rgba(0,0,0,0.05); overflow: hidden; }
        
        .panel-header {
            background: #1e3a8a; color: white; padding: 12px 20px;
            font-weight: bold; font-size: 16px; display: flex;
            justify-content: space-between; align-items: center;
        }

        .btn { background: var(--success-color); color: white; border: none; padding: 6px 12px; border-radius: 6px; cursor: pointer; font-size: 13px; }
        .btn.btn-danger { background: var(--danger-color); }
        .btn.btn-secondary { background: #64748b; }
        .btn:hover { opacity: 0.9; }

        table { width: 100%; border-collapse: collapse; text-align: center; }
        th { background-color: #f8fafc; color: #475569; padding: 10px; font-size: 13px; border-bottom: 2px solid #e2e8f0; }
        td { padding: 8px; border-bottom: 1px solid #e2e8f0; font-size: 13px; }

        input[type="number"], input[type="text"], input[type="datetime-local"] {
            width: 95%; padding: 5px; border: 1px solid #e2e8f0; border-radius: 4px; text-align: center; box-sizing: border-box;
        }
        .short-input { width: 55px !important; display: inline-block; }
        .invalid-score { color: var(--danger-color); font-weight: bold; font-size: 11px; }
        .remain-alert { color: var(--danger-color); animation: pulse 2s infinite; }
        .scroll-container { max-height: 380px; overflow-y: auto; }
        
        .system-actions {
            margin-top: 25px; text-align: center; background: #ffffff;
            padding: 15px; border-radius: 12px; box-shadow: 0 4px 6px -1px rgba(0,0,0,0.05);
        }

        @keyframes pulse { 0% { opacity: 1; } 50% { opacity: 0.5; } 100% { opacity: 1; } }
    </style>
</head>
<body>

<div id="cloud-sync-status">☁️ 雲端連線中...</div>

<div id="login-overlay">
    <div class="login-box">
        <h2>佳音雲端系統登入</h2>
        <input type="text" id="username" placeholder="請輸入學號/帳號">
        <input type="password" id="password" placeholder="請輸入密碼" onkeydown="if(event.key==='Enter') checkLogin()">
        <button id="login-btn" onclick="checkLogin()">驗證登入</button>
        <div id="login-error">帳號或密碼錯誤！</div>
    </div>
</div>

<div id="main-system">
    <div class="container">
        <header>
            <div>
                <h1>佳音英語線評檢查系統 <span id="display-user" style="color: #2563eb; background:#eff6ff; padding:2px 10px; border-radius:6px;"></span> 專屬雲端專區</h1>
                <p style="color: #64748b; margin: 0; font-size: 14px;">☁️ 本版本已與 Google 雲端資料庫無縫連接，所有資料皆即時儲存、互不干涉</p>
            </div>
            <div>
                <button class="btn btn-danger" style="padding: 10px 20px; font-weight: bold;" onclick="logout()">🔒 登出系統</button>
            </div>
        </header>

        <div class="summary-cards">
            <div class="card">
                <h3>BM3 線評有效合計</h3>
                <div class="value" id="total-count">0</div>
            </div>
            <div class="card target">
                <h3>BM3 目標數量</h3>
                <div class="value">
                    <input type="number" id="target-count" value="12" oninput="calculateSummary(); triggerCloudSave();">
                </div>
            </div>
            <div class="card remain">
                <h3>BM3 需再做回數</h3>
                <div class="value" id="remain-count">12</div>
            </div>
            <div class="card other">
                <h3>Typing / Reading+ 總篇數</h3>
                <div class="value">
                    <span id="total-typing">0</span> / <span id="total-reading">0</span>
                </div>
            </div>
        </div>

        <div class="main-layout">
            
            <div class="left-column">
                
                <div class="panel">
                    <div class="panel-header">
                        <span>BM3 線評紀錄 (⚠️ 未滿 80 分不計入數量)</span>
                        <button class="btn" onclick="addBmRow()">＋ 新增 BM3</button>
                    </div>
                    <div class="scroll-container">
                        <table id="bm-table">
                            <thead>
                                <tr>
                                    <th style="width: 10%;">編號</th>
                                    <th style="width: 45%;">日期時間</th>
                                    <th style="width: 20%;">分數</th>
                                    <th style="width: 15%;">計算數量</th>
                                    <th style="width: 10%;">操作</th>
                                </tr>
                            </thead>
                            <tbody id="bm-tbody"></tbody>
                        </table>
                    </div>
                </div>

                <div class="panel">
                    <div class="panel-header" style="background: #2563eb;">
                        <span>💻 Typing 打字紀錄區</span>
                        <button class="btn" style="background: #1d4ed8;" onclick="addTypingRow()">＋ 新增 Typing</button>
                    </div>
                    <div class="scroll-container">
                        <table id="typing-table">
                            <thead>
                                <tr>
                                    <th style="width: 25%;">組別 (Group)</th>
                                    <th style="width: 40%;">日期時間</th>
                                    <th style="width: 20%;">成績 (對 / 總題)</th>
                                    <th style="width: 15%;">正確率</th>
                                    <th style="width: 10%;">操作</th>
                                </tr>
                            </thead>
                            <tbody id="typing-tbody"></tbody>
                        </table>
                    </div>
                </div>

                <div class="panel">
                    <div class="panel-header" style="background: #ca8a04;">
                        <span>📖 Reading+ 閱讀紀錄區</span>
                        <button class="btn" style="background: #a16207;" onclick="addReadingRow()">＋ 新增 Reading+</button>
                    </div>
                    <div class="scroll-container">
                        <table id="reading-table">
                            <thead>
                                <tr>
                                    <th style="width: 50%;">測驗日期</th>
                                    <th style="width: 35%;">分數 (Score)</th>
                                    <th style="width: 15%;">操作</th>
                                </tr>
                            </thead>
                            <tbody id="reading-tbody"></tbody>
                        </table>
                    </div>
                </div>

            </div>

            <div class="panel">
                <div class="panel-header" style="background: #1e3a8a;">
                    <span>JOY TALK 等第紀錄表 (輸入: A++, A+, A, A-, B+, B, B-, C)</span>
                </div>
                <div class="scroll-container" style="max-height: 1020px;">
                    <table>
                        <thead>
                            <tr>
                                <th style="width: 15%;">單元</th>
                                <th>VOC</th>
                                <th>PATT</th>
                                <th>VC</th>
                                <th>ORAL</th>
                                <th style="width: 22%; background: #eff6ff;">AVERAGE</th>
                            </tr>
                        </thead>
                        <tbody id="joy-talk-tbody"></tbody>
                    </table>
                </div>
            </div>

        </div>

        <div class="system-actions">
            <button class="btn btn-secondary" onclick="exportData()">💾 匯出手動離線備份 (.json)</button>
        </div>
    </div>
</div>

<script>
    // 🔗 已成功寫入你的 Google Apps Script 網頁應用程式 URL
    const GAS_WEB_APP_URL = "https://script.google.com/macros/s/AKfycbwvEykO1hV6yz3OSycFQXPx7WgPdCIW5H0-ClzWQ9u9pv5Cj92hF1VWNA7z955rRmy9iw/exec";

    let currentUsername = "";
    let saveTimeout = null;

    // 檢查 Session
    window.onload = function() {
        initJoyTalkTable();
        var savedUser = sessionStorage.getItem('joy_cloud_user');
        if (savedUser) {
            currentUsername = savedUser;
            showSystem();
        }
    };

    // 呼叫雲端 API
    async function callCloud(action, payload = {}) {
        showStatus("☁️ 雲端同步中...");
        payload.action = action;
        payload.username = currentUsername;
        
        try {
            let response = await fetch(GAS_WEB_APP_URL, {
                method: 'POST',
                body: JSON.stringify(payload)
            });
            let result = await response.json();
            hideStatus();
            return result;
        } catch (err) {
            showStatus("❌ 雲端連線失敗，請檢查網路！", true);
            return { success: false, message: err.toString() };
        }
    }

    function showStatus(text, isError=false) {
        let el = document.getElementById('cloud-sync-status');
        el.innerText = text;
        el.style.background = isError ? '#ef4444' : '#1e293b';
        el.style.display = 'block';
    }
    function hideStatus() {
        document.getElementById('cloud-sync-status').style.display = 'none';
    }

    // 登入
    async function checkLogin() {
        let u = document.getElementById('username').value.trim();
        let p = document.getElementById('password').value.trim();
        if(!u || !p) return;
        
        let btn = document.getElementById('login-btn');
        btn.innerText = "驗證中..."; btn.disabled = true;
        
        currentUsername = u;
        let res = await callCloud("login", { username: u, password: p });
        
        if(res && res.success) {
            sessionStorage.setItem('joy_cloud_user', u);
            document.getElementById('login-error').style.display = 'none';
            showSystem();
        } else {
            document.getElementById('login-error').style.display = 'block';
            btn.innerText = "驗證登入"; btn.disabled = false;
        }
    }

    function logout() {
        sessionStorage.removeItem('joy_cloud_user');
        document.getElementById('main-system').style.display = 'none';
        document.getElementById('login-overlay').style.display = 'flex';
        document.getElementById('password').value = '';
        document.getElementById('login-btn').innerText = "驗證登入";
        document.getElementById('login-btn').disabled = false;
    }

    async function showSystem() {
        document.getElementById('login-overlay').style.display = 'none';
        document.getElementById('main-system').style.display = 'block';
        document.getElementById('display-user').innerText = currentUsername;
        
        // 抓取此學生的雲端進度
        let res = await callCloud("getData");
        if(res && res.success && res.data) {
            renderDataToSystem(res.data);
        } else {
            // 第一次登入全新帳號，載入空白或預設值
            document.getElementById('bm-tbody').innerHTML = '';
            document.getElementById('typing-tbody').innerHTML = '';
            document.getElementById('reading-tbody').innerHTML = '';
            clearJoyTalkTable();
            addBmRow('2026-05-10T11:25', '100');
        }
    }

    // 防抖動自動儲存 (打字完停頓 1.2 秒自動上傳雲端)
    function triggerCloudSave() {
        if(saveTimeout) clearTimeout(saveTimeout);
        saveTimeout = setTimeout(async () => {
            let data = grabCurrentData();
            await callCloud("saveData", { data: data });
        }, 1200);
    }

    // 等第分數映射與 JoyTalk 初始化
    const gradeToScore = { 'A++': 100, 'A+': 95, 'A': 90, 'A-': 85, 'B+': 80, 'B': 75, 'B-': 70, 'C': 60 };
    function scoreToGrade(score) {
        if (score >= 97.5) return 'A++'; if (score >= 92.5) return 'A+'; if (score >= 87.5) return 'A';
        if (score >= 82.5) return 'A-'; if (score >= 77.5) return 'B+'; if (score >= 72.5) return 'B';
        if (score >= 65) return 'B-'; return 'C';
    }

    function initJoyTalkTable() {
        const tbody = document.getElementById('joy-talk-tbody'); tbody.innerHTML = '';
        for (let i = 1; i <= 16; i++) {
            let tr = document.createElement('tr');
            tr.innerHTML = `
                <td><b>Unit ${i}</b></td>
                <td><input type="text" class="jt-input row-${i}" placeholder="等第" oninput="calcJoyTalkAvg(${i}); triggerCloudSave();"></td>
                <td><input type="text" class="jt-input row-${i}" placeholder="等第" oninput="calcJoyTalkAvg(${i}); triggerCloudSave();"></td>
                <td><input type="text" class="jt-input row-${i}" placeholder="等第" oninput="calcJoyTalkAvg(${i}); triggerCloudSave();"></td>
                <td><input type="text" class="jt-input row-${i}" placeholder="等第" oninput="calcJoyTalkAvg(${i}); triggerCloudSave();"></td>
                <td id="avg-${i}" style="font-weight: bold; color: #1e3a8a; background: #f8fafc;">-</td>
            `;
            tbody.appendChild(tr);
        }
    }
    function clearJoyTalkTable() {
        for(let i=1; i<=16; i++) {
            document.querySelectorAll(`.row-${i}`).forEach(inp => inp.value = '');
            document.getElementById(`avg-${i}`).innerText = '-';
        }
    }

    function getNowTimeString() {
        const now = new Date(); now.setMinutes(now.getMinutes() - now.getTimezoneOffset());
        return now.toISOString().slice(0,16);
    }

    function addBmRow(time='', score='') {
        const tbody = document.getElementById('bm-tbody'); const tr = document.createElement('tr');
        tr.innerHTML = `
            <td class="bm-index"></td>
            <td><input type="datetime-local" value="${time || getNowTimeString()}" oninput="triggerCloudSave()"></td>
            <td><input type="number" placeholder="分數" class="bm-score" value="${score}" oninput="calculateSummary(); triggerCloudSave();"></td>
            <td class="bm-qty">1</td>
            <td><button class="btn btn-danger" onclick="deleteRow(this)">❌</button></td>
        `;
        tbody.appendChild(tr); calculateSummary(); triggerCloudSave();
    }

    function addTypingRow(group='', time='', correct='', total='') {
        const tbody = document.getElementById('typing-tbody'); const tr = document.createElement('tr');
        tr.className = 'typing-row';
        tr.innerHTML = `
            <td><input type="text" placeholder="例如: Group 1" value="${group}" oninput="triggerCloudSave()"></td>
            <td><input type="datetime-local" value="${time || getNowTimeString()}" oninput="triggerCloudSave()"></td>
            <td>
                <input type="number" placeholder="對" class="short-input typing-correct" value="${correct}" oninput="calcTypingAcc(this); triggerCloudSave();"> / 
                <input type="number" placeholder="總" class="short-input typing-total" value="${total}" oninput="calcTypingAcc(this); triggerCloudSave();">
            </td>
            <td class="typing-acc" style="font-weight:bold; color:#2563eb;">-</td>
            <td><button class="btn btn-danger" onclick="deleteRow(this)">❌</button></td>
        `;
        tbody.appendChild(tr); if(correct && total) calcTypingAcc(tr.querySelector('.typing-correct'));
        calculateSummary(); triggerCloudSave();
    }

    function addReadingRow(time='', score='') {
        const tbody = document.getElementById('reading-tbody'); const tr = document.createElement('tr');
        tr.className = 'reading-row';
        tr.innerHTML = `
            <td><input type="datetime-local" value="${time || getNowTimeString()}" oninput="triggerCloudSave()"></td>
            <td><input type="number" placeholder="Score" class="reading-score" value="${score}" oninput="triggerCloudSave()"></td>
            <td><button class="btn btn-danger" onclick="deleteRow(this)">❌</button></td>
        `;
        tbody.appendChild(tr); calculateSummary(); triggerCloudSave();
    }

    function calcTypingAcc(input) {
        const tr = input.closest('tr');
        const correct = parseFloat(tr.querySelector('.typing-correct').value);
        const total = parseFloat(tr.querySelector('.typing-total').value);
        const accCell = tr.querySelector('.typing-acc');
        if(!isNaN(correct) && !isNaN(total) && total > 0) {
            accCell.innerText = ((correct / total) * 100).toFixed(0) + '%';
        } else { accCell.innerText = '-'; }
    }

    function deleteRow(btn) { btn.closest('tr').remove(); calculateSummary(); triggerCloudSave(); }

    function calculateSummary() {
        const bmRows = document.querySelectorAll('#bm-tbody tr'); let totalValidBm = 0;
        bmRows.forEach((row, idx) => {
            row.querySelector('.bm-index').innerText = idx + 1;
            const score = parseFloat(row.querySelector('.bm-score').value); const qtyCell = row.querySelector('.bm-qty');
            if (isNaN(score)) { qtyCell.innerText = '1'; totalValidBm++; } 
            else if (score < 80) { qtyCell.innerHTML = '<span class="invalid-score">0 (＜80)</span>'; } 
            else { qtyCell.innerText = '1'; totalValidBm++; }
        });
        document.getElementById('total-count').innerText = totalValidBm;
        const target = parseInt(document.getElementById('target-count').value) || 0;
        const remain = target - totalValidBm; const remainEl = document.getElementById('remain-count');
        remainEl.innerText = remain < 0 ? 0 : remain;
        if (remain > 0) remainEl.classList.add('remain-alert'); else remainEl.classList.remove('remain-alert');

        document.getElementById('total-typing').innerText = document.querySelectorAll('#typing-tbody tr').length;
        document.getElementById('total-reading').innerText = document.querySelectorAll('#reading-tbody tr').length;
    }

    function calcJoyTalkAvg(rowNum) {
        const inputs = document.querySelectorAll(`.row-${rowNum}`); let sumScore = 0; let count = 0;
        inputs.forEach(input => {
            let grade = input.value.trim().toUpperCase();
            if (gradeToScore[grade] !== undefined) { sumScore += gradeToScore[grade]; count++; }
        });
        const avgCell = document.getElementById(`avg-${rowNum}`);
        if (count > 0) {
            let avg = sumScore / count; avgCell.innerText = `${scoreToGrade(avg)} (${avg.toFixed(0)}分)`;
        } else { avgCell.innerText = '-'; }
    }

    function grabCurrentData() {
        const data = { targetCount: document.getElementById('target-count').value, bmData: [], typingData: [], readingData: [], joyTalkData: {} };
        document.querySelectorAll('#bm-tbody tr').forEach(row => {
            data.bmData.push({ time: row.querySelectorAll('input')[0].value, score: row.querySelectorAll('input')[1].value });
        });
        document.querySelectorAll('#typing-tbody tr').forEach(row => {
            data.typingData.push({ group: row.querySelectorAll('input')[0].value, time: row.querySelectorAll('input')[1].value, correct: row.querySelector('.typing-correct').value, total: row.querySelector('.typing-total').value });
        });
        document.querySelectorAll('#reading-tbody tr').forEach(row => {
            data.readingData.push({ time: row.querySelectorAll('input')[0].value, score: row.querySelector('.reading-score').value });
        });
        for (let i = 1; i <= 16; i++) { data.joyTalkData[i] = Array.from(document.querySelectorAll(`.row-${i}`)).map(inp => inp.value); }
        return data;
    }

    function renderDataToSystem(data) {
        document.getElementById('target-count').value = data.targetCount || 12;
        const bmTbody = document.getElementById('bm-tbody'); bmTbody.innerHTML = '';
        if(data.bmData) data.bmData.forEach(item => addBmRow(item.time, item.score));
        const typingTbody = document.getElementById('typing-tbody'); typingTbody.innerHTML = '';
        if(data.typingData) data.typingData.forEach(item => addTypingRow(item.group, item.time, item.correct, item.total));
        const readingTbody = document.getElementById('reading-tbody'); readingTbody.innerHTML = '';
        if(data.readingData) data.readingData.forEach(item => addReadingRow(item.time, item.score));
        if(data.joyTalkData) {
            for (let i = 1; i <= 16; i++) {
                if (data.joyTalkData[i]) {
                    const inputs = document.querySelectorAll(`.row-${i}`);
                    inputs.forEach((inp, idx) => { inp.value = data.joyTalkData[i][idx] || ''; });
                    calcJoyTalkAvg(i);
                }
            }
        }
        calculateSummary();
    }

    function exportData() {
        const data = grabCurrentData();
        const blob = new Blob([JSON.stringify(data, null, 2)], { type: 'application/json' });
        const a = document.createElement('a'); a.href = URL.createObjectURL(blob);
        a.download = `JoyCloud_${currentUsername}_Backup_${new Date().toISOString().slice(0,10)}.json`; a.click();
    }
</script>

</body>
</html>
