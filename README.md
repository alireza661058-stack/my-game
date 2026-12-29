# my-game
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0">
<title>به دنبال حقیقت</title>

<style>
*{
    box-sizing:border-box;
    font-family:Tahoma,Arial,sans-serif;
}

body{
    margin:0;
    background:#10091d;
    color:#fff;
    min-height:100vh;
}

button{
    font-family:inherit;
    cursor:pointer;
    border:0;
}

.header{
    position:sticky;
    top:0;
    z-index:50;
    background:#1b102d;
    border-bottom:1px solid #392052;
    padding:12px;
}

.header-row{
    display:flex;
    justify-content:space-between;
    align-items:center;
    gap:8px;
}

.logo{
    font-size:19px;
    font-weight:bold;
    color:#d7a8ff;
}

.resources{
    display:flex;
    gap:7px;
    flex-wrap:wrap;
    justify-content:center;
}

.resource{
    background:#28153e;
    padding:7px 10px;
    border-radius:12px;
    font-size:13px;
}

.container{
    max-width:1100px;
    margin:auto;
    padding:15px;
    padding-bottom:90px;
}

.page{
    display:none;
}

.page.active{
    display:block;
}

.card{
    background:#1c112c;
    border:1px solid #392052;
    border-radius:18px;
    padding:15px;
    margin-bottom:14px;
    box-shadow:0 8px 25px rgba(0,0,0,.2);
}

.title{
    font-size:22px;
    font-weight:bold;
    margin-bottom:14px;
    color:#e4c4ff;
}

.subtitle{
    color:#aaa0b5;
    font-size:13px;
}

.main-country{
    min-height:250px;
    display:flex;
    flex-direction:column;
    justify-content:flex-end;
    overflow:hidden;
    position:relative;
    background:
        linear-gradient(to top,rgba(8,3,15,.95),rgba(8,3,15,.25)),
        linear-gradient(135deg,#47205f,#1c1638);
}

.country-art{
    position:absolute;
    inset:0;
    opacity:.3;
    font-size:100px;
    display:flex;
    align-items:center;
    justify-content:center;
}

.country-info{
    position:relative;
    z-index:2;
}

.country-name{
    font-size:30px;
    font-weight:bold;
}

.landmark{
    color:#d7b8e9;
    margin-top:5px;
}

.cups{
    margin-top:10px;
    display:inline-block;
    background:#241536;
    padding:8px 12px;
    border-radius:12px;
}

.big-btn{
    width:100%;
    padding:16px;
    border-radius:15px;
    background:linear-gradient(135deg,#8c3dca,#5a2190);
    color:white;
    font-size:18px;
    font-weight:bold;
    margin-top:12px;
}

.secondary{
    background:#2b1940;
    color:#eee;
    padding:12px;
    border-radius:12px;
}

.danger{
    background:#702d42;
}

.success{
    background:#27644b;
}

.grid{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(150px,1fr));
    gap:10px;
}

.char-card{
    background:#211332;
    border:1px solid #3b2254;
    border-radius:16px;
    padding:12px;
    text-align:center;
    transition:.2s;
}

.char-card:hover{
    transform:translateY(-2px);
    border-color:#9c52d0;
}

.char-icon{
    height:75px;
    display:flex;
    justify-content:center;
    align-items:center;
    font-size:48px;
}

.char-name{
    font-weight:bold;
    margin:5px 0;
}

.role{
    font-size:11px;
    color:#bba5ca;
}

.stat{
    display:flex;
    justify-content:space-between;
    margin:6px 0;
    font-size:13px;
}

.progress{
    width:100%;
    height:8px;
    background:#35223f;
    border-radius:10px;
    overflow:hidden;
}

.progress span{
    display:block;
    height:100%;
    background:#b75bea;
}

.search{
    width:100%;
    padding:13px;
    border-radius:13px;
    border:1px solid #44275a;
    background:#160c23;
    color:#fff;
    outline:none;
    margin-bottom:12px;
}

.nav{
    position:fixed;
    bottom:0;
    left:0;
    right:0;
    z-index:100;
    background:#170d25;
    border-top:1px solid #392052;
    display:flex;
    justify-content:center;
    overflow-x:auto;
}

.nav button{
    min-width:82px;
    padding:9px 5px;
    background:none;
    color:#aaa;
    font-size:11px;
}

.nav button.active{
    color:#d56dff;
}

.nav-icon{
    font-size:20px;
    display:block;
    margin-bottom:3px;
}.modal{
    position:fixed;
    inset:0;
    z-index:200;
    background:rgba(0,0,0,.78);
    display:none;
    align-items:center;
    justify-content:center;
    padding:15px;
}

.modal.show{
    display:flex;
}

.modal-box{
    background:#1d102d;
    border:1px solid #573174;
    border-radius:20px;
    padding:20px;
    width:min(600px,100%);
    max-height:90vh;
    overflow:auto;
}

.modal-title{
    font-size:21px;
    font-weight:bold;
    color:#e4c4ff;
    margin-bottom:12px;
}

.close{
    float:left;
    background:#42234f;
    color:white;
    padding:6px 10px;
    border-radius:9px;
}

.attack-box{
    background:#241536;
    border:1px solid #422957;
    border-radius:14px;
    padding:12px;
    margin:8px 0;
}

.attack-name{
    font-weight:bold;
    color:#d987ff;
}

.attack-description{
    color:#bbb;
    font-size:13px;
    margin-top:5px;
    line-height:1.8;
}

.small-btn{
    background:#3a2050;
    color:white;
    padding:8px 11px;
    border-radius:9px;
    margin:3px;
}

.locked{
    opacity:.45;
}

.map-country{
    display:flex;
    align-items:center;
    gap:10px;
    padding:12px;
    background:#20132f;
    border:1px solid #38204d;
    border-radius:13px;
    margin-bottom:8px;
}

.map-country.current{
    border-color:#be5eea;
}

.map-number{
    width:32px;
    height:32px;
    border-radius:50%;
    display:flex;
    align-items:center;
    justify-content:center;
    background:#35204a;
}

.chest{
    background:#21132f;
    border:1px solid #432653;
    border-radius:17px;
    padding:15px;
    text-align:center;
}

.chest-icon{
    font-size:55px;
}

.chest-time{
    color:#c7abc9;
    margin:7px;
}

.badge{
    display:inline-block;
    padding:4px 8px;
    border-radius:8px;
    background:#38204c;
    font-size:11px;
}

.battle-arena{
    background:
        radial-gradient(circle at center,#35204a,#110919 70%);
    border-radius:20px;
    padding:15px;
}

.team{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:8px;
}

.fighter{
    background:#21132f;
    border:1px solid #432653;
    border-radius:14px;
    padding:10px;
    text-align:center;
}

.fighter.dead{
    opacity:.45;
}

.fighter-icon{
    font-size:40px;
}

.hp{
    background:#3a1c2b;
    height:8px;
    border-radius:10px;
    overflow:hidden;
}

.hp span{
    display:block;
    height:100%;
    background:#4bd67b;
}

.battle-actions{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:8px;
    margin-top:15px;
}

.battle-actions button{
    background:#54217b;
    color:#fff;
    padding:12px 5px;
    border-radius:12px;
}

.battle-actions button:disabled{
    opacity:.35;
}

.timer{
    text-align:center;
    font-size:25px;
    font-weight:bold;
    color:#ffca66;
    margin:10px;
}

.log{
    background:#120a1b;
    border-radius:12px;
    padding:10px;
    height:130px;
    overflow:auto;
    font-size:12px;
    line-height:1.9;
}

.reward{
    display:flex;
    justify-content:space-between;
    align-items:center;
    background:#21132f;
    padding:12px;
    border-radius:12px;
    margin-bottom:8px;
}

.challenge-stage{
    background:#21132f;
    border:1px solid #3c2350;
    padding:14px;
    border-radius:14px;
    margin-bottom:8px;
}

.profile-avatar{
    font-size:70px;
    text-align:center;
}

.toast{
    position:fixed;
    left:50%;
    transform:translateX(-50%);
    bottom:80px;
    z-index:500;
    background:#321c43;
    border:1px solid #71448d;
    color:#fff;
    padding:12px 18px;
    border-radius:12px;
    display:none;
}

.toast.show{
    display:block;
}

.row{
    display:flex;
    gap:8px;
    flex-wrap:wrap;
}

.row>*{
    flex:1;
    min-width:130px;
}

.center{
    text-align:center;
}

hr{
    border:0;
    border-top:1px solid #392052;
    margin:15px 0;
}

@media(max-width:500px){
    .team{
        grid-template-columns:repeat(3,1fr);
    }

    .fighter{
        padding:6px 3px;
        font-size:11px;
    }

    .fighter-icon{
        font-size:30px;
    }

    .nav button{
        min-width:68px;
    }
}
</style>
</head>

<body><header class="header">
    <div class="header-row">
        <div class="logo">🔎 به دنبال حقیقت</div>

        <div class="resources">
            <div class="resource">🪙 <span id="coins">3000</span></div>
            <div class="resource">💚 <span id="emeralds">24</span></div>
            <div class="resource">🏆 <span id="cups">0</span></div>
        </div>

        <button class="secondary" onclick="openPage('profile')">👤</button>
    </div>
</header>

<main class="container">

<!-- HOME -->
<section id="home" class="page active">

    <div class="card main-country">
        <div class="country-art" id="countryArt">🏛️</div>

        <div class="country-info">
            <div class="subtitle">کشور فعلی</div>
            <div class="country-name" id="currentCountry">ایران</div>
            <div class="landmark" id="currentLandmark">
                شیراز • تخت جمشید
            </div>

            <div class="cups">
                🏆 کاپ: <span id="homeCups">0</span>
            </div>
        </div>
    </div>

    <button class="big-btn" onclick="startBattle()">
        ⚔️ شروع مبارزه
    </button>

    <button class="big-btn secondary" onclick="openPage('challenge')">
        🏆 چالش ۱۳ مرحله‌ای
    </button>

    <div class="card">
        <div class="title">📌 وضعیت بازی</div>

        <div class="stat">
            <span>کشور باز شده</span>
            <b id="countryCount">1</b>
        </div>

        <div class="stat">
            <span>تعداد شخصیت‌ها</span>
            <b id="ownedCount">4</b>
        </div>

        <div class="stat">
            <span>مرحله چالش</span>
            <b id="challengeInfo">1</b>
        </div>
    </div>

</section>

<!-- CHARACTERS -->
<section id="characters" class="page">

    <div class="title">🦸 شخصیت‌ها</div>

    <input
        id="characterSearch"
        class="search"
        placeholder="جستجوی شخصیت..."
        oninput="renderCharacters()"
    >

    <div class="card">
        <div class="subtitle">
            برای دیدن اطلاعات، حملات و ارتقای شخصیت روی آن بزن.
        </div>
    </div>

    <div id="characterGrid" class="grid"></div>

</section>

<!-- SHOP -->
<section id="shop" class="page">

    <div class="title">🛒 فروشگاه</div>

    <div class="grid">

        <div class="chest">
            <div class="chest-icon">🪵</div>
            <b>صندوق چوبی</b>
            <div class="chest-time">۱ دقیقه</div>
            <button class="small-btn" onclick="buyChest('wood')">
                دریافت
            </button>
        </div>

        <div class="chest">
            <div class="chest-icon">⚙️</div>
            <b>صندوق آهنی</b>
            <div class="chest-time">۵ دقیقه</div>
            <button class="small-btn" onclick="buyChest('iron')">
                دریافت
            </button>
        </div>

        <div class="chest">
            <div class="chest-icon">😈</div>
            <b>صندوق اهریمنی</b>
            <div class="chest-time">۱ ساعت</div>
            <button class="small-btn" onclick="buyChest('demon')">
                دریافت
            </button>
        </div>

        <div class="chest">
            <div class="chest-icon">👑</div>
            <b>صندوق خدا</b>
            <div class="chest-time">۸ ساعت</div>
            <button class="small-btn" onclick="buyChest('god')">
                دریافت
            </button>
        </div>

    </div>

    <div class="card">
        <div class="title">💚 باز کردن فوری</div>

        <div class="stat">
            <span>چوبی</span>
            <b>۳ 💚</b>
        </div>

        <div class="stat">
            <span>آهنی</span>
            <b>۱۰ 💚</b>
        </div>

        <div class="stat">
            <span>اهریمنی</span>
            <b>۲۳ 💚</b>
        </div>

        <div class="stat">
            <span>خدا</span>
            <b>۶۶ 💚</b>
        </div>
    </div><div class="card">
        <div class="title">🎫 کارت تغییر نام</div>
        <div class="subtitle">
            قیمت: ۶ زمرد
        </div>
        <button class="small-btn" onclick="buyNameCard()">
            خرید کارت
        </button>
    </div>

    <div id="future-shop-items"></div>

</section>

<!-- CHESTS -->
<section id="chests" class="page">

    <div class="title">🎁 صندوق‌ها</div>

    <div class="card">
        <div class="stat">
            <span>اسلات فعال</span>
            <b><span id="activeChestCount">0</span>/4</b>
        </div>

        <div class="stat">
            <span>انبار</span>
            <b><span id="storedChestCount">0</span>/7</b>
        </div>
    </div>

    <div id="chestList" class="grid"></div>

</section>

<!-- MAP -->
<section id="map" class="page">

    <div class="title">🗺️ سفر دور دنیا</div>

    <div class="card">
        <div class="subtitle">
            هر کشور با رسیدن به کاپ موردنیاز باز می‌شود.
            ورود برای اولین بار: ۱۰۰۰ سکه + ۲۰ زمرد.
        </div>
    </div>

    <div id="mapList"></div>

</section>

<!-- REWARDS -->
<section id="rewards" class="page">

    <div class="title">🎁 جوایز من</div>

    <div id="rewardList"></div>

</section>

<!-- CHALLENGE -->
<section id="challenge" class="page">

    <div class="title">🏆 چالش ۱۳ مرحله‌ای</div>

    <div class="card">
        <div class="stat">
            <span>مرحله فعلی</span>
            <b id="challengeStage">1</b>
        </div>

        <div class="stat">
            <span>باخت‌ها</span>
            <b id="challengeLosses">0/3</b>
        </div>

        <div class="stat">
            <span>جان‌های خریداری‌شده</span>
            <b id="challengeLives">0/2</b>
        </div>

        <button class="big-btn" onclick="playChallenge()">
            ⚔️ شروع مرحله
        </button>
    </div>

    <div id="challengeStages"></div>

</section>

<!-- GROUP -->
<section id="group" class="page">

    <div class="title">👥 گروه</div>

    <div class="card">
        <div class="subtitle">
            حداکثر اعضا: ۶۴ نفر<br>
            ورود فقط با دعوت<br>
            ساخت گروه: ۱۵۰۰ سکه + ۵ زمرد
        </div>

        <button class="big-btn" onclick="createGroup()">
            ➕ ساخت گروه
        </button>
    </div>

    <div class="card">
        <div class="title">🏆 رتبه‌بندی گروه</div>

        <div class="reward">
            <span>🥇 بازیکن ۱</span>
            <b>12000 🏆</b>
        </div>

        <div class="reward">
            <span>🥈 بازیکن ۲</span>
            <b>10500 🏆</b>
        </div>

        <div class="reward">
            <span>🥉 بازیکن ۳</span>
            <b>8700 🏆</b>
        </div>

        <div class="subtitle">
            رتبه‌بندی بر اساس تعداد کاپ است و گروه جایزه ندارد.
        </div>
    </div>

</section>

<!-- PROFILE -->
<section id="profile" class="page">

    <div class="title">👤 پروفایل</div>

    <div class="card center">
        <div class="profile-avatar">🧑‍🎮</div>

        <h2 id="playerName">بازیکن</h2>

        <div class="subtitle">
            کاپ: <span id="profileCups">0</span>
        </div>

        <button class="small-btn" onclick="changeName()">
            تغییر نام
        </button>
    </div>

    <div class="card">
        <div class="title">📊 آمار</div>

        <div class="stat">
            <span>برد</span>
            <b id="wins">0</b>
        </div>

        <div class="stat">
            <span>باخت</span>
            <b id="losses">0</b>
        </div>

        <div class="stat">
            <span>مجموع مبارزات</span>
            <b id="matches">0</b>
        </div>
    </div>

    <div class="card">
        <div class="title">⚠️ قانون فعالیت</div>
        <div class="subtitle">
            اگر بازیکن بیشتر از ۱۴ سال وارد بازی نشود،
            حساب بازی به صورت خودکار حذف می‌شود.
        </div>
    </div>

</section>

<!-- SETTINGS -->
<section id="settings" class="page">

    <div class="title">⚙️ تنظیمات</div>

    <div class="card">

        <div class="title">🌐 زبان</div><select id="languageSelect" class="search">
            <option>فارسی</option>
            <option>English</option>
            <option>Türkçe</option>
            <option>中文</option>
            <option>日本語</option>
            <option>Русский</option>
            <option>Français</option>
            <option>Español</option>
        </select>

    </div>

    <div class="card">

        <div class="title">🎵 موسیقی</div>

        <div class="subtitle">
            ۱۲ موسیقی قابل انتخاب برای موسیقی عادی بازی
        </div>

        <select class="search" id="musicSelect">
            <option>موسیقی ۱</option>
            <option>موسیقی ۲</option>
            <option>موسیقی ۳</option>
            <option>موسیقی ۴</option>
            <option>موسیقی ۵</option>
            <option>موسیقی ۶</option>
            <option>موسیقی ۷</option>
            <option>موسیقی ۸</option>
            <option>موسیقی ۹</option>
            <option>موسیقی ۱۰</option>
            <option>موسیقی ۱۱</option>
            <option>موسیقی ۱۲</option>
        </select>

        <div class="subtitle">
            موسیقی برد فقط هنگام برد به مدت ۱۵ ثانیه پخش می‌شود.
        </div>

    </div>

    <div class="card">

        <button class="big-btn secondary" onclick="showTutorial()">
            📖 مشاهده دوباره آموزش
        </button>

        <button class="big-btn danger" onclick="resetGame()">
            🗑️ پاک کردن اطلاعات بازی
        </button>

    </div>

</section>

<!-- BATTLE -->
<section id="battle" class="page">

    <div class="title">⚔️ مبارزه</div>

    <div class="battle-arena">

        <div class="center">
            <span class="badge" id="battleDifficulty">
                معمولی
            </span>
        </div>

        <div class="timer" id="battleTimer">
            25
        </div>

        <h3>دشمن</h3>

        <div id="enemyTeam" class="team"></div>

        <hr>

        <h3>تیم شما</h3>

        <div id="playerTeam" class="team"></div>

        <div class="card">
            <div class="subtitle">
                ابتدا شخصیت مهاجم را انتخاب کن، سپس هدف را انتخاب کن.
            </div>

            <div id="selectedInfo"></div>
        </div>

        <div class="battle-actions">

            <button id="attack1Btn" onclick="useAttack(1)">
                ⚔️ حمله ۱
            </button>

            <button id="attack2Btn" onclick="useAttack(2)">
                🌟 حمله ۲
            </button>

            <button id="rageBtn" onclick="useAttack(3)">
                🔥 خشم
            </button>

        </div>

        <div class="log" id="battleLog"></div>

    </div>

</section>

</main>

<!-- NAV -->
<nav class="nav">

    <button onclick="openPage('home')" class="active">
        <span class="nav-icon">🏠</span>
        خانه
    </button>

    <button onclick="openPage('characters')">
        <span class="nav-icon">🦸</span>
        شخصیت‌ها
    </button>

    <button onclick="openPage('shop')">
        <span class="nav-icon">🛒</span>
        فروشگاه
    </button>

    <button onclick="openPage('chests')">
        <span class="nav-icon">🎁</span>
        صندوق‌ها
    </button>

    <button onclick="openPage('map')">
        <span class="nav-icon">🗺️</span>
        نقشه
    </button>

    <button onclick="openPage('rewards')">
        <span class="nav-icon">🏅</span>
        جوایز
    </button>

    <button onclick="openPage('group')">
        <span class="nav-icon">👥</span>
        گروه
    </button>

    <button onclick="openPage('settings')">
        <span class="nav-icon">⚙️</span>
        تنظیمات
    </button>

</nav>

<!-- CHARACTER MODAL -->
<div class="modal" id="characterModal">

    <div class="modal-box">

        <button class="close" onclick="closeModal('characterModal')">
            ✕
        </button>

        <div id="characterDetails"></div>

    </div>

</div>

<!-- ATTACK MODAL -->
<div class="modal" id="attackModal">

    <div class="modal-box">

        <button class="close" onclick="closeModal('attackModal')">
            ✕
        </button>
        <div id="attackDetails"></div>

    </div>

</div>

<!-- TUTORIAL -->
<div class="modal" id="tutorialModal">

    <div class="modal-box">

        <div class="modal-title">
            📖 آموزش بازی
        </div>

        <p>
            به بازی «به دنبال حقیقت» خوش آمدی!
        </p>

        <div class="attack-box">
            <b>۱. صفحه اصلی</b>
            <div class="attack-description">
                از اینجا می‌توانی وارد مبارزه شوی و کشور فعلی خودت را ببینی.
            </div>
        </div>

        <div class="attack-box">
            <b>۲. شخصیت‌ها</b>
            <div class="attack-description">
                برای هر مبارزه ۳ شخصیت انتخاب می‌کنی.
                هر شخصیت سه حمله دارد.
            </div>
        </div>

        <div class="attack-box">
            <b>۳. مبارزه</b>
            <div class="attack-description">
                خودت مشخص می‌کنی کدام شخصیت حمله کند و به چه هدفی حمله شود.
                زمان هر نوبت ۲۵ ثانیه است.
            </div>
        </div>

        <div class="attack-box">
            <b>۴. خشم</b>
            <div class="attack-description">
                قدرت سوم هر شخصیت با پر شدن نوار خشم فعال می‌شود.
            </div>
        </div>

        <div class="attack-box">
            <b>۵. صندوق‌ها</b>
            <div class="attack-description">
                صندوق‌ها کارت شخصیت، کارت حمله، کارت خشم و جوایز مختلف دارند.
            </div>
        </div>

        <div class="attack-box">
            <b>۶. ارتقا</b>
            <div class="attack-description">
                شخصیت‌ها تا سطح ۱۵ و حمله‌ها نیز تا سطح ۱۵ قابل ارتقا هستند.
            </div>
        </div>

        <div class="attack-box">
            <b>۷. نقشه</b>
            <div class="attack-description">
                با افزایش کاپ کشورهای جدید باز می‌شوند.
                ورود به کشور جدید برای اولین بار جایزه دارد.
            </div>
        </div>

        <button class="big-btn" onclick="closeModal('tutorialModal')">
            شروع بازی 🎮
        </button>

    </div>

</div>

<div id="toast" class="toast"></div>

<script>

/* =========================
   DATA
========================= */

const countries = [
    {name:"ایران", cups:0, city:"شیراز", landmark:"تخت جمشید", icon:"🏛️"},
    {name:"ترکیه", cups:3000, city:"استانبول", landmark:"مسجد ایاصوفیه", icon:"🕌"},
    {name:"لبنان", cups:3600, city:"بیروت", landmark:"صخره‌های روشه", icon:"🌊"},
    {name:"عربستان سعودی", cups:4200, city:"ریاض", landmark:"برج مرکز پادشاهی", icon:"🏙️"},
    {name:"مصر", cups:4900, city:"قاهره", landmark:"اهرام جیزه", icon:"🔺"},
    {name:"یونان", cups:5700, city:"آتن", landmark:"آکروپولیس", icon:"🏛️"},
    {name:"ایتالیا", cups:6600, city:"رم", landmark:"کولوسئوم", icon:"🏟️"},
    {name:"فرانسه", cups:7500, city:"پاریس", landmark:"برج ایفل", icon:"🗼"},
    {name:"بلژیک", cups:8500, city:"بروکسل", landmark:"اتمیوم", icon:"⚛️"},
    {name:"هلند", cups:9500, city:"آمستردام", landmark:"کانال‌های آمستردام", icon:"🌷"},
    {name:"آلمان", cups:10500, city:"برلین", landmark:"دروازه براندنبورگ", icon:"🏛️"},
    {name:"انگلستان", cups:11500, city:"لندن", landmark:"برج ساعت بیگ بن", icon:"🕰️"},
    {name:"پرتغال", cups:12500, city:"لیسبون", landmark:"برج بلم", icon:"🏰"},
    {name:"آرژانتین", cups:13500, city:"بوئنوس آیرس", landmark:"اوبلیسک", icon:"🗼"},
    {name:"برزیل", cups:14500, city:"ریودوژانیرو", landmark:"مجسمه مسیح", icon:"🗿"},
    {name:"مکزیک", cups:15500, city:"مکزیکوسیتی", landmark:"چیچن ایتزا", icon:"🏛️"},
    {name:"آمریکا", cups:16000, city:"نیویورک", landmark:"مجسمه آزادی", icon:"🗽"},
    {name:"کانادا", cups:16500, city:"تورنتو", landmark:"برج CN", icon:"🗼"},
    {name:"روسیه", cups:17000, city:"مسکو", landmark:"کاخ کرمل
