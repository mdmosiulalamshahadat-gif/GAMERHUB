<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Gamer's Hub - Discover Games</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 0; padding: 0; background-color: #f4f4f4; color: #333; }
        header { background-color: #333; color: white; text-align: center; padding: 20px; }
        .container { max-width: 1200px; margin: 0 auto; padding: 20px; }
        .game-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 20px; }
        .game-card { background: white; border-radius: 8px; box-shadow: 0 2px 5px rgba(0,0,0,0.1); overflow: hidden; }
        .game-card img { width: 100%; height: 200px; object-fit: cover; }
        .game-card h3 { margin: 10px; }
        .game-card p { margin: 10px; }
        .game-card a { display: inline-block; margin: 10px; padding: 10px 15px; background: #007bff; color: white; text-decoration: none; border-radius: 4px; }
        footer { text-align: center; padding: 20px; background: #333; color: white; }
    </style>
</head>
<body>
    <header>
        <h1>Gamer's Hub</h1>
        <p>Your ultimate destination for discovering awesome games!</p>
    </header>
    
    <div class="container">
        <section id="featured">
            <h2>Featured Games</h2>
            <div class="game-grid">
                <div class="game-card">
                    <img src="https://via.placeholder.com/300x200?text=Cyberpunk+2077" alt="Cyberpunk 2077">
                    <h3>Cyberpunk 2077</h3>
                    <p>An open-world RPG set in a dystopian future. Explore Night City and make choices that shape the story.</p>
                    <a href="https://store.steampowered.com/app/1091500/Cyberpunk_2077/" target="_blank">Learn More</a>
                </div>
                <div class="game-card">
                    <img src="https://via.placeholder.com/300x200?text=The+Witcher+3" alt="The Witcher 3">
                    <h3>The Witcher 3: Wild Hunt</h3>
                    <p>A fantasy RPG with deep storytelling, monster hunting, and epic quests.</p>
                    <a href="https://store.steampowered.com/app/292030/The_Witcher_3_Wild_Hunt/" target="_blank">Learn More</a>
                </div>
                <div class="game-card">
                    <img src="https://via.placeholder.com/300x200?text=Among+Us" alt="Among Us">
                    <h3>Among Us</h3>
                    <p>A multiplayer social deduction game. Work together or sabotage as an imposter.</p>
                    <a href="https://store.steampowered.com/app/945360/Among_Us/" target="_blank">Learn More</a>
                </div>
            </div>
        </section>
        
        <section id="categories">
            <h2>Game Categories</h2>
            <ul>
                <li><a href="#action">Action</a></li>
                <li><a href="#rpg">RPG</a></li>
                <li><a href="#indie">Indie</a></li>
            </ul>
        </section>
    </div>
    
    <footer>
        <p>&copy; 2023 Gamer's Hub. Built for gamers, by gamers.</p>
    </footer>
</body>
</html>
