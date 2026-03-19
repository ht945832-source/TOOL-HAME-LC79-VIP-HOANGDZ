





    <!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HOANGDZ TOOL - Bitwise Hologram v4.0</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --cyan: #00f2ff;
            --purple: #bc13fe;
            --pink: #ff0055;
            --dark: #020205;
            --glass: rgba(255, 255, 255, 0.05);
            --glass-border: rgba(255, 255, 255, 0.1);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
        }

        body {
            background: var(--dark);
            color: #fff;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            overflow-x: hidden;
            padding: 20px;
        }

        /* Hình nền hiệu ứng lưới điện tử */
        body::before {
            content: "";
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background-image: 
                linear-gradient(rgba(18, 16, 16, 0) 50%, rgba(0, 0, 0, 0.25) 50%),
                linear-gradient(90deg, rgba(255, 0, 0, 0.06), rgba(0, 255, 0, 0.02), rgba(0, 0, 255, 0.06));
            background-size: 100% 4px, 3px 100%;
            pointer-events: none;
            z-index: 1;
        }

        /* Nút Telegram Floating */
        .tele-float {
            position: fixed;
            bottom: 25px;
            right: 25px;
            background: linear-gradient(135deg, #229ED9, #127cb2);
            width: 60px; height: 60px;
            border-radius: 50%;
            display: flex; justify-content: center; align-items: center;
            box-shadow: 0 0 20px rgba(34, 158, 217, 0.6);
            z-index: 9999;
            text-decoration: none;
            transition: 0.3s;
            border: 2px solid #fff;
        }
        .tele-float:hover { transform: scale(1.1) rotate(15deg); }
        .tele-float i { color: white; font-size: 28px; }

        .main-card {
            width: 100%;
            max-width: 900px;
            background: var(--glass);
            backdrop-filter: blur(20px);
            border: 1px solid var(--glass-border);
            border-radius: 30px;
            position: relative;
            z-index: 10;
            overflow: hidden;
            box-shadow: 0 0 50px rgba(0, 0, 0, 0.5);
        }

        /* Viền Neon chạy quanh Card */
        .main-card::after {
            content: "";
            position: absolute;
            top: 0; left: 0; width: 100%; height: 3px;
            background: linear-gradient(90deg, transparent, var(--cyan), var(--purple), transparent);
            animation: lineMove 3s linear infinite;
        }
        @keyframes lineMove {
            0% { transform: translateX(-100%); }
            100% { transform: translateX(100%); }
        }

        .header {
            padding: 30px;
            text-align: center;
            border-bottom: 1px solid var(--glass-border);
        }

        .header h1 {
            font-size: 38px;
            font-weight: 900;
            letter-spacing: 5px;
            background: linear-gradient(to right, #fff, var(--cyan));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            text-transform: uppercase;
        }

        .header span {
            color: #888;
            font-size: 14px;
            letter-spacing: 2px;
        }

        .content {
            padding: 40px;
        }

        .input-box {
            position: relative;
            margin-bottom: 30px;
        }

        input {
            width: 100%;
            padding: 20px;
            background: rgba(0,0,0,0.5);
            border: 1px solid var(--glass-border);
            border-radius: 15px;
            color: var(--cyan);
            font-size: 18px;
            text-align: center;
            outline: none;
            transition: 0.3s;
            font-family: monospace;
        }
        input:focus { border-color: var(--cyan); box-shadow: 0 0 15px rgba(0, 242, 255, 0.2); }

        .btn-group {
            display: grid;
            grid-template-columns: 2fr 1fr;
            gap: 15px;
        }

        .btn {
            padding: 18px;
            border-radius: 15px;
            border: none;
            cursor: pointer;
            font-weight: bold;
            text-transform: uppercase;
            transition: 0.3s;
            display: flex; align-items: center; justify-content: center; gap: 10px;
        }

        .btn-main {
            background: linear-gradient(45deg, var(--cyan), var(--purple));
            color: #000;
            font-size: 18px;
        }
        .btn-main:hover { transform: translateY(-3px); box-shadow: 0 10px 20px rgba(0, 242, 255, 0.4); }

        .btn-sub {
            background: rgba(255,255,255,0.05);
            color: #fff;
            border: 1px solid var(--glass-border);
        }

        /* Result Section */
        .result-wrapper {
            margin-top: 30px;
            display: none;
            animation: slideUp 0.5s ease;
        }
        @keyframes slideUp {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .grid-stats {
            display: grid; grid-template-columns: 1fr 1fr; gap: 20px;
            margin-bottom: 25px;
        }

        .stat-card {
            background: rgba(255,255,255,0.03);
            padding: 20px;
            border-radius: 20px;
            text-align: center;
            border: 1px solid var(--glass-border);
        }

        .stat-val { font-size: 36px; font-weight: 900; }
        .val-t { color: #00ff88; }
        .val-x { color: #ff0055; }

        .big-res {
            background: linear-gradient(145deg, rgba(0,242,255,0.1), rgba(188,19,254,0.1));
            border-radius: 25px;
            padding: 30px;
            text-align: center;
            border: 1px solid var(--cyan);
            margin-bottom: 30px;
        }

        .big-res h2 { font-size: 14px; color: #aaa; margin-bottom: 10px; }
        .big-res .res-text { font-size: 55px; font-weight: 900; letter-spacing: 10px; }

        /* History Table */
        .history {
            background: rgba(0,0,0,0.3);
            border-radius: 20px;
            padding: 20px;
            margin-top: 20px;
        }
        .history h3 { font-size: 14px; color: var(--cyan); margin-bottom: 15px; text-transform: uppercase; }
        table { width: 100%; border-collapse: collapse; }
        th { text-align: left; font-size: 12px; color: #555; padding-bottom: 10px; }
        td { padding: 10px 0; border-top: 1px solid rgba(255,255,255,0.05); font-size: 13px; }
        .badge { padding: 4px 8px; border-radius: 5px; font-weight: bold; font-size: 10px; }
        .bg-t { background: #00ff8822; color: #00ff88; }
        .bg-x { background: #ff005522; color: #ff0055; }

        .footer {
            padding: 25px;
            text-align: center;
            color: #444;
            font-size: 12px;
            border-top: 1px solid var(--glass-border);
        }
        .footer b { color: #777; }

        .loading-screen {
            display: none;
            text-align: center;
            margin: 20px 0;
        }
        .scanner {
            width: 100%; height: 2px;
            background: var(--cyan);
            box-shadow: 0 0 15px var(--cyan);
            animation: scan 1s infinite alternate;
        }
        @keyframes scan {
            from { opacity: 0.2; } to { opacity: 1; }
        }
    </style>
</head>
<body>

    <a href="https://t.me/tranhoang2286" class="tele-float" target="_blank">
        <i class="fab fa-telegram-plane"></i>
    </a>

    <div class="main-card">
        <div class="header">
            <h1>HOANGDZ TOOL</h1>
            <span>PREMIUM BITWISE MD5 ANALYZER</span>
        </div>

        <div class="content">
            <div class="input-box">
                <input type="text" id="md5-input" placeholder="PASTE MD5 HASH HERE..." maxlength="32">
            </div>

            <div class="btn-group">
                <button class="btn btn-main" id="btn-analyze">
                    <i class="fas fa-microchip"></i> PHÂN TÍCH MÃ
                </button>
                <button class="btn btn-sub" id="btn-clear">
                    <i class="fas fa-trash-alt"></i>
                </button>
            </div>

            <div class="loading-screen" id="loader">
                <p style="margin-bottom: 10px; color: var(--cyan); font-size: 12px;">ĐANG TRÍCH XUẤT BITWISE...</p>
                <div class="scanner"></div>
            </div>

            <div class="result-wrapper" id="result-ui">
                <div class="grid-stats">
                    <div class="stat-card">
                        <p style="font-size: 12px; color: #666;">TỈ LỆ TÀI</p>
                        <div class="stat-val val-t" id="val-t">0%</div>
                    </div>
                    <div class="stat-card">
                        <p style="font-size: 12px; color: #666;">TỈ LỆ XỈU</p>
                        <div class="stat-val val-x" id="val-x">0%</div>
                    </div>
                </div>

                <div class="big-res">
                    <h2>KẾT QUẢ KHUYÊN DÙNG</h2>
                    <div class="res-text" id="res-text">...</div>
                </div>

                <div class="history">
                    <h3>Lịch sử phiên</h3>
                    <table>
                        <thead>
                            <tr>
                                <th>MD5 HASH (8 ký tự cuối)</th>
                                <th>DỰ ĐOÁN</th>
                                <th>ĐỘ TIN CẬY</th>
                            </tr>
                        </thead>
                        <tbody id="history-body">
                            </tbody>
                    </table>
                </div>
            </div>
        </div>

        <div class="footer">
            <p>Hệ thống phân tích mã MD5 phiên bản 4.0 - No Re-upload</p>
            <p>© 2026 <b>HOANGDZ TOOL</b> | <b>@tranhoang2286</b></p>
        </div>
    </div>

    <script>
        // --- THUẬT TOÁN GỐC (KHÔNG THAY ĐỔI) ---
        function hammingWeight(str) {
            let count = 0;
            for (let i = 0; i < str.length; i++) {
                const charCode = str.charCodeAt(i);
                count += (charCode & 1) + ((charCode >> 1) & 1) + ((charCode >> 2) & 1) + 
                         ((charCode >> 3) & 1) + ((charCode >> 4) & 1) + ((charCode >> 5) & 1) + 
                         ((charCode >> 6) & 1) + ((charCode >> 7) & 1);
            }
            return count;
        }

        function complexXORChecksum(md5) {
            let checksum = 0;
            for (let i = 0; i < md5.length; i++) {
                const charCode = md5.charCodeAt(i);
                checksum ^= (charCode << (i % 8)) ^ (charCode >> (8 - (i % 8)));
                checksum ^= (checksum << 3) ^ (checksum >> 5);
            }
            return checksum & 0xFF;
        }

        function calculateBitEntropy(md5) {
            let bitCount = md5.length * 8;
            let onesCount = hammingWeight(md5);
            let zerosCount = bitCount - onesCount;
            const p1 = onesCount / bitCount;
            const p0 = zerosCount / bitCount;
            let entropy = 0;
            if (p1 > 0) entropy -= p1 * Math.log2(p1);
            if (p0 > 0) entropy -= p0 * Math.log2(p0);
            return entropy;
        }

        function analyzeBitPatterns(md5) {
            let transitions = 0;
            let prevBit = (md5.charCodeAt(0) & 1);
            for (let i = 1; i < md5.length; i++) {
                const currentBit = (md5.charCodeAt(i) & 1);
                if (prevBit !== currentBit) transitions++;
                prevBit = currentBit;
            }
            return transitions / (md5.length - 1);
        }

        function calculateCertaintyScore(md5) {
            let score = 0;
            const charCounts = {};
            for (let char of md5) charCounts[char] = (charCounts[char] || 0) + 1;
            const maxRepeat = Math.max(...Object.values(charCounts));
            if (maxRepeat >= 8) score += 30;
            if (md5.substr(0, 2) === md5.substr(30, 2)) score += 15;
            return Math.min(100, score);
        }

        function predict(md5) {
            md5 = md5.toUpperCase();
            const cert = calculateCertaintyScore(md5);
            const xor = complexXORChecksum(md5);
            const entropy = calculateBitEntropy(md5);
            const patterns = analyzeBitPatterns(md5);
            
            let combined = ((hammingWeight(md5)/(32*8)) * 0.35) + ((xor/255) * 0.25) + (entropy * 0.25) + (patterns * 0.15);
            const sigmoid = (x) => 1 / (1 + Math.exp(-10 * (x - 0.5)));
            let xiuProb = sigmoid(combined);
            
            if (cert > 50) xiuProb = 0.6 + (xiuProb * 0.3);
            else xiuProb = 0.45 + (xiuProb * 0.1);
            
            xiuProb = Math.round(xiuProb * 100);
            let taiProb = 100 - xiuProb;
            return { tai: taiProb, xiu: xiuProb, res: xiuProb > taiProb ? "XỈU" : "TÀI", acc: Math.min(95, 68 + Math.floor(cert/4)) };
        }

        // --- GIAO DIỆN & LOGIC PHỤ ---
        const btnAnalyze = document.getElementById('btn-analyze');
        const btnClear = document.getElementById('btn-clear');
        const input = document.getElementById('md5-input');
        const loader = document.getElementById('loader');
        const resultUI = document.getElementById('result-ui');
        const historyBody = document.getElementById('history-body');

        btnAnalyze.addEventListener('click', () => {
            const val = input.value.trim();
            if (val.length !== 32) {
                alert("Mã MD5 phải đủ 32 ký tự!");
                return;
            }

            loader.style.display = 'block';
            resultUI.style.display = 'none';

            setTimeout(() => {
                const data = predict(val);
                
                // Hiển thị kết quả
                document.getElementById('val-t').textContent = data.tai + '%';
                document.getElementById('val-x').textContent = data.xiu + '%';
                const textEl = document.getElementById('res-text');
                textEl.textContent = data.res;
                textEl.style.color = data.res === 'TÀI' ? 'var(--cyan)' : 'var(--pink)';
                textEl.style.textShadow = data.res === 'TÀI' ? '0 0 20px rgba(0,242,255,0.5)' : '0 0 20px rgba(255,0,85,0.5)';

                // Thêm vào lịch sử
                const row = `<tr>
                    <td>...${val.substr(24)}</td>
                    <td><span class="badge ${data.res === 'TÀI' ? 'bg-t' : 'bg-x'}">${data.res}</span></td>
                    <td>${data.acc}%</td>
                </tr>`;
                historyBody.insertAdjacentHTML('afterbegin', row);

                loader.style.display = 'none';
                resultUI.style.display = 'block';
            }, 1200);
        });

        btnClear.addEventListener('click', () => {
            input.value = '';
            resultUI.style.display = 'none';
        });
    </script>
</body>
</html>
