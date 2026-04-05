# cricket-scorecard-ui
This is my first project as a Class 10 student learning HTML/CSS."
<!DOCTYPE html>
<html>
<head>
    <title>Cricket Scorecard - Aprajita</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="scoreboard">
        <h1>🏏 Live Cricket Score</h1>
        <div class="match-info">
            <h2>India vs Australia</h2>
            <p class="score">Score: 180/2 (20.0 Overs)</p>
            <p class="status">India won by 8 wickets!</p>
        </div>
    </div>

</body>
</html>body {
    background-color: #f0f2f5;
    font-family: Arial, sans-serif;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
}

.scoreboard {
    background: white;
    padding: 20px;
    border-radius: 15px;
    box-shadow: 0 4px 8px rgba(0,0,0,0.2);
    text-align: center;
    border-top: 5px solid #28a745;
}

h1 { color: #007bff; }
.score { font-size: 24px; font-weight: bold; color: #d9534f; }
