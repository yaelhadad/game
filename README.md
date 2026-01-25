<!DOCTYPE html>
<html dir="rtl" lang="he">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>כמה את מכירה את החברות שלך?</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(to bottom right, #f093fb, #f5576c);
            min-height: 100vh;
            margin: 0;
            padding: 20px;
            display: flex;
            justify-content: center;
            align-items: center;
        }
        
        .game-container {
            background: white;
            border-radius: 20px;
            padding: 30px;
            max-width: 750px;
            width: 100%;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
        }
        
        h1 {
            text-align: center;
            color: #f5576c;
            margin-bottom: 10px;
        }
        
        .subtitle {
            text-align: center;
            color: #666;
            margin-bottom: 30px;
            font-size: 18px;
        }
        
        .score-bar {
            display: flex;
            justify-content: space-between;
            background: linear-gradient(to left, #f093fb, #f5576c);
            color: white;
            padding: 15px;
            border-radius: 10px;
            margin-bottom: 20px;
        }
        
        .score-item {
            text-align: center;
        }
        
        .score-label {
            font-size: 14px;
            opacity: 0.9;
        }
        
        .score-value {
            font-size: 24px;
            font-weight: bold;
        }
        
        .question-box {
            background: #fff5f7;
            padding: 30px;
            border-radius: 15px;
            margin-bottom: 20px;
            border: 2px solid #f5576c;
        }
        
        .question-type {
            background: #f5576c;
            color: white;
            padding: 10px 20px;
            border-radius: 25px;
            font-size: 18px;
            display: inline-block;
            margin-bottom: 20px;
            font-weight: bold;
        }
        
        .question-text {
            font-size: 22px;
            color: #333;
            font-weight: 600;
            margin: 20px 0;
            line-height: 1.8;
        }
        
        .options {
            display: grid;
            grid-template-columns: 1fr;
            gap: 15px;
            margin-top: 25px;
        }
        
        .option-btn {
            background: white;
            border: 3px solid #ddd;
            padding: 20px;
            font-size: 20px;
            font-weight: 600;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s;
            color: #333;
            text-align: right;
        }
        
        .option-btn:hover:not(:disabled) {
            border-color: #f5576c;
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(245, 87, 108, 0.3);
        }
        
        .option-btn.selected {
            background: #ffe0e8;
            border-color: #f5576c;
        }
        
        .option-btn.correct {
            background: #4caf50;
            color: white;
            border-color: #4caf50;
            animation: correctPulse 0.5s ease;
        }
        
        .option-btn.wrong {
            background: #f44336;
            color: white;
            border-color: #f44336;
            animation: wrongShake 0.5s ease;
        }
        
        @keyframes correctPulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }
        
        @keyframes wrongShake {
            0%, 100% { transform: translateX(0); }
            25% { transform: translateX(-10px); }
            50% { transform: translateX(10px); }
            75% { transform: translateX(-10px); }
        }
        
        .option-btn:disabled {
            cursor: not-allowed;
            opacity: 0.8;
        }
        
        .action-btn {
            width: 100%;
            padding: 15px;
            font-size: 18px;
            font-weight: bold;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s;
        }
        
        .check-btn {
            background: linear-gradient(to left, #f093fb, #f5576c);
            color: white;
            display: none;
            margin-top: 15px;
        }
        
        .check-btn.show {
            display: block;
        }
        
        .check-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 20px rgba(245, 87, 108, 0.4);
        }
        
        .next-btn {
            background: linear-gradient(to left, #667eea, #764ba2);
            color: white;
            display: none;
            margin-top: 15px;
        }
        
        .next-btn.show {
            display: block;
        }
        
        .next-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 20px rgba(102, 126, 234, 0.4);
        }
        
        .feedback {
            padding: 15px;
            border-radius: 10px;
            text-align: center;
            font-size: 18px;
            font-weight: bold;
            margin-top: 15px;
            display: none;
        }
        
        .feedback.show {
            display: block;
            animation: slideIn 0.4s ease;
        }
        
        @keyframes slideIn {
            from {
                opacity: 0;
                transform: translateY(-20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
        
        .feedback.correct {
            background: #d4edda;
            color: #155724;
        }
        
        .feedback.wrong {
            background: #f8d7da;
            color: #721c24;
        }
        
        .final-screen {
            display: none;
            text-align: center;
        }
        
        .final-screen.show {
            display: block;
        }
        
        .final-emoji {
            font-size: 80px;
            margin: 20px 0;
        }
        
        .final-message {
            font-size: 24px;
            color: #333;
            margin: 15px 0;
        }
        
        .final-score {
            font-size: 48px;
            color: #f5576c;
            font-weight: bold;
            margin: 20px 0;
        }
        
        .restart-btn {
            background: linear-gradient(to left, #f093fb, #f5576c);
            color: white;
            padding: 15px 40px;
            font-size: 18px;
            font-weight: bold;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            margin-top: 20px;
        }
        
        .restart-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 20px rgba(245, 87, 108, 0.4);
        }
    </style>
</head>
<body>
    <div class="game-container">
        <div id="gameScreen">
            <h1>💕 כמה את מכירה את החברות שלך?</h1>
            <p class="subtitle">בואי לבדוק כמה את באמת מכירה אותן!</p>
            
            <div class="score-bar">
                <div class="score-item">
                    <div class="score-label">שאלה</div>
                    <div class="score-value" id="questionNum">1/18</div>
                </div>
                <div class="score-item">
                    <div class="score-label">ניקוד</div>
                    <div class="score-value" id="score">0</div>
                </div>
            </div>
            
            <div class="question-box">
                <span class="question-type" id="questionType">🌸 הודיה</span>
                <div class="question-text" id="questionText"></div>
                
                <div class="options" id="options">
                    <!-- Options will be inserted here -->
                </div>
            </div>
            
            <button class="action-btn check-btn" id="checkBtn" onclick="checkAnswer()">בדקי תשובה ✓</button>
            <div class="feedback" id="feedback"></div>
            <button class="action-btn next-btn" id="nextBtn" onclick="nextQuestion()">שאלה הבאה ←</button>
        </div>
        
        <div class="final-screen" id="finalScreen">
            <div class="final-emoji" id="finalEmoji">🎉</div>
            <div class="final-message" id="finalMessage">כל הכבוד!</div>
            <div class="final-score" id="finalScore">100/100</div>
            <button class="restart-btn" onclick="restart()">שחקי שוב 🔄</button>
        </div>
    </div>

    <script>
        const questions = [
            // הודיה
            {
                friend: "🌸 הודיה",
                question: "מה המיקום של הודיה במשפחה?",
                correct: "הכי קטנה",
                options: ["בכורה", "באמצע", "הכי קטנה"]
            },
            {
                friend: "🌸 הודיה",
                question: "מה המאכל האהוב על הודיה?",
                correct: "וופל בלגי",
                options: ["וופל בלגי", "פיצה", "פנקייק"]
            },
            {
                friend: "🌸 הודיה",
                question: "כמה זמן הודיה קטנה מאחותה התאומה?",
                correct: "חמש עשרה דקות",
                options: ["שתי דקות", "חמש עשרה דקות", "חמש דקות"]
            },
            
            // נעמה
            {
                friend: "💙 נעמה",
                question: "מה הצבע האהוב על נעמה?",
                correct: "תכלת",
                options: ["ורוד", "תכלת", "סגול"]
            },
            {
                friend: "💙 נעמה",
                question: "במה סבא של נעמה עובד?",
                correct: "מוכר צמחים",
                options: ["סנדלר", "מוכר צמחים", "חייט"]
            },
            {
                friend: "💙 נעמה",
                question: "מה הצבע האהוב על נעמה?",
                correct: "תכלת",
                options: ["זהב", "ורוד", "תכלת"]
            },
            
            // אפרת
            {
                friend: "🌺 אפרת",
                question: "איזה צבע אפרת הכי פחות אוהבת?",
                correct: "ורוד",
                options: ["שחור", "ורוד", "כתום"]
            },
            {
                friend: "🌺 אפרת",
                question: "מה התחביב המועדף על אפרת?",
                correct: "ריקוד",
                options: ["ריקוד", "אפיה", "לסדר את החדר"]
            },
            {
                friend: "🌺 אפרת",
                question: "אפרת הכי אוהבת...",
                correct: "לבלות עם המשפחה",
                options: ["לבלות עם חברות", "לבלות עם המשפחה", "לבלות עם השכנים"]
            },
            
            // נויה
            {
                friend: "💜 נויה",
                question: "איזה צבע נויה הכי אוהבת?",
                correct: "סגול",
                options: ["אדום", "ורוד", "סגול"]
            },
            {
                friend: "💜 נויה",
                question: "באיזה מקום נויה הכי אוהבת לטייל?",
                correct: "בטבע",
                options: ["בטבע", "בקניון", "בים"]
            },
            {
                friend: "💜 נויה",
                question: "כמה אחים יש לנויה?",
                correct: "2",
                options: ["1", "2", "3"]
            },
            
            // אדל
            {
                friend: "🌷 אדל",
                question: "מה אדל הכי אוהבת לאכול?",
                correct: "שניצל",
                options: ["שניצל", "פסטה", "גבינה צהובה"]
            },
            {
                friend: "🌷 אדל",
                question: "איזה צבע אדל הכי אוהבת?",
                correct: "ורוד",
                options: ["אדום", "כחול", "ורוד"]
            },
            {
                friend: "🌷 אדל",
                question: "איזה ספורט/פעילות אדל הכי אוהבת?",
                correct: "ריקוד",
                options: ["ריצה", "שחיה", "ריקוד"]
            },
            
            // שירה
            {
                friend: "🐕 שירה",
                question: "מהם השמות של הכלבים ששירה משחקת איתם בחוג אילוף כלבים?",
                correct: "איזי ורנג'ר",
                options: ["איזי ורנג'ר", "מקס ובוני", "סקיי וסנו"]
            },
            {
                friend: "🐕 שירה",
                question: "איפה סבא וסבתא של שירה גרים?",
                correct: "בטבריה",
                options: ["בירושלים", "באילת", "בטבריה"]
            },
            {
                friend: "🐕 שירה",
                question: "מה שירה ממש לא אוהבת לאכול?",
                correct: "פירות וירקות",
                options: ["פיצה", "פירות וירקות", "שניצל"]
            }
        ];

        let currentQ = 0;
        let totalScore = 0;
        let selectedAnswer = null;

        function loadQuestion() {
            selectedAnswer = null;
            document.getElementById('questionNum').textContent = `${currentQ + 1}/${questions.length}`;
            document.getElementById('score').textContent = totalScore;
            
            const q = questions[currentQ];
            document.getElementById('questionType').textContent = q.friend;
            document.getElementById('questionText').textContent = q.question;
            
            // Shuffle options
            const shuffledOptions = [...q.options].sort(() => Math.random() - 0.5);
            
            // Create option buttons
            const optionsDiv = document.getElementById('options');
            optionsDiv.innerHTML = '';
            
            shuffledOptions.forEach(option => {
                const btn = document.createElement('button');
                btn.className = 'option-btn';
                btn.textContent = option;
                btn.onclick = () => selectOption(option, btn);
                optionsDiv.appendChild(btn);
            });
            
            document.getElementById('checkBtn').classList.remove('show');
            document.getElementById('checkBtn').style.display = '';
            document.getElementById('nextBtn').classList.remove('show');
            document.getElementById('feedback').classList.remove('show');
            document.getElementById('feedback').className = 'feedback';
        }

        function selectOption(answer, btn) {
            const buttons = document.querySelectorAll('.option-btn');
            
            // Check if already checked
            if (buttons[0].disabled) return;
            
            // Remove previous selection
            buttons.forEach(b => b.classList.remove('selected'));
            
            // Mark as selected
            btn.classList.add('selected');
            selectedAnswer = answer;
            
            // Show check button
            document.getElementById('checkBtn').classList.add('show');
        }

        function checkAnswer() {
            if (!selectedAnswer) {
                alert('אנא בחרי תשובה');
                return;
            }
            
            const q = questions[currentQ];
            const buttons = document.querySelectorAll('.option-btn');
            const feedback = document.getElementById('feedback');
            
            // Disable all buttons
            buttons.forEach(btn => {
                btn.disabled = true;
                
                // Mark correct answer
                if (btn.textContent === q.correct) {
                    btn.classList.add('correct');
                }
                
                // Mark wrong selection
                if (btn.textContent === selectedAnswer && selectedAnswer !== q.correct) {
                    btn.classList.add('wrong');
                }
            });
            
            // Check if answer is correct
            if (selectedAnswer === q.correct) {
                totalScore += 10;
                document.getElementById('score').textContent = totalScore;
                feedback.className = 'feedback correct show';
                feedback.textContent = '✓ נכון! את מכירה אותה טוב!';
            } else {
                feedback.className = 'feedback wrong show';
                feedback.textContent = `✗ לא נכון. התשובה הנכונה היא: ${q.correct}`;
            }
            
            document.getElementById('checkBtn').style.display = 'none';
            document.getElementById('nextBtn').classList.add('show');
        }

        function nextQuestion() {
            currentQ++;
            if (currentQ < questions.length) {
                loadQuestion();
            } else {
                showFinal();
            }
        }

        function showFinal() {
            document.getElementById('gameScreen').style.display = 'none';
            document.getElementById('finalScreen').classList.add('show');
            
            const maxScore = questions.length * 10;
            const percent = (totalScore / maxScore) * 100;
            
            document.getElementById('finalScore').textContent = `${totalScore}/${maxScore}`;
            
            if (percent === 100) {
                document.getElementById('finalEmoji').textContent = '🏆';
                document.getElementById('finalMessage').textContent = 'מושלם! את מכירה את כל החברות שלך בצורה מדהימה!';
            } else if (percent >= 80) {
                document.getElementById('finalEmoji').textContent = '🎉';
                document.getElementById('finalMessage').textContent = 'מעולה! את מכירה את החברות שלך טוב מאוד!';
            } else if (percent >= 60) {
                document.getElementById('finalEmoji').textContent = '😊';
                document.getElementById('finalMessage').textContent = 'יפה! אבל אולי כדאי להכיר אותן עוד יותר טוב!';
            } else {
                document.getElementById('finalEmoji').textContent = '💕';
                document.getElementById('finalMessage').textContent = 'זה הזמן להכיר את החברות שלך יותר לעומק!';
            }
        }

        function restart() {
            currentQ = 0;
            totalScore = 0;
            document.getElementById('gameScreen').style.display = 'block';
            document.getElementById('finalScreen').classList.remove('show');
            loadQuestion();
        }

        loadQuestion();
    </script>
</body>
</html>
