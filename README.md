# chuck8282-webproject
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>2026 Sneaker Release Calendar</title>
    <style>
        :root {
            --bg-color: #0f0f0f;
            --card-bg: #1a1a1a;
            --accent: #e63946;
            --text-main: #ffffff;
            --text-dim: #a0a0a0;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-main);
            margin: 0;
            padding: 20px;
        }

        header {
            text-align: center;
            padding: 40px 0;
            border-bottom: 1px solid #333;
        }

        h1 {
            font-size: 2.5rem;
            text-transform: uppercase;
            letter-spacing: 4px;
            margin: 0;
        }

        .subtitle {
            color: var(--accent);
            font-weight: bold;
            margin-top: 10px;
        }

        .container {
            max-width: 1200px;
            margin: 40px auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 25px;
        }

        .sneaker-card {
            background: var(--card-bg);
            border-radius: 12px;
            overflow: hidden;
            transition: transform 0.3s ease;
            border: 1px solid #222;
        }

        .sneaker-card:hover {
            transform: translateY(-5px);
            border-color: var(--accent);
        }

        .card-content {
            padding: 20px;
        }

        .date-badge {
            background: var(--accent);
            padding: 5px 12px;
            font-size: 0.8rem;
            border-radius: 4px;
            display: inline-block;
            margin-bottom: 10px;
        }

        .brand {
            color: var(--text-dim);
            text-transform: uppercase;
            font-size: 0.85rem;
            display: block;
            margin-bottom: 5px;
        }

        .model {
            font-size: 1.4rem;
            font-weight: bold;
            margin-bottom: 10px;
            display: block;
        }

        .price {
            color: #4ade80;
            font-family: monospace;
            font-size: 1.1rem;
        }

        footer {
            text-align: center;
            padding: 60px 0;
            color: var(--text-dim);
            font-size: 0.9rem;
        }
    </style>
</head>
<body>

    <header>
        <h1>Drop Tracker 2026</h1>
        <div class="subtitle">Upcoming Heat & Rumored Releases</div>
    </header>

    <div class="container">
        
        <article class="sneaker-card">
            <div class="card-content">
                <span class="date-badge">APRIL 11, 2026</span>
                <span class="brand">Adidas x Pharrell Williams</span>
                <span class="model">Yoga Vario Mesh "White/Green"</span>
                <span class="price">$140</span>
            </div>
        </article>

        <article class="sneaker-card">
            <div class="card-content">
                <span class="date-badge">APRIL 18, 2026</span>
                <span class="brand">Adidas</span>
                <span class="model">Hardies Gazelle "Rust Orange"</span>
                <span class="price">$120</span>
            </div>
        </article>

        <article class="sneaker-card">
            <div class="card-content">
                <span class="date-badge">MAY 2026</span>
                <span class="brand">Nike</span>
                <span class="model">Alphafly 4 "Volt Pack"</span>
                <span class="price">$285</span>
            </div>
        </article>

        <article class="sneaker-card">
            <div class="card-content">
                <span class="date-badge">FALL 2026</span>
                <span class="brand">Jordan Brand</span>
                <span class="model">Air Jordan 11 "Space Jam" (30th Anniv.)</span>
                <span class="price">$230</span>
            </div>
        </article>

        <article class="sneaker-card">
            <div class="card-content">
                <span class="date-badge">HOLIDAY 2026</span>
                <span class="brand">Nike Basketball</span>
                <span class="model">Caitlin Clark Signature Shoe 1</span>
                <span class="price">$140</span>
            </div>
        </article>

        <article class="sneaker-card">
            <div class="card-content">
                <span class="date-badge">RUMORED 2026</span>
                <span class="brand">Virgil Abloh Archive x Jordan</span>
                <span class="model">Air Jordan 1 High OG "Alaska"</span>
                <span class="price">TBA</span>
            </div>
        </article>

    </div>

    <footer>
        <p>&copy; 2026 Sneaker Release Index. All dates are subject to change by manufacturers.</p>
    </footer>

</body>
</html>