<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ديوان الشاعر مناع زيد ثابت</title>
    <link href="https://fonts.googleapis.com/css2?family=Amiri:wght@700&family=Cairo:wght@400;700&family=Aref+Ruqaa&display=swap" rel="stylesheet">
    <style>
        :root { 
            --primary-color: #d4af37; 
            --bg-color: #0d1b2a; 
            --card-bg: rgba(27, 38, 59, 0.9);
            --text-color: #e0e1dd;
        }

        body.light-mode {
            --bg-color: #fdf6e3;
            --card-bg: rgba(255, 255, 255, 0.95);
            --text-color: #2c3e50;
        }

        body { 
            background: var(--bg-color);
            color: var(--text-color); 
            font-family: 'Cairo', sans-serif; 
            margin: 0; padding: 0;
            transition: 0.4s;
        }

        /* شاشة الترحيب */
        #splash-screen {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background: #0d1b2a; display: flex; flex-direction: column;
            align-items: center; justify-content: center; z-index: 1000;
            transition: 0.8s ease-in-out;
            text-align: center;
        }
        #splash-screen .book-icon { font-size: 5rem; margin-bottom: 20px; }
        #splash-screen h1 { font-family: 'Aref Ruqaa'; color: var(--primary-color); font-size: 2.5rem; margin: 10px 0; }
        #splash-screen .date { color: var(--text-color); opacity: 0.7; font-size: 1.2rem; margin-bottom: 30px; }
        .enter-btn { padding: 12px 45px; background: var(--primary-color); border: none; border-radius: 30px; font-weight: bold; cursor: pointer; font-size: 1.1rem; box-shadow: 0 4px 15px rgba(212, 175, 55, 0.3); }

        .container { max-width: 800px; margin: auto; padding: 20px; display: none; }
        
        header { text-align: center; padding: 20px 0; }
        .profile-img { width: 110px; height: 110px; border-radius: 50%; border: 3px solid var(--primary-color); object-fit: cover; margin-bottom: 10px; }
        
        .search-box { width: 100%; padding: 12px; margin: 15px 0; border-radius: 10px; border: 1px solid var(--primary-color); background: rgba(255,255,255,0.05); color: inherit; font-family: 'Cairo'; box-sizing: border-box; }

        .poem-card { background: var(--card-bg); border-radius: 15px; padding: 25px; margin-bottom: 25px; border: 1px solid rgba(212, 175, 55, 0.2); position: relative; }
        .poem-title { text-align: center; color: var(--primary-color); font-family: 'Aref Ruqaa'; font-size: 1.7rem; margin-bottom: 20px; }
        .poem-line { display: flex; justify-content: space-between; align-items: center; margin-bottom: 10px; gap: 8px; }
        .shatr { flex: 1; text-align: center; font-family: 'Amiri', serif; font-size: 1.3rem; line-height: 1.6; }
        .separator { color: var(--primary-color); opacity: 0.6; }
        
        .poem-actions { display: flex; gap: 10px; margin-top: 20px; border-top: 1px solid rgba(212, 175, 55, 0.1); padding-top: 15px; justify-content: center; }
        .btn-sm { background: none; border: 1px solid var(--primary-color); color: var(--primary-color); padding: 6px 14px; border-radius: 15px; cursor: pointer; font-size: 0.85rem; font-family: 'Cairo'; }

        .floating-controls { position: fixed; bottom: 20px; left: 20px; display: flex; gap: 10px; }
        .control-btn { width: 45px; height: 45px; border-radius: 50%; border: 1px solid var(--primary-color); background: var(--bg-color); color: var(--primary-color); cursor: pointer; display: flex; align-items: center; justify-content: center; }
    </style>
</head>
<body>

<div id="splash-screen">
    <div class="book-icon">📖</div>
    <h1>ديوان الشاعر<br>مناع زيد ثابت</h1>
    <div class="date">2025 - 2026</div>
    <button class="enter-btn" onclick="enterApp()">دخول الديوان 📜</button>
</div>

<div class="container" id="main-content">
    <header>
        <img src="Renameme.png" class="profile-img" alt="مناع">
        <h1 style="color:var(--primary-color); margin:0; font-family:'Aref Ruqaa';">📖 مناع زيد ثابت</h1>
    </header>

    <input type="text" id="searchInput" class="search-box" placeholder="🔍 ابحث في ديوان الشاعر..." oninput="displayAll()">
    
    <div style="text-align: center; margin-bottom: 20px;">
        <button id="favFilterBtn" class="btn-sm" onclick="toggleFavFilter()">❤️ عرض المفضلات فقط</button>
    </div>

    <div id="addArea" style="background:rgba(255,255,255,0.03); padding:15px; border-radius:15px; margin-bottom:20px;">
        <input type="text" id="pTitle" style="width:100%; padding:10px; margin-bottom:10px; border-radius:8px; border:none; background: rgba(255,255,255,0.1); color: white;" placeholder="عنوان القصيدة">
        <textarea id="pContent" rows="3" style="width:100%; padding:10px; margin-bottom:10px; border-radius:8px; border:none; background: rgba(255,255,255,0.1); color: white;" placeholder="اكتب الأبيات (استخدم = للفاصل بين الشطرين)"></textarea>
        <button onclick="savePoem()" style="width:100%; padding:12px; background:var(--primary-color); border:none; border-radius:8px; font-weight:bold; cursor:pointer; font-family: 'Cairo';">إضافة للديوان ✨</button>
    </div>

    <div id="poemsList"></div>
</div>

<div class="floating-controls">
    <button class="control-btn" onclick="toggleTheme()">🌓</button>
</div>

<script>
    // تعريف المتغيرات الضرورية في بداية السكريبت لتجنب الأخطاء
    let showOnlyFavs = false; 

    function enterApp() {
        const splash = document.getElementById('splash-screen');
        splash.style.opacity = '0';
        setTimeout(() => {
            splash.style.display = 'none';
            document.getElementById('main-content').style.display = 'block';
        }, 600);
    }

    function toggleTheme() {
        document.body.classList.toggle('light-mode');
        localStorage.setItem('theme', document.body.classList.contains('light-mode') ? 'light' : 'dark');
    }

    function savePoem() {
        const title = document.getElementById('pTitle').value;
        const content = document.getElementById('pContent').value;
        if(!title || !content) return alert("الرجاء إكمال البيانات");
        
        let poems = JSON.parse(localStorage.getItem('manna_diwan_v5') || '[]');
        poems.unshift({ title, content, id: Date.now(), favorite: false });
        localStorage.setItem('manna_diwan_v5', JSON.stringify(poems));
        
        document.getElementById('pTitle').value = '';
        document.getElementById('pContent').value = '';
        displayAll();
    }

    function toggleFavorite(id) {
        let poems = JSON.parse(localStorage.getItem('manna_diwan_v5') || '[]');
        poems = poems.map(p => { if (p.id === id) p.favorite = !p.favorite; return p; });
        localStorage.setItem('manna_diwan_v5', JSON.stringify(poems));
        displayAll();
    }

    function toggleFavFilter() {
        showOnlyFavs = !showOnlyFavs;
        document.getElementById('favFilterBtn').innerText = showOnlyFavs ? "📑 عرض كل القصائد" : "❤️ عرض المفضلات فقط";
        displayAll();
    }

    function copyPoem(text) {
        const cleanText = text.replace(/=/g, ' - ');
        navigator.clipboard.writeText(cleanText).then(() => alert("✅ تم النسخ بنجاح"));
    }

    function deletePoem(id) {
        if(confirm("هل أنت متأكد من حذف هذه القصيدة؟")) {
            let poems = JSON.parse(localStorage.getItem('manna_diwan_v5') || '[]');
            poems = poems.filter(p => p.id !== id);
            localStorage.setItem('manna_diwan_v5', JSON.stringify(poems));
            displayAll();
        }
    }

    function displayAll() {
        const query = document.getElementById('searchInput').value.toLowerCase();
        let poems = JSON.parse(localStorage.getItem('manna_diwan_v5') || '[]');
        const list = document.getElementById('poemsList');
        list.innerHTML = '';

        // تصفية المفضلات إذا كان الزر مفعلاً
        if (showOnlyFavs) {
            poems = poems.filter(p => p.favorite);
        }

        poems.forEach(p => {
            if (p.title.toLowerCase().includes(query) || p.content.toLowerCase().includes(query)) {
                const lines = p.content.split('\n');
                let poemHtml = '';
                lines.forEach(line => {
                    if(line.includes('=')) {
                        const parts = line.split('=');
                        poemHtml += `<div class="poem-line"><div class="shatr">${parts[0].trim()}</div><div class="separator">✧</div><div class="shatr">${parts[1].trim()}</div></div>`;
                    } else {
                        poemHtml += `<div style="text-align:center; font-family:'Amiri'; font-size:1.3rem; margin-bottom:10px;">${line}</div>`;
                    }
                });

                list.innerHTML += `
                    <div class="poem-card">
                        <h2 class="poem-title">📖 ${p.title}</h2>
                        <div class="poem-body">${poemHtml}</div>
                        <div class="poem-actions">
                            <button class="btn-sm" onclick="copyPoem(\`${p.content}\`)">📋 نسخ</button>
                            <button class="btn-sm" onclick="toggleFavorite(${p.id})">${p.favorite ? '❤️ مفضلة' : '🤍 تفضيل'}</button>
                            <button class="btn-sm" onclick="deletePoem(${p.id})" style="border-color:#bc4749; color:#bc4749;">🗑️ حذف</button>
                        </div>
                    </div>`;
            }
        });
    }

    // التشغيل المبدئي للثيم والعرض
    if (localStorage.getItem('theme') === 'light') document.body.classList.add('light-mode');
    displayAll();
</script>
</body>
</html>
