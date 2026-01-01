<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <title>Game Klik Kotak Timer</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #e3f2fd;
            text-align: center;
            margin: 0;
            padding: 0;
        }

        h1 {
            color: #0d47a1;
        }

        #info {
            font-size: 18px;
            margin: 10px;
        }

        #gameArea {
            width: 300px;
            height: 300px;
            background: white;
            border: 3px solid #2196f3;
            margin: 20px auto;
            position: relative;
        }

        #box {
            width: 50px;
            height: 50px;
            background: #2196f3;
            position: absolute;
            cursor: pointer;
            display: none;
            border-radius: 8px;
        }

        button {
            padding: 10px 25px;
            font-size: 16px;
            background: #2196f3;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }

        button:hover {
            background: #1976d2;
        }
    </style>
</head>
<body>

    <h1>🎮 Game Klik Kotak</h1>
    <div id="info">
        Skor: <span id="score">0</span> |
        Waktu: <span id="time">15</span> detik
    </div>

    <button onclick="startGame()">Mulai Game</button>

    <div id="gameArea">
        <div id="box" onclick="hitBox()"></div>
    </div>

    <script>
        let score = 0;
        let timeLeft = 15;
        let timer;
        let box = document.getElementById("box");
        let gameArea = document.getElementById("gameArea");

        function startGame() {
            score = 0;
            timeLeft = 15;
            document.getElementById("score").innerText = score;
            document.getElementById("time").innerText = timeLeft;

            box.style.display = "block";
            showBox();

            timer = setInterval(() => {
                timeLeft--;
                document.getElementById("time").innerText = timeLeft;

                if (timeLeft <= 0) {
                    endGame();
                }
            }, 1000);
        }

        function showBox() {
            let maxX = gameArea.clientWidth - 50;
            let maxY = gameArea.clientHeight - 50;

            let x = Math.random() * maxX;
            let y = Math.random() * maxY;

            box.style.left = x + "px";
            box.style.top = y + "px";
        }

        function hitBox() {
            score++;
            document.getElementById("score").innerText = score;
            showBox();
        }

        function endGame() {
            clearInterval(timer);
            box.style.display = "none";
            alert("⏰ Waktu habis!\nSkor kamu: " + score);
        }
    </script>

</body>
</html><img width="1024" height="1024" alt="file_0000000011ac7206bb858ef977a570c8" src="https://github.com/user-attachments/assets/8f219b68-0f9f-4041-b648-99fd0ceb6c1b" />
