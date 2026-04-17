<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>デジタル肩たたき券 Pro</title>
    <style>
        :root { --primary: #ff69b4; --bg: #fdf5e6; }
        body { font-family: 'Helvetica Neue', Arial, sans-serif; text-align: center; background: var(--bg); padding: 20px; color: #333; }
        .card { background: white; border: 2px dashed var(--primary); border-radius: 15px; padding: 20px; max-width: 450px; margin: 20px auto; box-shadow: 0 4px 6px rgba(0,0,0,0.1); }
        input { margin: 8px 0; padding: 10px; border-radius: 8px; border: 1px solid #ddd; width: 80%; box-sizing: border-box; }
        button { background: var(--primary); color: white; border: none; padding: 12px 24px; border-radius: 25px; cursor: pointer; font-weight: bold; transition: 0.3s; margin-top: 10px; }
        button:hover { opacity: 0.8; transform: scale(1.05); }
        button:disabled { background: #ccc; cursor: not-allowed; }
        .code-box { background: #f0f0f0; padding: 15px; word-break: break-all; margin-top: 15px; font-family: monospace; border-radius: 8px; font-size: 0.9em; }
        .label { font-size: 0.8em; color: #666; text-align: left; width: 80%; margin: 0 auto; display: block; }
        hr { border: 0; border-top: 1px solid #eee; margin: 20px 0; }
    </style>
</head>
<body>

    <h1>💝 デジタル肩たたき券</h1>

    <div class="card">
        <h3>🎫 券を新しく作る</h3>
        <span class="label">お名前</span>
        <input type="text" id="genName" placeholder="例：お母さん">
        <span class="label">回数</span>
        <input type="number" id="genCount" value="5" min="1">
        <span class="label">有効期限</span>
        <input type="date" id="genDate">
        <span class="label">パスコード（数字4桁など）</span>
        <input type="password" id="genPass" placeholder="使う時に必要です">
        <br>
        <button onclick="generateTicket()">認証コードを生成する</button>
        
        <div id="resultArea" style="display:none;">
            <p style="font-size: 0.8em; color: var(--primary);">↓このコードをコピーして相手に送ってね</p>
            <div id="resultCode" class="code-box"></div>
        </div>
    </div>

    <div class="card">
        <h3>✨ 券を登録・使用する</h3>
        <input type="text" id="valCode" placeholder="認証コードを貼り付け">
        <input type="password" id="valPass" placeholder="パスコードを入力">
        <br>
        <button onclick="validateTicket()">認証して登録</button>
        
        <hr>
        
        <div id="statusArea" style="display:none;">
            <h2 id="infoName" style="color: var(--primary); margin-bottom: 5px;"></h2>
            <p id="infoExpiry" style="font-size: 0.9em; margin-top: 0;"></p>
            <div style="font-size: 1.5em; margin: 20px 0;">
                残り：<span id="infoCount" style="font-weight: bold; color: red;"></span> 回
            </div>
            <button onclick="useTicket()" id="useBtn">肩をたたいて回数を減らす</button>
            <p style="font-size: 0.7em; color: #999;">※データはこのブラウザに保存されます</p>
        </div>
    </div>

    <script>
        // 今日の日付を期限のデフォルトに設定
        document.getElementById('genDate').valueAsDate = new Date(new Date().getFullYear(), new Date().getMonth() + 1, new Date().getDate());

        // --- 発行機能 ---
        function generateTicket() {
            const name = document.getElementById('genName').value;
            const count = document.getElementById('genCount').value;
            const expiry = document.getElementById('genDate').value;
            const pass = document.getElementById('genPass').value;
            
            if(!name || !count || !expiry || !pass) return alert("すべての項目を入力してください");

            // 形式: 名前|回数|期限|パスコード
            const rawData = `${name}|${count}|${expiry}|${pass}`;
            const encoded = btoa(unescape(encodeURIComponent(rawData)));
            
            document.getElementById('resultCode').innerText = encoded;
            document.getElementById('resultArea').style.display = 'block';
        }

        // --- 認証・保存機能 ---
        let activeTicket = null;

        // ページ読み込み時に保存された券があるか確認
        window.onload = () => {
            const saved = localStorage.getItem('active_katataki');
            if (saved) {
                activeTicket = JSON.parse(saved);
                updateDisplay();
            }
        };

        function validateTicket() {
            const code = document.getElementById('valCode').value;
            const inputPass = document.getElementById('valPass').value;

            try {
                const decoded = decodeURIComponent(escape(atob(code)));
                const [name, count, expiry, pass] = decoded.split('|');

                if (inputPass !== pass) return alert("パスコードが違います！");

                // ローカルストレージに保存するオブジェクト作成
                activeTicket = { 
                    name, 
                    count: parseInt(count), 
                    expiry, 
                    pass,
                    code // 元のコードをキーとして保持
                };
                
                saveAndRefresh();
                alert("券を登録しました！");
            } catch (e) {
                alert("正しい認証コードを入力してください");
            }
        }

        function useTicket() {
            if (!activeTicket || activeTicket.count <= 0) return;
            
            // 期限チェック
            const today = new Date().toISOString().split('T')[0];
            if (today > activeTicket.expiry) {
                return alert("有効期限が切れています…！");
            }

            activeTicket.count--;
            saveAndRefresh();
            alert("トントン！1回分使いました。");
        }

        function saveAndRefresh() {
            localStorage.setItem('active_katataki', JSON.stringify(activeTicket));
            updateDisplay();
        }

        function updateDisplay() {
            if (!activeTicket) return;
            
            document.getElementById('statusArea').style.display = 'block';
            document.getElementById('infoName').innerText = `${activeTicket.name} 様の肩たたき券`;
            document.getElementById('infoCount').innerText = activeTicket.count;
            document.getElementById('infoExpiry').innerText = `有効期限: ${activeTicket.expiry}`;
            
            const btn = document.getElementById('useBtn');
            const today = new Date().toISOString().split('T')[0];
            
            if (activeTicket.count <= 0 || today > activeTicket.expiry) {
                btn.disabled = true;
                btn.innerText = "もう使えません";
            } else {
                btn.disabled = false;
                btn.innerText = "肩をたたいて回数を減らす";
            }
        }
    </script>
</body>
</html>
