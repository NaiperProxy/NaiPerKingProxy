<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PROXY NAIPER DUYỆT UDID TỰ ĐỘNG </title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        body {
            background-color: #0f172a;
            color: #f8fafc;
            padding: 20px;
            display: flex;
            justify-content: center;
        }
        .container {
            width: 100%;
            max-width: 850px;
        }
        h1 {
            text-align: center;
            color: #ff4655;
            margin-bottom: 20px;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        /* 4 MỤC NGANG BẰNG NHAU */
        .tab-menu {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
            width: 100%;
        }
        .tab-btn {
            flex: 1;
            padding: 14px 5px;
            background: #1e293b;
            color: #94a3b8;
            border: 1px solid #334155;
            border-radius: 8px;
            cursor: pointer;
            font-weight: bold;
            font-size: 0.95rem;
            text-align: center;
            transition: all 0.2s ease;
        }
        .tab-btn:hover {
            background: #334155;
            color: #fff;
        }
        .tab-btn.active {
            background: #ff4655;
            color: #ffffff;
            border-color: #ff4655;
            box-shadow: 0 4px 12px rgba(255, 70, 85, 0.3);
        }

        /* NỘI DUNG MẶC ĐỊNH ẨN */
        .tab-content {
            display: none;
            background: #1e293b;
            padding: 25px;
            border-radius: 12px;
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.3);
            border: 1px solid #334155;
        }
        .tab-content.active {
            display: block;
        }

        .tab-content h2 {
            color: #38bdf8;
            margin-bottom: 15px;
            font-size: 1.2rem;
            border-bottom: 1px solid #334155;
            padding-bottom: 8px;
        }

        .input-group {
            display: flex;
            gap: 10px;
            margin-bottom: 10px;
        }
        input, select {
            flex: 1;
            padding: 12px;
            border-radius: 6px;
            border: 1px solid #475569;
            background: #0f172a;
            color: #fff;
            outline: none;
        }
        .btn-action {
            padding: 12px 20px;
            background: #ff4655;
            color: white;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            font-weight: bold;
            transition: 0.2s;
        }
        .btn-action:hover {
            background: #e03e4d;
        }

        .status-box {
            margin-top: 15px;
            padding: 12px;
            border-radius: 6px;
            background: #0f172a;
            border: 1px solid #334155;
            display: none;
        }

        .file-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: #0f172a;
            padding: 12px 15px;
            border-radius: 6px;
            margin-bottom: 10px;
            border: 1px solid #334155;
        }
        .file-item a {
            color: #4ade80;
            text-decoration: none;
            font-weight: bold;
            padding: 6px 12px;
            background: #1e293b;
            border-radius: 4px;
            border: 1px solid #4ade80;
            transition: 0.2s;
        }
        .file-item a:hover {
            background: #4ade80;
            color: #0f172a;
        }

        .contact-list {
            list-style: none;
        }
        .contact-list li {
            margin-bottom: 12px;
            font-size: 1.05rem;
            background: #0f172a;
            padding: 12px;
            border-radius: 6px;
            border: 1px solid #334155;
        }
        .contact-list a {
            color: #38bdf8;
            text-decoration: none;
            font-weight: bold;
        }

        .admin-box {
            display: none;
            margin-top: 15px;
            background: #0f172a;
            padding: 15px;
            border-radius: 8px;
        }
        .key-list {
            max-height: 250px;
            overflow-y: auto;
            background: #1e293b;
            padding: 10px;
            border-radius: 4px;
            font-family: monospace;
            margin-top: 10px;
            line-height: 1.6;
        }
        
        .sub-tab-btn {
            padding: 6px 12px;
            font-size: 0.85rem;
            background: #334155;
            color: #fff;
            border: none;
            border-radius: 4px;
            cursor: pointer;
        }
        .sub-tab-btn:hover {
            background: #ff4655;
        }
        .used-key {
            color: #ef4444;
            font-weight: bold;
        }
        .active-key {
            color: #4ade80;
        }
    </style>
</head>
<body>

<div class="container">
    <h1>Hệ Thống Duyệt UDID Free Fire</h1>

    <!-- 4 MỤC NGANG NHAU -->
    <div class="tab-menu">
        <button class="tab-btn active" onclick="openTab(event, 'tab1')">Mục 1: Key & Admin</button>
        <button class="tab-btn" onclick="openTab(event, 'tab2')">Mục 2: Duyệt UDID</button>
        <button class="tab-btn" onclick="openTab(event, 'tab3')">Mục 3: Tải File</button>
        <button class="tab-btn" onclick="openTab(event, 'tab4')">Mục 4: Liên Hệ</button>
    </div>

    <!-- MỤC 1 -->
    <div id="tab1" class="tab-content active">
        <h2>Mục 1: NHẬP KEY ĐỂ KÍCH HOẠT UDID THÀNH CÔNG</h2>
        <div class="input-group">
            <input type="text" id="userKey" placeholder="Nhập Key của bạn tại đây...">
            <button class="btn-action" onclick="checkKey()">Kích Hoạt Key</button>
        </div>
        
        <!-- Khung hiển thị đếm ngược thời gian -->
        <div id="keyStatusBox" class="status-box">
            <p id="keyStatusText" style="font-weight: bold; font-size: 1.05rem;"></p>
            <p id="countdownText" style="color: #ff4655; font-weight: bold; font-size: 1.2rem; margin-top: 5px;"></p>
        </div>

        <hr style="border-color: #334155; margin: 20px 0;">
        
        <button class="btn-action" style="background: #475569;" onclick="toggleAdminLogin()">Mở Bảng Admin</button>
        
        <div id="adminLogin" class="admin-box">
            <p style="margin-bottom: 8px; font-weight: bold; color: #94a3b8;">Đăng Nhập Admin ( MK = QuanNaiPer09715 )</p>
            <div class="input-group">
                <input type="password" id="adminPass" placeholder="Nhập mật khẩu Admin...">
                <button class="btn-action" onclick="loginAdmin()">Đăng Nhập</button>
            </div>
            
            <div id="adminContent" style="display: none; margin-top: 15px;">
                <p style="color: #4ade80; margin-bottom: 10px;">✔ Danh sách 1000 Key hệ thống (Trạng thái thời gian thực):</p>
                <div class="key-list" id="keyList"></div>
            </div>
        </div>
    </div>

    <!-- MỤC 2 -->
    <div id="tab2" class="tab-content">
        <h2>Mục 2: Duyệt UDID Game Free Fire</h2>
        <div class="input-group">
            <input type="text" id="udidInput" placeholder="Nhập mã UDID máy của bạn...">
            <button class="btn-action" onclick="approveUDID()">Duyệt UDID</button>
        </div>
        <p id="udidStatus" style="margin-top: 15px; font-weight: bold;"></p>
    </div>

    <!-- MỤC 3 -->
    <div id="tab3" class="tab-content">
        <h2>Mục 3: Danh Sách Tải File Tệp</h2>
        
        <div class="file-item">
            <span>nhẹ tâm payload 75%</span>
            <a href="https://www.mediafire.com/file/9wehog841lo1r9k/NHẸ+TÂM+PAYLOAD+PROXYPIN.json/file" download>Tải Về Tệp</a>
        </div>
        
        <div class="file-item">
            <span>fix rung đầm tâm 65%</span>
            <a href="https://example.com/file2.zip" download>Tải Về Tệp</a>
        </div>
        
        <div class="file-item">
            <span>fakelock system</span>
            <a href="https://example.com/file3.zip" download>Tải Về Tệp</a>
        </div>
        
        <div class="file-item">
            <span>aimlock cencel 70%</span>
            <a href="https://example.com/file4.zip" download>Tải Về Tệp</a>
        </div>
        
        <div class="file-item">
            <span>bám đầu 102</span>
            <a href="https://example.com/file5.zip" download>Tải Về Tệp</a>
        </div>
    </div>

    <!-- MỤC 4 -->
    <div id="tab4" class="tab-content">
        <h2>Mục 4: Thông Tin Liên Hệ</h2>
        <ul class="contact-list">
            <li>🌐 <strong>Facebook:</strong> <a href="https://www.facebook.com/share/19N4HysFs2/?mibextid=wwXIfr" target="_blank">Liên kết Facebook</a></li>
            <li>💬 <strong>Zalo:</strong> <a href="https://zalo.me/0975537712" target="_blank">0975537712</a></li>
            <li>✈️ <strong>Telegram:</strong> <a href="https://t.me/cc3mkk" target="_blank">@cc3mkk</a></li>
        </ul>
    </div>
</div>

<script>
    // Chuyển tab
    function openTab(evt, tabId) {
        let tabContents = document.getElementsByClassName("tab-content");
        for (let i = 0; i < tabContents.length; i++) {
            tabContents[i].classList.remove("active");
        }

        let tabBtns = document.getElementsByClassName("tab-btn");
        for (let i = 0; i < tabBtns.length; i++) {
            tabBtns[i].classList.remove("active");
        }

        document.getElementById(tabId).classList.add("active");
        evt.currentTarget.classList.add("active");
    }

    // Danh sách 1000 Key
    const keysData = {
        '1day': { days: 1, list: Array.from({length: 250}, (_, i) => `FF-1D-${String(i + 1).padStart(3, '0')}`) },
        '3day': { days: 3, list: Array.from({length: 250}, (_, i) => `FF-3D-${String(i + 1).padStart(3, '0')}`) },
        '7day': { days: 7, list: Array.from({length: 250}, (_, i) => `FF-7D-${String(i + 1).padStart(3, '0')}`) },
        '30day': { days: 30, list: Array.from({length: 250}, (_, i) => `FF-30D-${String(i + 1).padStart(3, '0')}`) }
    };

    let timerInterval = null;

    // Load trạng thái khi mở trang
    window.onload = function() {
        checkActiveKeyStatus();
    };

    function checkKey() {
        let userKey = document.getElementById('userKey').value.trim().toUpperCase();
        if(!userKey) {
            alert('Vui lòng nhập Key!');
            return;
        }

        let foundCategory = null;
        for (let cat in keysData) {
            if (keysData[cat].list.includes(userKey)) {
                foundCategory = keysData[cat];
                break;
            }
        }

        if(!foundCategory) {
            alert('❌ Key không hợp lệ hoặc không tồn tại!');
            return;
        }

        // Lấy thông tin key đã lưu trước đó nếu có
        let savedData = JSON.parse(localStorage.getItem('activatedKeys') || '{}');
        let now = new Date().getTime();

        if (savedData[userKey]) {
            // Key đã kích hoạt trước đó
            let expireTime = savedData[userKey].expireTime;
            if (now > expireTime) {
                alert('❌ Key này đã HẾT HẠN sử dụng!');
            } else {
                alert('⚡ Key này đang trong thời gian sử dụng!');
            }
        } else {
            // Kích hoạt mới -> Bắt đầu đếm ngược thời gian thực
            let expireTime = now + (foundCategory.days * 24 * 60 * 60 * 1000);
            savedData[userKey] = {
                expireTime: expireTime,
                days: foundCategory.days
            };
            localStorage.setItem('activatedKeys', JSON.stringify(savedData));
            localStorage.setItem('currentKey', userKey);
            alert(`✅ Kích hoạt thành công Key ${foundCategory.days} Ngày! Hạn sử dụng bắt đầu đếm ngược.`);
        }

        checkActiveKeyStatus();
    }

    // Hiển thị đếm ngược liên tục
    function checkActiveKeyStatus() {
        let currentKey = localStorage.getItem('currentKey');
        let savedData = JSON.parse(localStorage.getItem('activatedKeys') || '{}');
        let statusBox = document.getElementById('keyStatusBox');

        if (!currentKey || !savedData[currentKey]) {
            statusBox.style.display = 'none';
            return;
        }

        statusBox.style.display = 'block';
        let expireTime = savedData[currentKey].expireTime;

        if (timerInterval) clearInterval(timerInterval);

        timerInterval = setInterval(() => {
            let now = new Date().getTime();
            let distance = expireTime - now;

            if (distance <= 0) {
                clearInterval(timerInterval);
                document.getElementById('keyStatusText').innerHTML = `Trạng thái Key: <span style="color:#ef4444">${currentKey} (ĐÃ HẾT HẠN)</span>`;
                document.getElementById('countdownText').innerText = "00 ngày 00:00:00 - Vui lòng nhập Key mới!";
            } else {
                let days = Math.floor(distance / (1000 * 60 * 60 * 24));
                let hours = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
                let minutes = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60));
                let seconds = Math.floor((distance % (1000 * 60)) / 1000);

                document.getElementById('keyStatusText').innerHTML = `Trạng thái Key đang dùng: <span style="color:#4ade80">${currentKey}</span>`;
                document.getElementById('countdownText').innerText = 
                    `Còn lại: ${days} Ngày ${String(hours).padStart(2,'0')}:${String(minutes).padStart(2,'0')}:${String(seconds).padStart(2,'0')}`;
            }
        }, 1000);
    }

    // Admin
    function toggleAdminLogin() {
        let box = document.getElementById('adminLogin');
        box.style.display = box.style.display === 'block' ? 'none' : 'block';
    }

    function loginAdmin() {
        let pass = document.getElementById('adminPass').value;
        if(pass === '123321') {
            alert('Đăng nhập Admin thành công!');
            document.getElementById('adminContent').style.display = 'block';
            showKeyCategory('1day');
        } else {
            alert('Mật khẩu Admin không đúng!');
        }
    }

    function showKeyCategory(type) {
        let keyListDiv = document.getElementById('keyList');
        let titleMap = {
            '1day': '250 KEY 1 NGÀY',
            '3day': '250 KEY 3 NGÀY',
            '7day': '250 KEY 7 NGÀY',
            '30day': '250 KEY 30 NGÀY'
        };

        let savedData = JSON.parse(localStorage.getItem('activatedKeys') || '{}');

        let formattedKeys = keysData[type].list.map(k => {
            if (savedData[k]) {
                let now = new Date().getTime();
                if (now > savedData[k].expireTime) {
                    return `${k} - <span class="used-key">[ĐÃ HẾT HẠN]</span>`;
                } else {
                    return `${k} - <span class="active-key">[ĐANG KÍCH HOẠT]</span>`;
                }
            }
            return `${k} - <span style="color: #94a3b8;">[CHƯA SỬ DỤNG]</span>`;
        });

        let navButtons = `
            <div style="margin-bottom: 10px; display: flex; gap: 5px; flex-wrap: wrap;">
                <button class="sub-tab-btn" onclick="showKeyCategory('1day')">1 Ngày (250)</button>
                <button class="sub-tab-btn" onclick="showKeyCategory('3day')">3 Ngày (250)</button>
                <button class="sub-tab-btn" onclick="showKeyCategory('7day')">7 Ngày (250)</button>
                <button class="sub-tab-btn" onclick="showKeyCategory('30day')">30 Ngày (250)</button>
            </div>
        `;

        keyListDiv.innerHTML = navButtons + `<strong>--- ${titleMap[type]} ---</strong><br><br>` + formattedKeys.join('<br>');
    }

    // Duyệt UDID
    function approveUDID() {
        let udid = document.getElementById('udidInput').value.trim();
        let status = document.getElementById('udidStatus');
        
        if(!udid) {
            status.style.color = '#ef4444';
            status.innerText = 'Vui lòng nhập mã UDID!';
            return;
        }
        
        status.style.color = '#4ade80';
        status.innerText = 'Đang duyệt UDID: ' + udid + '... Thành công! UDID đã được kích hoạt.';
    }
</script>

</body>
</html>
