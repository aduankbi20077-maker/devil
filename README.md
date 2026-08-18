<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Devil 366 · Bảng Giá Bot</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: #0a0e1a;
            color: #fff;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .container {
            max-width: 1000px;
            width: 100%;
        }

        .header {
            text-align: center;
            margin-bottom: 40px;
        }

        .header h1 {
            font-size: 2.8rem;
            font-weight: 900;
            background: linear-gradient(135deg, #f7971e, #ffd200);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            letter-spacing: 2px;
        }

        .header p {
            color: #8892b0;
            font-size: 1rem;
            margin-top: 5px;
            letter-spacing: 2px;
        }

        .header .badge {
            display: inline-block;
            background: rgba(247, 151, 30, 0.15);
            border: 1px solid rgba(247, 151, 30, 0.3);
            color: #ffd200;
            padding: 5px 20px;
            border-radius: 20px;
            font-size: 0.8rem;
            margin-top: 10px;
        }

        .pricing-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 25px;
        }

        .pricing-card {
            background: rgba(255, 255, 255, 0.03);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.06);
            border-radius: 24px;
            padding: 35px 25px;
            text-align: center;
            transition: all 0.4s ease;
            position: relative;
            overflow: hidden;
        }

        .pricing-card:hover {
            transform: translateY(-10px);
            border-color: rgba(247, 151, 30, 0.3);
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.5);
        }

        .pricing-card.vip-card {
            border-color: #f7971e;
            background: rgba(247, 151, 30, 0.05);
        }

        .pricing-card .icon {
            font-size: 3rem;
            margin-bottom: 10px;
        }

        .pricing-card .plan-name {
            font-size: 1.6rem;
            font-weight: 700;
            margin-bottom: 5px;
        }

        .pricing-card .plan-name.vip-name {
            color: #ffd200;
        }

        .pricing-card .plan-desc {
            color: #8892b0;
            font-size: 0.85rem;
            margin-bottom: 10px;
        }

        .pricing-card .price {
            font-size: 3rem;
            font-weight: 900;
            color: #ffd200;
            margin-bottom: 5px;
        }

        .pricing-card .price span {
            font-size: 1rem;
            font-weight: 400;
            color: #8892b0;
        }

        /* SELECT MENU */
        .select-group {
            margin: 15px 0;
            text-align: left;
        }

        .select-group label {
            color: #8892b0;
            font-size: 0.8rem;
            display: block;
            margin-bottom: 5px;
        }

        .select-group select {
            width: 100%;
            padding: 12px 15px;
            border-radius: 12px;
            border: 1px solid rgba(255, 255, 255, 0.1);
            background: rgba(255, 255, 255, 0.05);
            color: #fff;
            font-size: 0.95rem;
            cursor: pointer;
            transition: 0.3s;
            appearance: none;
            background-image: url("data:image/svg+xml;charset=UTF-8,%3csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='%238892b0' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'%3e%3cpolyline points='6 9 12 15 18 9'%3e%3c/polyline%3e%3c/svg%3e");
            background-repeat: no-repeat;
            background-position: right 15px center;
            background-size: 16px;
        }

        .select-group select:focus {
            outline: none;
            border-color: #f7971e;
        }

        .select-group select option {
            background: #1a1a2e;
            color: #fff;
        }

        .btn-buy {
            display: inline-block;
            padding: 14px 30px;
            border-radius: 12px;
            font-weight: 700;
            font-size: 1rem;
            transition: all 0.3s ease;
            cursor: pointer;
            border: none;
            background: linear-gradient(135deg, #f7971e, #ffd200);
            color: #0a0e1a;
            width: 100%;
            margin-top: 5px;
        }

        .btn-buy:hover {
            transform: scale(1.02);
            box-shadow: 0 10px 40px rgba(247, 151, 30, 0.3);
        }

        .btn-buy.vip-btn {
            background: linear-gradient(135deg, #f7971e, #ff6b00);
        }

        /* POPUP */
        .popup-overlay {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.8);
            backdrop-filter: blur(10px);
            z-index: 9999;
            justify-content: center;
            align-items: center;
        }

        .popup-overlay.active {
            display: flex;
        }

        .popup {
            background: linear-gradient(135deg, #1e293b, #0f172a);
            border: 1px solid #f7971e;
            border-radius: 24px;
            padding: 40px 35px;
            max-width: 420px;
            width: 90%;
            text-align: center;
            animation: popIn 0.4s ease;
        }

        @keyframes popIn {
            0% { transform: scale(0.8); opacity: 0; }
            100% { transform: scale(1); opacity: 1; }
        }

        .popup .pop-icon {
            font-size: 4rem;
            margin-bottom: 10px;
        }

        .popup h2 {
            font-size: 1.5rem;
            margin-bottom: 5px;
            color: #ffd200;
        }

        .popup .pop-detail {
            color: #8892b0;
            font-size: 0.95rem;
            margin-bottom: 15px;
        }

        .popup .discord-id {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 12px;
            padding: 15px;
            margin: 15px 0;
            font-size: 1.2rem;
            font-weight: 700;
            color: #60a5fa;
            border: 1px dashed rgba(96, 165, 250, 0.3);
        }

        .popup .discord-id span {
            font-size: 0.8rem;
            color: #8892b0;
            font-weight: 400;
            display: block;
            margin-bottom: 5px;
        }

        .popup .note {
            color: #8892b0;
            font-size: 0.85rem;
            margin: 15px 0;
            line-height: 1.6;
        }

        .btn-close-popup {
            padding: 12px 40px;
            border-radius: 12px;
            border: none;
            font-weight: 700;
            background: #ef4444;
            color: #fff;
            cursor: pointer;
            transition: 0.3s;
            font-size: 0.95rem;
        }

        .btn-close-popup:hover {
            background: #dc2626;
            transform: scale(1.02);
        }

        .footer {
            text-align: center;
            margin-top: 40px;
            color: #495670;
            font-size: 0.8rem;
        }

        .footer a {
            color: #f7971e;
            text-decoration: none;
        }

        @media (max-width: 600px) {
            .header h1 { font-size: 2rem; }
            .pricing-grid { grid-template-columns: 1fr; }
        }
    </style>
</head>
<body>

    <div class="container">
        <!-- HEADER -->
        <div class="header">
            <h1>⚡ DEVIL 366 · BOT</h1>
            <p>━━ AUTO REG DISCORD ━━</p>
            <div class="badge">🚀 TỐC ĐỘ · ỔN ĐỊNH · UY TÍN</div>
        </div>

        <!-- PRICING -->
        <div class="pricing-grid">

            <!-- GÓI BASIC -->
            <div class="pricing-card">
                <div class="icon">🛡️</div>
                <div class="plan-name">BASIC</div>
                <div class="plan-desc">Chọn loại bot</div>
                <div class="price">50K <span>VNĐ</span></div>

                <div class="select-group">
                    <label>📌 Chọn loại bot:</label>
                    <select id="basic-select">
                        <option value="Bot War">🤖 Bot War</option>
                        <option value="Bot Xả">📤 Bot Xả</option>
                        <option value="Bot Quản Lý">📊 Bot Quản Lý</option>
                        <option value="Bot Minigame">🎮 Bot Minigame</option>
                    </select>
                </div>

                <button class="btn-buy" onclick="showPopup('BASIC', '50K', document.getElementById('basic-select').value)">MUA NGAY</button>
            </div>

            <!-- GÓI VIP -->
            <div class="pricing-card vip-card">
                <div class="icon">👑</div>
                <div class="plan-name vip-name">VIP</div>
                <div class="plan-desc">Phổ biến nhất</div>
                <div class="price">100K <span>VNĐ</span></div>

                <div class="select-group">
                    <label>📌 Chọn loại bot:</label>
                    <select id="vip-select">
                        <option value="Bot War (VIP)">⚔️ Bot War (VIP)</option>
                        <option value="Bot Xả (VIP)">📤 Bot Xả (VIP)</option>
                        <option value="Bot Regtoken (VIP)">🔑 Bot Regtoken (VIP)</option>
                    </select>
                </div>

                <button class="btn-buy vip-btn" onclick="showPopup('VIP', '100K', document.getElementById('vip-select').value)">🔥 MUA NGAY</button>
            </div>

            <!-- GÓI MAKE -->
            <div class="pricing-card">
                <div class="icon">💎</div>
                <div class="plan-name">MAKE</div>
                <div class="plan-desc">Tùy chỉnh theo yêu cầu</div>
                <div class="price">150K <span>VNĐ</span></div>

                <div class="select-group">
                    <label>📌 Chọn loại bot:</label>
                    <select id="make-select">
                        <option value="Tùy chọn 1">⚙️ Tùy chọn 1</option>
                        <option value="Tùy chọn 2">⚙️ Tùy chọn 2</option>
                        <option value="Tùy chọn 3">⚙️ Tùy chọn 3</option>
                        <option value="Tùy chọn 4">⚙️ Tùy chọn 4</option>
                        <option value="Tùy chọn 5">⚙️ Tùy chọn 5</option>
                    </select>
                </div>

                <button class="btn-buy" onclick="showPopup('MAKE', '150K', document.getElementById('make-select').value)">💎 MUA NGAY</button>
            </div>

        </div>

        <div class="footer">
            💬 Liên hệ: <strong>@MHUNG</strong> · © 2026 Devil 366 ICW
        </div>
    </div>

    <!-- POPUP -->
    <div class="popup-overlay" id="popup">
        <div class="popup">
            <div class="pop-icon">✅</div>
            <h2>Gói <span id="pop-plan">BASIC</span></h2>
            <div class="pop-detail">Bot: <strong id="pop-bot-type">Bot War</strong></div>
            <div class="discord-id">
                <span>📩 Liên hệ qua Discord:</span>
                <span style="font-size: 1.4rem;">_anhtelam</span>
            </div>
            <div class="note">
                💰 Giá: <strong id="pop-price">50K</strong> VNĐ<br>
                Thanh toán xong nhận bot ngay!
            </div>
            <button class="btn-close-popup" onclick="closePopup()">Đóng</button>
        </div>
    </div>

    <script>
        function showPopup(plan, price, botType) {
            document.getElementById('pop-plan').textContent = plan;
            document.getElementById('pop-price').textContent = price;
            document.getElementById('pop-bot-type').textContent = botType;
            document.getElementById('popup').classList.add('active');
        }

        function closePopup() {
            document.getElementById('popup').classList.remove('active');
        }

        // Đóng popup khi click ra ngoài
        document.getElementById('popup').addEventListener('click', function(e) {
            if (e.target === this) closePopup();
        });
    </script>

</body>
</html>
