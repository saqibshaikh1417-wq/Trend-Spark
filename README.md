<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TrendSpark: The Ultimate Viral Content Finder & Ideas Tool</title>
    <link rel="stylesheet" href="style.css">
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
</head>
<body>
    <div id="dashboard-container">
        <aside id="sidebar">
            <h1 class="logo">TrendSpark</h1>
            <nav>
                <ul>
                    <li class="active"><a href="#discover">✨ Discover Feed</a></li>
                    <li><a href="#niche-dive">🎯 My Niche Deep Dive</a></li>
                    <li><a href="#competitor">📊 Competitor Watch</a></li>
                    <li><a href="#analytics">📈 Analytics</a></li>
                </ul>
            </nav>
            <div class="user-info">
                <button class="cta-button secondary">Upgrade to Pro</button>
            </div>
        </aside>

        <main id="content-area">
            <header id="top-bar">
                <div class="search-module">
                    <input type="text" id="search-input" placeholder="Search for keywords, hashtags, or users (e.g., #AI, 'Web3')">
                    <button class="cta-button primary">Search</button>
                </div>
            </header>

            <div class="ad-placeholder">
                <p>— Ad Space: Maximize your monetization here —</p>
            </div>
            
            <section id="discover-feed">
                <h2>Trending Now <span class="sub-title">10,480 fresh ideas found</span></h2>
                <div class="filter-controls">
                    <button class="platform-filter active" data-platform="all">All</button>
                    <button class="platform-filter" data-platform="tiktok">TikTok</button>
                    <button class="platform-filter" data-platform="instagram">Instagram</button>
                    <button class="platform-filter" data-platform="youtube">YouTube</button>
                    
                    <select id="niche-select">
                        <option value="all">All Categories</option>
                        <option value="tech">Technology</option>
                        <option value="finance">Business & Finance</option>
                        <option value="beauty">Beauty & Fashion</option>
                        <option value="gaming">Gaming</option>
                    </select>
                </div>

                <div id="viral-content-grid">
                    </div>
            </section>
        </main>
    </div>
    <script src="app.js"></script>
</body>
</html>

/* --- Global Styles & Resets --- */
body {
    margin: 0;
    padding: 0;
    font-family: 'Poppins', sans-serif;
    background-color: #1a1a2e; /* Dark Mode Base */
    color: #e0e0e0;
}

#dashboard-container {
    display: flex;
    min-height: 100vh;
}

/* --- Sidebar Styling --- */
#sidebar {
    width: 250px;
    background-color: #2c2c44;
    padding: 20px 0;
    box-shadow: 2px 0 5px rgba(0, 0, 0, 0.5);
    display: flex;
    flex-direction: column;
    justify-content: space-between;
}

.logo {
    color: #64ffda; /* Electric Blue/Neon Green for "Spark" */
    text-align: center;
    margin-bottom: 40px;
    font-weight: 700;
}

#sidebar nav ul {
    list-style: none;
    padding: 0;
}

#sidebar nav ul li a {
    display: block;
    padding: 12px 20px;
    color: #c0c0c0;
    text-decoration: none;
    transition: background-color 0.3s, color 0.3s;
    font-weight: 600;
}

#sidebar nav ul li.active a,
#sidebar nav ul li a:hover {
    background-color: #3b3b5c;
    color: #ffffff;
    border-left: 4px solid #64ffda;
}

.user-info {
    padding: 20px;
    text-align: center;
}

/* --- Main Content Area --- */
#content-area {
    flex-grow: 1;
    padding: 30px;
    overflow-y: auto;
}

/* Top Bar and Search */
#top-bar {
    display: flex;
    justify-content: center;
    margin-bottom: 30px;
}

.search-module {
    display: flex;
    width: 100%;
    max-width: 800px;
    border-radius: 8px;
    overflow: hidden;
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
}

#search-input {
    flex-grow: 1;
    padding: 15px 20px;
    border: none;
    font-size: 16px;
    background-color: #3b3b5c;
    color: #e0e0e0;
}
#search-input::placeholder {
    color: #a0a0a0;
}

/* --- Buttons and Call-to-Action (CTA) --- */
.cta-button {
    padding: 12px 25px;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    font-weight: 600;
    transition: background-color 0.3s;
}
.primary {
    background-color: #64ffda; /* Electric accent color */
    color: #1a1a2e;
}
.primary:hover {
    background-color: #8affeb;
}
.secondary {
    background-color: #4a4a68;
    color: #ffffff;
}
.secondary:hover {
    background-color: #5d5d7d;
}

/* --- Filter Controls --- */
.sub-title {
    font-size: 14px;
    font-weight: 400;
    color: #a0a0a0;
    margin-left: 10px;
}

.filter-controls {
    display: flex;
    gap: 15px;
    margin: 20px 0 30px 0;
    flex-wrap: wrap;
}

.platform-filter, #niche-select {
    padding: 10px 18px;
    border-radius: 6px;
    background-color: #3b3b5c;
    color: #e0e0e0;
    border: 1px solid #4a4a68;
    cursor: pointer;
    transition: all 0.2s;
}

.platform-filter.active, .platform-filter:hover {
    background-color: #64ffda;
    color: #1a1a2e;
    font-weight: 600;
}

/* --- Content Grid & Cards --- */
#viral-content-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
    gap: 25px;
}

.content-card {
    background-color: #2c2c44;
    padding: 20px;
    border-radius: 12px;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.3);
    border-left: 5px solid transparent;
    transition: transform 0.2s, border-left-color 0.2s;
    display: flex;
    flex-direction: column;
}

.content-card:hover {
    transform: translateY(-5px);
    border-left-color: #64ffda;
}

.content-card h3 {
    margin-top: 0;
    color: #ffffff;
    font-size: 18px;
    min-height: 54px;
}

.metrics p {
    margin: 5px 0;
    font-size: 14px;
}

.platform-tag {
    font-weight: 600;
    padding: 4px 8px;
    border-radius: 4px;
    margin-right: 10px;
    font-size: 12px;
}

/* Platform Tag Colors (for static look) */
.tag-tiktok { background-color: #ee1d52; color: #fff; }
.tag-instagram { background-color: #833ab4; color: #fff; }
.tag-youtube { background-color: #ff0000; color: #fff; }

.virality-score span {
    font-weight: 700;
    color: #64ffda;
    font-size: 1.1em;
}

.ai-button {
    margin-top: 15px;
    padding: 8px 15px;
    background-color: #5d5d7d;
}

/* --- Ad Placeholder Styling --- */
.ad-placeholder {
    width: 100%;
    height: 100px;
    background-color: #3b3b5c;
    border: 1px dashed #64ffda;
    display: flex;
    justify-content: center;
    align-items: center;
    margin-bottom: 30px;
    border-radius: 8px;
    font-size: 14px;
    color: #a0a0a0;
}

/* --- Responsive Adjustments --- */
@media (max-width: 768px) {
    #dashboard-container {
        flex-direction: column;
    }
    #sidebar {
        width: 100%;
        height: auto;
        padding: 10px 0;
        box-shadow: 0 2px 5px rgba(0, 0, 0, 0.5);
    }
    #sidebar nav ul {
        display: flex;
        justify-content: space-around;
        margin-bottom: 10px;
    }
    #sidebar nav ul li a {
        padding: 8px 10px;
        text-align: center;
        border-left: none !important; /* Override desktop border */
    }
    .logo, .user-info {
        display: none; /* Hide for mobile navigation simplicity */
    }
    #content-area {
        padding: 20px 15px;
    }
    .search-module {
        max-width: 100%;
    }
}

// Function to format numbers (e.g., 1200000 -> 1.2M)
function formatNumber(num) {
    if (num >= 1000000) {
        return (num / 1000000).toFixed(1) + 'M';
    }
    if (num >= 1000) {
        return (num / 1000).toFixed(0) + 'K';
    }
    return num;
}

// Static Placeholder Data (This is where your real API data would go)
const TRENDING_DATA = [
    { id: 1, title: "The new $30 AI tool that kills Photoshop", platform: "YouTube", views: 4500000, score: 92, niche: "tech", tag: "tag-youtube" },
    { id: 2, title: "Day 1 of following the 5am routine (it actually worked!)", platform: "TikTok", views: 1800000, score: 95, niche: "finance", tag: "tag-tiktok" },
    { id: 3, title: "Reel: 3 makeup hacks for a natural glow", platform: "Instagram", views: 780000, score: 88, niche: "beauty", tag: "tag-instagram" },
    { id: 4, title: "Why are all big companies using this one design philosophy?", platform: "YouTube", views: 2300000, score: 90, niche: "tech", tag: "tag-youtube" },
    { id: 5, title: "Stop guessing, start coding: Learning the JAMstack in 24 hours.", platform: "TikTok", views: 920000, score: 85, niche: "tech", tag: "tag-tiktok" },
    { id: 6, title: "The 5-minute home workout that changed my life (Reel)", platform: "Instagram", views: 550000, score: 94, niche: "beauty", tag: "tag-instagram" },
    { id: 7, title: "I built a viral app in 3 days with no code (Case Study)", platform: "YouTube", views: 1100000, score: 87, niche: "finance", tag: "tag-youtube" },
    { id: 8, title: "The fastest way to beat the final Elden Ring boss", platform: "TikTok", views: 3200000, score: 91, niche: "gaming", tag: "tag-tiktok" },
];

function renderCards(platformFilter, nicheFilter) {
    const grid = document.getElementById('viral-content-grid');
    grid.innerHTML = ''; // Clear existing cards

    let filteredData = TRENDING_DATA.filter(item => {
        const platformMatch = platformFilter === 'all' || item.platform.toLowerCase() === platformFilter;
        const nicheMatch = nicheFilter === 'all' || item.niche === nicheFilter;
        return platformMatch && nicheMatch;
    });

    if (filteredData.length === 0) {
        grid.innerHTML = '<p style="grid-column: 1 / -1; text-align: center; color: #a0a0a0;">No trending content found for these filters. Try a different combination!</p>';
        return;
    }

    filteredData.forEach(item => {
        const card = document.createElement('div');
        card.className = 'content-card';
        card.innerHTML = `
            <h3>${item.title}</h3>
            <div class="metrics">
                <p>Platform: <span class="platform-tag ${item.tag}">${item.platform}</span></p>
                <p>Views: <strong>${formatNumber(item.views)}</strong></p>
                <p class="virality-score">Virality Score: <span>${item.score}%</span></p>
            </div>
            <button class="cta-button primary ai-button">🧠 Generate Hook Ideas (Pro)</button>
        `;
        grid.appendChild(card);
    });
}

// Initial setup and event listeners
document.addEventListener('DOMContentLoaded', () => {
    // Platform Filters
    document.querySelectorAll('.platform-filter').forEach(button => {
        button.addEventListener('click', (e) => {
            document.querySelectorAll('.platform-filter').forEach(btn => btn.classList.remove('active'));
            e.target.classList.add('active');
            
            const platform = e.target.dataset.platform;
            const niche = document.getElementById('niche-select').value;
            renderCards(platform, niche);
        });
    });

    // Niche Filter Dropdown
    document.getElementById('niche-select').addEventListener('change', (e) => {
        const platform = document.querySelector('.platform-filter.active').dataset.platform;
        const niche = e.target.value;
        renderCards(platform, niche);
    });

    // Initial load of content
    renderCards('all', 'all');
});
