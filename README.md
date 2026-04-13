# LARRP-server
LARRP officials website
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>LARRP</title>

<style>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: linear-gradient(180deg, #0d001a, #1a0033);
    color: white;
}

/* NAV */
nav {
    display: flex;
    justify-content: space-between;
    padding: 15px 40px;
    background: rgba(0,0,0,0.6);
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 20px;
    cursor: pointer;
}

nav a:hover {
    color: #c084fc;
}

/* HERO */
.hero {
    text-align: center;
    padding: 120px 20px 60px;
}

.hero h2 {
    color: #c084fc;
}

/* BUTTON */
.btn {
    display: inline-block;
    margin-top: 20px;
    padding: 12px 25px;
    background: #7c3aed;
    border-radius: 8px;
    cursor: pointer;
    transition: 0.3s;
}

.btn:hover {
    background: #a855f7;
}

/* FOUNDERS SECTION */
.founders {
    text-align: center;
    padding: 60px 20px;
}

.founders h2 {
    color: #c084fc;
    margin-bottom: 20px;
}

.founders-grid {
    display: flex;
    justify-content: center;
    gap: 20px;
    flex-wrap: wrap;
}

.founder-card {
    background: rgba(0,0,0,0.6);
    border: 1px solid #7c3aed;
    padding: 20px;
    border-radius: 12px;
    width: 220px;
    transition: 0.3s;
}

.founder-card:hover {
    transform: translateY(-5px);
    background: rgba(124, 58, 237, 0.2);
}

.founder-card h3 {
    color: #a855f7;
    margin-bottom: 10px;
}

/* FOOTER */
footer {
    text-align: center;
    padding: 20px;
    opacity: 0.7;
    font-size: 14px;
}

/* MODAL */
.modal {
    display: none;
    position: fixed;
    z-index: 999;
    left: 0;
    top: 0;
    width: 100%;
    height: 100%;
    background: rgba(0,0,0,0.8);
    opacity: 0;
    transition: opacity 0.3s ease;
}

.modal.show {
    display: block;
    opacity: 1;
}

.modal-content {
    background: #111;
    margin: 5% auto;
    padding: 20px;
    width: 90%;
    max-width: 700px;
    border-radius: 10px;
    max-height: 80vh;
    overflow-y: auto;
    transform: translateY(20px);
    transition: 0.3s;
}

.modal.show .modal-content {
    transform: translateY(0);
}

.close {
    float: right;
    cursor: pointer;
}

/* TABS */
.tabs {
    display: flex;
    gap: 10px;
    margin-bottom: 15px;
}

.tab {
    padding: 10px;
    background: #222;
    cursor: pointer;
    border-radius: 5px;
}

.tab.active {
    background: #7c3aed;
}

.rules {
    display: none;
}

.rules.active {
    display: block;
}
</style>
</head>

<body>

<nav>
    <div><b>LARRP</b></div>
    <div>
        <a onclick="scrollToTop()">Home</a>
        <a href="https://discord.gg/sFBc94VXhY" target="_blank">Discord</a>
        <a onclick="openRules()">Rules</a>
    </div>
</nav>

<!-- HERO -->
<div class="hero">
    <h2>Welcome to LARRP</h2>
    <p>Los Angeles Roleplay is a professional and immersive roleplay server focused on realism, structure, and high-quality experiences.</p>

    <div class="btn" onclick="openRules()">View Rules</div>
</div>

<!-- FOUNDERS -->
<div class="founders">
    <h2>Founders Team</h2>

    <div class="founders-grid">
        <div class="founder-card">
            <h3>Founder</h3>
            <p>Diego</p>
        </div>

        <div class="founder-card">
            <h3>Co-Founder</h3>
            <p>Tim (Website Creator)</p>
        </div>

        <div class="founder-card">
            <h3>Assistant Founder</h3>
            <p>Eli</p>
        </div>
    </div>
</div>

<!-- RULES MODAL -->
<div id="rulesModal" class="modal">
    <div class="modal-content">
        <span class="close" onclick="closeRules()">X</span>

        <h2>Server Rules</h2>

        <div class="tabs">
            <div class="tab active" onclick="showTab('game', event)">In-Game</div>
            <div class="tab" onclick="showTab('discord', event)">Discord</div>
        </div>

        <div id="game" class="rules active">
            <ol>
                <li>Play your role correctly.</li>
                <li>Respect all players.</li>
                <li>No metagaming / RDM / VDM.</li>
                <li>Follow staff instructions.</li>
                <li>No random combat.</li>
                <li>Respect RP injuries.</li>
                <li>No unrealistic actions.</li>
                <li>Keep chat clean.</li>
                <li>Follow Roblox rules.</li>
                <li>Report rule breaks properly.</li>
            </ol>
        </div>

        <div id="discord" class="rules">
            <ol>
                <li>Be respectful.</li>
                <li>No spam.</li>
                <li>No NSFW content.</li>
                <li>No advertising.</li>
                <li>Respect staff.</li>
                <li>No impersonation.</li>
                <li>Use correct channels.</li>
                <li>No toxicity.</li>
                <li>Keep usernames appropriate.</li>
                <li>Respect voice chat rules.</li>
            </ol>
        </div>

    </div>
</div>

<!-- FOOTER -->
<footer>
    © LARRP - Bring Roleplay back to Life
</footer>

<script>
function openRules() {
    const modal = document.getElementById("rulesModal");
    modal.style.display = "block";
    setTimeout(() => modal.classList.add("show"), 10);
}

function closeRules() {
    const modal = document.getElementById("rulesModal");
    modal.classList.remove("show");
    setTimeout(() => modal.style.display = "none", 300);
}

function showTab(tab, e) {
    document.querySelectorAll(".rules").forEach(el => el.classList.remove("active"));
    document.querySelectorAll(".tab").forEach(el => el.classList.remove("active"));

    document.getElementById(tab).classList.add("active");
    e.target.classList.add("active");
}

function scrollToTop() {
    window.scrollTo({ top: 0, behavior: 'smooth' });
}
</script>

</body>
</html>
