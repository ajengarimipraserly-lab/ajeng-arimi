Berikut adalah program HTML untuk game memasak dengan karakter hewan yang lengkap dan interaktif.
```html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>Dapur Hutan - Game Memasak dengan Karakter Hewan</title>
    <style>
        * {
            user-select: none;
            -webkit-tap-highlight-color: transparent;
            box-sizing: border-box;
        }

        body {
            background: linear-gradient(145deg, #1b4d2e 0%, #0e3a22 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            font-family: 'Segoe UI', 'Quicksand', system-ui, -apple-system, 'Comic Neue', sans-serif;
            margin: 0;
            padding: 20px;
        }

        /* Container game utama */
        .game-container {
            background: #fef3c7;
            background-image: radial-gradient(circle at 25% 40%, rgba(255,235,190,0.6) 2%, transparent 2.5%);
            background-size: 28px 28px;
            border-radius: 72px 72px 56px 56px;
            box-shadow: 0 30px 35px rgba(0,0,0,0.4), inset 0 1px 4px rgba(255,255,200,0.8);
            padding: 20px 25px 30px 25px;
            transition: all 0.2s;
        }

        /* area utama game */
        .game-panel {
            background: #ffe6b3;
            border-radius: 48px;
            padding: 20px;
            box-shadow: inset 0 0 0 3px #fff5e0, inset 0 0 0 8px #e3c48b, 0 10px 20px rgba(0,0,0,0.2);
        }

        /* header skor & karakter */
        .header-stats {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: #5e3a1c;
            border-radius: 100px;
            padding: 8px 20px;
            margin-bottom: 25px;
            color: #ffefb9;
            text-shadow: 2px 2px 0 #3e2a12;
            box-shadow: inset 0 1px 3px #be8b4a, 0 5px 0 #3a2410;
        }

        .score-box, .recipe-box {
            background: #2d2110;
            padding: 6px 18px;
            border-radius: 40px;
            font-weight: bold;
            font-size: 1.4rem;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .score-box span:first-child, .recipe-box span:first-child {
            font-size: 1rem;
            background: #d9a13b;
            padding: 4px 10px;
            border-radius: 30px;
        }

        .animal-chef {
            display: flex;
            flex-direction: column;
            align-items: center;
            background: #f7d98c;
            border-radius: 60px;
            padding: 8px 20px;
            margin-bottom: 20px;
        }

        .avatar {
            font-size: 4rem;
            filter: drop-shadow(4px 8px 0 rgba(0,0,0,0.2));
            transition: transform 0.2s ease;
        }

        .chef-name {
            background: #aa7c48;
            color: white;
            border-radius: 30px;
            padding: 4px 16px;
            font-weight: bold;
            margin-top: 5px;
        }

        /* area resep & bahan */
        .order-area {
            background: #f2e0b0;
            border-radius: 44px;
            padding: 15px;
            margin-bottom: 20px;
            text-align: center;
            border: 2px dashed #cb9e5c;
        }

        .order-title {
            font-weight: bold;
            font-size: 1rem;
            color: #7b521f;
        }

        .current-recipe {
            font-size: 2rem;
            font-weight: bold;
            background: white;
            display: inline-block;
            padding: 8px 30px;
            border-radius: 60px;
            margin: 8px 0;
            letter-spacing: 4px;
            box-shadow: inset 0 1px 4px #ddb, 0 4px 8px rgba(0,0,0,0.1);
        }

        .reward-text {
            font-size: 0.85rem;
            background: #b9843b;
            display: inline-block;
            padding: 4px 12px;
            border-radius: 50px;
            color: white;
        }

        /* Bahan baku (inventori) */
        .ingredients {
            background: #dbbd84;
            border-radius: 50px;
            padding: 12px;
            margin-bottom: 20px;
        }

        .ingredients h3 {
            margin: 0 0 10px 0;
            font-size: 1rem;
            text-align: center;
            color: #2e241a;
        }

        .ingredient-list {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 12px;
        }

        .ingredient-card {
            background: #fdf9e3;
            border-radius: 60px;
            padding: 5px 20px;
            display: flex;
            align-items: center;
            gap: 8px;
            font-weight: bold;
            box-shadow: 0 4px 0 #ae8a52;
            cursor: pointer;
            transition: 0.07s linear;
        }

        .ingredient-card:active {
            transform: translateY(2px);
            box-shadow: 0 1px 0 #ae8a52;
        }

        .ingredient-emoji {
            font-size: 1.8rem;
        }

        .ingredient-name {
            font-size: 1rem;
        }

        /* area panci / wajan */
        .cooking-pot {
            background: #5f4c2b;
            border-radius: 80px;
            padding: 15px;
            text-align: center;
            margin-bottom: 20px;
            box-shadow: inset 0 0 0 3px #e9c891, 0 8px 0 #352812;
        }

        .pot {
            background: #42371f;
            border-radius: 60px;
            padding: 12px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 12px;
        }

        .pot-content {
            background: #291f0e;
            min-height: 70px;
            flex: 2;
            border-radius: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 12px;
            flex-wrap: wrap;
            padding: 12px;
            font-size: 2rem;
        }

        .cook-btn {
            background: #f09d2c;
            border: none;
            font-size: 1.8rem;
            padding: 12px 20px;
            border-radius: 60px;
            font-weight: bold;
            color: white;
            cursor: pointer;
            transition: 0.1s linear;
            box-shadow: 0 6px 0 #a55117;
        }

        .cook-btn:active {
            transform: translateY(2px);
            box-shadow: 0 2px 0 #a55117;
        }

        .message-area {
            background: #ecd9aa;
            border-radius: 32px;
            padding: 12px;
            text-align: center;
            font-weight: bold;
            color: #5a3a1a;
            font-size: 0.9rem;
        }

        button {
            background: none;
            border: none;
        }

        @media (max-width: 550px) {
            .game-container { padding: 12px; }
            .ingredient-card { padding: 4px 12px; }
            .pot-content { font-size: 1.6rem; }
            .current-recipe { font-size: 1.5rem; }
        }
    </style>
</head>
<body>
<div class="game-container">
    <div class="game-panel">
        <div class="header-stats">
            <div class="score-box">
                <span>🍲 SKOR</span>
                <span id="scoreValue">0</span>
            </div>
            <div class="recipe-box">
                <span>📜 Resep</span>
                <span id="recipeCounter">0/3</span>
            </div>
        </div>

        <div class="animal-chef">
            <div class="avatar" id="animalEmoji">🐻‍❄️</div>
            <div class="chef-name" id="animalName">Chef Bear</div>
        </div>

        <div class="order-area">
            <div class="order-title">🍽️ PESANAN HARI INI 🍽️</div>
            <div class="current-recipe" id="targetRecipeDisplay">🍳 ???</div>
            <div class="reward-text">⭐ +20 poin & +1 resep selesai ⭐</div>
        </div>

        <div class="ingredients">
            <h3>🥕 BAHAN DAPUR (Klik untuk tambah ke panci)</h3>
            <div class="ingredient-list" id="ingredientList">
                <!-- nanti diisi js -->
            </div>
        </div>

        <div class="cooking-pot">
            <div class="pot">
                <div class="pot-content" id="potContent">
                    🍳 (kosong)
                </div>
                <button class="cook-btn" id="cookButton">🔥 MASAK!</button>
            </div>
        </div>

        <div class="message-area" id="messageBox">
            ✨ Klik bahan, masukkan ke wajan, lalu tekan MASAK! ✨
        </div>
    </div>
</div>

<script>
    // ----- GAME DATA -----
    // Daftar karakter hewan koki (berganti setiap beberapa resep atau poin)
    const ANIMALS = [
        { name: "Chef Bear", emoji: "🐻‍❄️", desc: "Ahli madu" },
        { name: "Chef Raccoon", emoji: "🦝", desc: "pemakan segala" },
        { name: "Chef Bunny", emoji: "🐇", desc: "wortel master" },
        { name: "Chef Fox", emoji: "🦊", desc: "licin & lincah" },
        { name: "Chef Panda", emoji: "🐼", desc: "bamboo chef" }
    ];

    // Daftar resep (nama, bahan-bahan yang diperlukan, emoji untuk display)
    const RECIPES = [
        { name: "🍲 Sup Wortel", emoji: "🥕", ingredients: ["wortel","air"], display: "🥕 Sup Wortel 🥣" },
        { name: "🍳 Telur Dadar", emoji: "🍳", ingredients: ["telur","minyak"], display: "🍳 Telur Dadar 🍳" },
        { name: "🍝 Spaghetti", emoji: "🍝", ingredients: ["pasta","saus"], display: "🍝 Spaghetti Merah 🍅" },
        { name: "🥗 Salad Buah", emoji: "🥗", ingredients: ["apel","pisang"], display: "🥗 Salad Buah 🍎🍌" },
        { name: "🐟 Ikan Bakar", emoji: "🐟", ingredients: ["ikan","jeruk"], display: "🐟 Ikan Bakar Jeruk 🍊" }
    ];

    // Bahan-bahan yang tersedia (inventori)
    const AVAILABLE_INGREDIENTS = [
        { id: "wortel", name: "Wortel", emoji: "🥕" },
        { id: "air", name: "Air", emoji: "💧" },
        { id: "telur", name: "Telur", emoji: "🥚" },
        { id: "minyak", name: "Minyak", emoji: "🫒" },
        { id: "pasta", name: "Pasta", emoji: "🍝" },
        { id: "saus", name: "Saus", emoji: "🥫" },
        { id: "apel", name: "Apel", emoji: "🍎" },
        { id: "pisang", name: "Pisang", emoji: "🍌" },
        { id: "ikan", name: "Ikan", emoji: "🐟" },
        { id: "jeruk", name: "Jeruk", emoji: "🍊" }
    ];

    // State game
    let currentScore = 0;
    let completedRecipesCount = 0;      // total resep yang berhasil dimasak
    let currentAnimalIndex = 0;           // index karakter aktif
    let currentRecipe = null;              // resep aktif { ... }
    let potIngredients = [];               // daftar ingredient id yang ada di panci
    
    // elemen DOM
    const scoreSpan = document.getElementById("scoreValue");
    const recipeCounterSpan = document.getElementById("recipeCounter");
    const animalEmojiSpan = document.getElementById("animalEmoji");
    const animalNameSpan = document.getElementById("animalName");
    const targetRecipeDisplay = document.getElementById("targetRecipeDisplay");
    const potContentDiv = document.getElementById("potContent");
    const cookBtn = document.getElementById("cookButton");
    const messageBox = document.getElementById("messageBox");
    const ingredientListDiv = document.getElementById("ingredientList");

    // Helper: tampilkan pesan dengan efek sementara
    function setMessage(msg, isError = false) {
        messageBox.innerHTML = isError ? `⚠️ ${msg} ⚠️` : `✨ ${msg} ✨`;
        messageBox.style.background = isError ? "#f7cfb0" : "#fcf0cf";
        setTimeout(() => {
            if (messageBox.innerHTML === `⚠️ ${msg} ⚠️` || messageBox.innerHTML === `✨ ${msg} ✨`) {
                messageBox.innerHTML = "🍳 Klik bahan, masak sesuai resep! 🍳";
                messageBox.style.background = "#ecd9aa";
            }
        }, 1800);
    }

    // update tampilan hewan (berdasarkan poin atau progress)
    function updateAnimalByScore() {
        // Ganti karakter tiap 3 resep selesai atau tiap 60 poin
        let newIndex = Math.floor(completedRecipesCount / 3) % ANIMALS.length;
        if (newIndex !== currentAnimalIndex) {
            currentAnimalIndex = newIndex;
            animalEmojiSpan.innerText = ANIMALS[currentAnimalIndex].emoji;
            animalNameSpan.innerText = ANIMALS[currentAnimalIndex].name;
            setMessage(`${ANIMALS[currentAnimalIndex].name} datang membantu! 🎉`, false);
        } else {
            animalEmojiSpan.innerText = ANIMALS[currentAnimalIndex].emoji;
            animalNameSpan.innerText = ANIMALS[currentAnimalIndex].name;
        }
    }

    // update skor & resep counter di UI
    function updateUIStats() {
        scoreSpan.innerText = currentScore;
        recipeCounterSpan.innerText = `${completedRecipesCount}/${Object.keys(RECIPES).length * 3}`;
        // ganti karakter jika capaian berubah
        updateAnimalByScore();
    }

    // pilih resep baru secara acak (belum pernah selesai? tapi biarkan bisa berulang selama tantangan)
    function pickRandomRecipe() {
        const randomIndex = Math.floor(Math.random() * RECIPES.length);
        currentRecipe = { ...RECIPES[randomIndex] };
        targetRecipeDisplay.innerHTML = currentRecipe.display;
        setMessage(`Pesanan baru: ${currentRecipe.name}! Siapkan ${currentRecipe.ingredients.join(' + ')}`, false);
    }

    // reset panci (kosongkan)
    function clearPot() {
        potIngredients = [];
        updatePotDisplay();
    }

    // update tampilan isi panci
    function updatePotDisplay() {
        if (potIngredients.length === 0) {
            potContentDiv.innerHTML = "🍳 (kosong)";
            return;
        }
        const ingredientNames = potIngredients.map(id => {
            const ing = AVAILABLE_INGREDIENTS.find(i => i.id === id);
            return ing ? ing.emoji : id;
        });
        potContentDiv.innerHTML = ingredientNames.join(" + ");
    }

    // cek apakah bahan di panci sesuai dengan resep (urutan tidak penting)
    function isMatchingRecipe() {
        if (!currentRecipe) return false;
        const required = [...currentRecipe.ingredients];
        if (potIngredients.length !== required.length) return false;
        const potCopy = [...potIngredients];
        for (let req of required) {
            const idx = potCopy.indexOf(req);
            if (idx === -1) return false;
            potCopy.splice(idx, 1);
        }
        return true;
    }

    // proses memasak
    function cookAction() {
        if (!currentRecipe) {
            setMessage("Resep belum siap, tunggu sebentar!", true);
            return;
        }
        if (potIngredients.length === 0) {
            setMessage("Panci masih kosong! Masukkan bahan dulu ya 🥄", true);
            return;
        }

        if (isMatchingRecipe()) {
            // sukses masak
            const pointGain = 20;
            currentScore += pointGain;
            completedRecipesCount++;
            updateUIStats();
            setMessage(`Yummy! ${currentRecipe.name} berhasil! +${pointGain} poin! 🎉`, false);
            
            // animasi sukses, kosongkan panci
            clearPot();
            // ambil resep baru
            pickRandomRecipe();
            
            // cek special: jika completeRecipesCount kelipatan 4, tambahan bonus animal line
            if (completedRecipesCount % 4 === 0 && completedRecipesCount > 0) {
                setMessage(`👏 Resep ke-${completedRecipesCount}! ${ANIMALS[currentAnimalIndex].name} sangat bangga! +10 bonus`, false);
                currentScore += 10;
                updateUIStats();
            }
            // selalu cek jika sudah menyelesaikan 12 resep beri ucapan
            if (completedRecipesCount === 12) {
                setMessage(`🏆 Hebat! Kamu sudah menjadi Master Chef Hutan! 🏆`, false);
            }
        } else {
            // gagal
            setMessage(`Gagal! Bahan untuk ${currentRecipe.name} tidak sesuai. Perlu: ${currentRecipe.ingredients.join(' + ')}`, true);
            // penalti kecil: kurangi 5 poin tapi minimal 0
            currentScore = Math.max(0, currentScore - 5);
            updateUIStats();
            setMessage(`Duh, masakan gagal! -5 poin. Coba ulang resep!`, true);
            // panci tetap isi? biarkan saja agar bisa diedit / kita bisa kosongkan otomatis? biarkan agar pemain bisa ganti
            // Tapi lebih baik panci tetap isi, user bisa klik bahan untuk menghapus? sementara user bisa klik bahan tambah lagi atau reset? kita beri fitur: klik bahan di panci akan menghapus.
            // Agar lebih ramah, implementasi klik pada panci untuk hapus bahan.
        }
    }

    // Menambahkan bahan ke panci (jika belum penuh dan belum ada duplikat? resep kadang butuh 2 bahan beda, tidak membatasi jumlah maks kecuali panjang resep)
    function addIngredientToPot(ingredientId) {
        if (!currentRecipe) {
            setMessage("Tunggu resep baru selesai dimuat!", true);
            return;
        }
        // cek batasan maks bahan (tidak lebih dari panjang resep +2? biar fleksibel, tapi untuk mencegah spam kita batasi maks 5)
        if (potIngredients.length >= 6) {
            setMessage("Panci terlalu penuh! Masak dulu atau klik bahan di panci untuk membuang.", true);
            return;
        }
        // cek duplikat? beberapa resep butuh dua bahan berbeda, tetapi bisa saja dua bahan sama? tidak ada resep dengan dua bahan identik (tapi biarkan saja)
        potIngredients.push(ingredientId);
        updatePotDisplay();
        setMessage(`Menambahkan ${getIngredientName(ingredientId)} ke dalam wajan!`, false);
    }

    function getIngredientName(id) {
        const ing = AVAILABLE_INGREDIENTS.find(i => i.id === id);
        return ing ? ing.name : id;
    }

    // Hapus bahan dari panci ketika diklik pada elemen panci (klik emoji tertentu)
    function setupPotClickListener() {
        potContentDiv.addEventListener("click", (e) => {
            if (potIngredients.length === 0) {
                setMessage("Panci kosong, tidak ada yang bisa diambil.", false);
                return;
            }
            // hapus bahan terakhir (LIFO, mudah)
            const removed = potIngredients.pop();
            updatePotDisplay();
            setMessage(`Mengambil ${getIngredientName(removed)} dari panci.`, false);
        });
    }

    // Render inventori bahan
    function renderIngredients() {
        ingredientListDiv.innerHTML = "";
        AVAILABLE_INGREDIENTS.forEach(ing => {
            const card = document.createElement("div");
            card.className = "ingredient-card";
            card.setAttribute("data-id", ing.id);
            card.innerHTML = `
                <div class="ingredient-emoji">${ing.emoji}</div>
                <div class="ingredient-name">${ing.name}</div>
            `;
            card.addEventListener("click", (e) => {
                e.stopPropagation();
                addIngredientToPot(ing.id);
            });
            ingredientListDiv.appendChild(card);
        });
    }

    // fungsi reset game tapi tidak mereset progress? lebih baik kita buat tombol tersembunyi atau tidak perlu. Untuk kemudahan user, tambahkan tombol reset kecil di pojok? tapi biar rapi, kita tambahkan tombol reset di bawah message.
    function addResetButton() {
        const resetBtn = document.createElement("button");
        resetBtn.innerText = "🔄 Reset Game";
        resetBtn.style.background = "#c28a3e";
        resetBtn.style.border = "none";
        resetBtn.style.padding = "6px 16px";
        resetBtn.style.borderRadius = "40px";
        resetBtn.style.fontWeight = "bold";
        resetBtn.style.cursor = "pointer";
        resetBtn.style.marginTop = "10px";
        resetBtn.style.boxShadow = "0 3px 0
