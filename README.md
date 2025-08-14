<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Genora - Game of Thrones Quiz</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        'bondi-blue': '#0BB5FF',
                        'silver': '#C0C0C0'
                    }
                }
            }
        }
    </script>
</head>
<body class="bg-gradient-to-br from-bondi-blue to-silver min-h-screen transition-all duration-300">
    <!-- Welcome Screen -->
    <div id="welcomeScreen" class="flex items-center justify-center min-h-screen p-4">
        <div class="bg-white/90 backdrop-blur-sm rounded-3xl shadow-2xl p-8 max-w-lg w-full text-center">
            <div class="mb-8">
                <h1 class="text-5xl font-bold text-gray-800 mb-4">🏰</h1>
                <h1 class="text-4xl font-bold text-gray-800 mb-2">Welcome to</h1>
                <h1 class="text-6xl font-bold bg-gradient-to-r from-bondi-blue to-purple-600 bg-clip-text text-transparent mb-4">GENORA</h1>
                <p class="text-gray-600 text-lg">Game of Thrones Quiz Challenge</p>
                <p class="text-gray-500 text-sm mt-2">⚔️ Test your knowledge of Westeros ⚔️</p>
            </div>
            
            <button onclick="startGame()" 
                    class="bg-gradient-to-r from-bondi-blue to-purple-600 text-white px-8 py-4 rounded-2xl text-xl font-bold hover:scale-105 transform transition-all duration-300 shadow-lg hover:shadow-xl">
                ⚡ ابدأ اللعبة ⚡
            </button>
        </div>
    </div>

    <!-- Game Screen -->
    <div id="gameScreen" class="hidden min-h-screen p-4">
        <!-- Header with Timer -->
        <div class="flex justify-center mb-6">
            <div class="bg-white/90 backdrop-blur-sm rounded-2xl px-6 py-3 shadow-lg">
                <div class="text-center">
                    <div class="text-3xl font-bold text-gray-800" id="timer">60</div>
                    <div class="text-sm text-gray-600">ثانية</div>
                </div>
            </div>
        </div>

        <!-- Question Counter -->
        <div class="text-center mb-6">
            <span class="bg-black/20 text-white px-4 py-2 rounded-xl text-lg font-bold">
                السؤال <span id="questionNumber">1</span> من 50
            </span>
        </div>

        <!-- Question Card -->
        <div class="max-w-4xl mx-auto">
            <div class="bg-white/90 backdrop-blur-sm rounded-3xl shadow-2xl p-8 mb-6">
                <!-- Difficulty Badge -->
                <div class="flex justify-center mb-4">
                    <span id="difficultyBadge" class="px-4 py-2 rounded-full text-white font-bold text-sm"></span>
                </div>

                <!-- Question Text -->
                <h2 class="text-2xl font-bold text-gray-800 text-center mb-6" id="questionText"></h2>
                
                <!-- Image Placeholder -->
                <div class="bg-gray-200 border-2 border-dashed border-gray-400 rounded-xl h-48 flex items-center justify-center mb-6" id="imageArea">
                    <span class="text-gray-500 text-lg">مساحة للصورة 📸</span>
                </div>

                <!-- Action Button -->
                <div class="text-center">
                    <button id="actionButton" onclick="showAnswer()" 
                            class="bg-gradient-to-r from-green-500 to-green-600 text-white px-8 py-4 rounded-2xl text-xl font-bold hover:scale-105 transform transition-all duration-300 shadow-lg">
                        عرض الإجابة 👁️
                    </button>
                </div>
            </div>
        </div>

        <!-- Teams Score -->
        <div class="flex justify-between max-w-4xl mx-auto">
            <!-- Team One -->
            <div class="bg-blue-600/90 backdrop-blur-sm rounded-2xl p-6 text-center text-white shadow-xl w-48">
                <h3 class="text-xl font-bold mb-2">Team One</h3>
                <div class="text-4xl font-bold" id="team1Score">0</div>
                <div class="text-sm opacity-80">نقطة</div>
            </div>

            <!-- Team Two -->
            <div class="bg-red-600/90 backdrop-blur-sm rounded-2xl p-6 text-center text-white shadow-xl w-48">
                <h3 class="text-xl font-bold mb-2">Team Two</h3>
                <div class="text-4xl font-bold" id="team2Score">0</div>
                <div class="text-sm opacity-80">نقطة</div>
            </div>
        </div>
    </div>

    <!-- Answer Screen -->
    <div id="answerScreen" class="hidden min-h-screen p-4">
        <div class="max-w-4xl mx-auto">
            <!-- Answer Card -->
            <div class="bg-white/90 backdrop-blur-sm rounded-3xl shadow-2xl p-8 mb-8">
                <h2 class="text-3xl font-bold text-center text-green-600 mb-6">✅ الإجابة الصحيحة</h2>
                
                <div class="text-2xl font-bold text-gray-800 text-center mb-6" id="answerText"></div>
                
                <!-- Answer Image Placeholder -->
                <div class="bg-gray-200 border-2 border-dashed border-gray-400 rounded-xl h-48 flex items-center justify-center mb-6" id="answerImageArea">
                    <span class="text-gray-500 text-lg">مساحة لصورة الإجابة 📸</span>
                </div>
            </div>

            <!-- Who Answered Buttons -->
            <div class="text-center mb-8">
                <h3 class="text-2xl font-bold text-white mb-6 drop-shadow-lg">من أجاب صحيح؟</h3>
                
                <div class="flex justify-center gap-4 flex-wrap">
                    <button onclick="scoreTeam(1)" 
                            class="bg-blue-600 hover:bg-blue-700 text-white px-6 py-4 rounded-2xl text-lg font-bold transition-all duration-300 transform hover:scale-105 shadow-lg">
                        🔵 Team One
                    </button>
                    
                    <button onclick="scoreTeam(2)" 
                            class="bg-red-600 hover:bg-red-700 text-white px-6 py-4 rounded-2xl text-lg font-bold transition-all duration-300 transform hover:scale-105 shadow-lg">
                        🔴 Team Two
                    </button>
                    
                    <button onclick="scoreTeam(0)" 
                            class="bg-gray-600 hover:bg-gray-700 text-white px-6 py-4 rounded-2xl text-lg font-bold transition-all duration-300 transform hover:scale-105 shadow-lg">
                        ❌ محد
                    </button>
                </div>
            </div>

            <!-- Next Question Button -->
            <div class="text-center">
                <button onclick="nextQuestion()" 
                        class="bg-gradient-to-r from-purple-600 to-bondi-blue text-white px-8 py-4 rounded-2xl text-xl font-bold hover:scale-105 transform transition-all duration-300 shadow-lg">
                    السؤال التالي ⏭️
                </button>
            </div>
        </div>
    </div>

    <!-- Game Over Screen -->
    <div id="gameOverScreen" class="hidden flex items-center justify-center min-h-screen p-4">
        <div class="bg-white/90 backdrop-blur-sm rounded-3xl shadow-2xl p-8 max-w-lg w-full text-center">
            <h1 class="text-4xl font-bold text-gray-800 mb-6">🏆 انتهت اللعبة!</h1>
            
            <div id="winnerText" class="text-2xl font-bold mb-6"></div>
            
            <div class="bg-gray-100 rounded-2xl p-6 mb-6">
                <h3 class="text-xl font-bold mb-4">النتيجة النهائية:</h3>
                <div class="flex justify-between">
                    <div class="text-center">
                        <div class="text-lg font-bold text-blue-600">Team One</div>
                        <div class="text-3xl font-bold" id="finalTeam1Score">0</div>
                    </div>
                    <div class="text-center">
                        <div class="text-lg font-bold text-red-600">Team Two</div>
                        <div class="text-3xl font-bold" id="finalTeam2Score">0</div>
                    </div>
                </div>
            </div>
            
            <button onclick="restartGame()" 
                    class="bg-gradient-to-r from-bondi-blue to-purple-600 text-white px-8 py-4 rounded-2xl text-xl font-bold hover:scale-105 transform transition-all duration-300 shadow-lg">
                🔄 لعب مرة أخرى
            </button>
        </div>
    </div>

    <script>
        // Game variables
        let currentQuestion = 0;
        let team1Score = 0;
        let team2Score = 0;
        let timer = 60;
        let timerInterval;

        // Game of Thrones Questions (50 questions with varying difficulty)
        const questions = [
            // سهل (Easy) - 15 questions
            {text: "ما اسم عائلة الذئاب في الشمال؟", answer: "Stark", difficulty: "سهل", color: "bg-green-500"},
            {text: "من هو ملك الشمال الأول في المسلسل؟", answer: "Ned Stark", difficulty: "سهل", color: "bg-green-500"},
            {text: "ما اسم سيف Jon Snow؟", answer: "Longclaw", difficulty: "سهل", color: "bg-green-500"},
            {text: "كم تنين كان لدى Daenerys في البداية؟", answer: "ثلاثة تنانين", difficulty: "سهل", color: "bg-green-500"},
            {text: "ما اسم العاصمة الملكية؟", answer: "King's Landing", difficulty: "سهل", color: "bg-green-500"},
            {text: "من قتل الملك الجنوني؟", answer: "Jaime Lannister", difficulty: "سهل", color: "bg-green-500"},
            {text: "ما لقب Tyrion Lannister؟", answer: "The Imp", difficulty: "سهل", color: "bg-green-500"},
            {text: "من هو والد Jon Snow الحقيقي؟", answer: "Rhaegar Targaryen", difficulty: "سهل", color: "bg-green-500"},
            {text: "ما اسم قلعة عائلة Stark؟", answer: "Winterfell", difficulty: "سهل", color: "bg-green-500"},
            {text: "من هو الحارس الليلي الذي أصبح ملك؟", answer: "Jon Snow", difficulty: "سهل", color: "bg-green-500"},
            {text: "ما اسم المعقل الصخري لعائلة Lannister؟", answer: "Casterly Rock", difficulty: "سهل", color: "bg-green-500"},
            {text: "من قتل Joffrey Baratheon؟", answer: "Olenna Tyrell", difficulty: "سهل", color: "bg-green-500"},
            {text: "ما شعار عائلة Targaryen؟", answer: "النار والدم", difficulty: "سهل", color: "bg-green-500"},
            {text: "من هو الوجه المتغير؟", answer: "Arya Stark", difficulty: "سهل", color: "bg-green-500"},
            {text: "ما اسم تنين Daenerys الأسود؟", answer: "Drogon", difficulty: "سهل", color: "bg-green-500"},

            // متوسط (Medium) - 20 questions  
            {text: "من كان يُعرف باسم الثعلب الصحراوي؟", answer: "Oberyn Martell", difficulty: "متوسط", color: "bg-yellow-500"},
            {text: "ما اسم السيف الفاليري الذي أعطاه Tywin لـ Jaime؟", answer: "Oathkeeper", difficulty: "متوسط", color: "bg-yellow-500"},
            {text: "من هو مؤسس بيت Targaryen في Westeros؟", answer: "Aegon the Conqueror", difficulty: "متوسط", color: "bg-yellow-500"},
            {text: "ما اسم الكاهن الأعلى للرب النور؟", answer: "The High Sparrow", difficulty: "متوسط", color: "bg-yellow-500"},
            {text: "من قتل Lyanna Mormont؟", answer: "Giant Wight", difficulty: "متوسط", color: "bg-yellow-500"},
            {text: "ما اسم سفينة Euron Greyjoy؟", answer: "Silence", difficulty: "متوسط", color: "bg-yellow-500"},
            {text: "من كان آخر Targaryen قبل Daenerys؟", answer: "Viserys Targaryen", difficulty: "متوسط", color: "bg-yellow-500"},
            {text: "ما اسم قلعة Dorne الرئيسية؟", answer: "Sunspear", difficulty: "متوسط", color: "bg-yellow-500"},
            {text: "من هو اليد الأول للملك Robert؟", answer: "Jon Arryn", difficulty: "متوسط", color: "bg-yellow-500"},
            {text: "ما لقب Sandor Clegane؟", answer: "The Hound", difficulty: "متوسط", color: "bg-yellow-500"},
            {text: "من أسس الحرس الليلي؟", answer: "Brandon the Builder", difficulty: "متوسط", color: "bg-yellow-500"},
            {text: "ما اسم سيف Ned Stark؟", answer: "Ice", difficulty: "متوسط", color: "bg-yellow-500"},
            {text: "من كان معلم السيف لـ Arya؟", answer: "Syrio Forel", difficulty: "متوسط", color: "bg-yellow-500"},
            {text: "ما اسم القلعة المحاطة بالماء في Riverlands؟", answer: "Riverrun", difficulty: "متوسط", color: "bg-yellow-500"},
            {text: "من هو أخو الملك الليلي؟", answer: "Brandon Stark", difficulty: "متوسط", color: "bg-yellow-500"},
            {text: "ما اسم دين الوجوه المتعددة؟", answer: "The Many-Faced God", difficulty: "متوسط", color: "bg-yellow-500"},
            {text: "من قتل Ramsay Bolton؟", answer: "Sansa Stark (via dogs)", difficulty: "متوسط", color: "bg-yellow-500"},
            {text: "ما اسم البنك في Braavos؟", answer: "Iron Bank", difficulty: "متوسط", color: "bg-yellow-500"},
            {text: "من كان Lord Commander قبل Jon Snow؟", answer: "Jeor Mormont", difficulty: "متوسط", color: "bg-yellow-500"},
            {text: "ما اسم قبيلة البرابرة وراء الجدار؟", answer: "Wildlings/Free Folk", difficulty: "متوسط", color: "bg-yellow-500"},

            // صعب (Hard) - 15 questions
            {text: "ما اسم القلعة التي بناها الملك الليلي؟", answer: "Nightfort", difficulty: "صعب", color: "bg-red-500"},
            {text: "من كان آخر ملوك الصخور قبل Aegon's Conquest؟", answer: "Loren Lannister", difficulty: "صعب", color: "bg-red-500"},
            {text: "ما اسم السيف الفاليري لعائلة Tarly؟", answer: "Heartsbane", difficulty: "صعب", color: "bg-red-500"},
            {text: "من كان والد Craster؟", answer: "عضو من الحرس الليلي", difficulty: "صعب", color: "bg-red-500"},
            {text: "ما اسم أول تنين فقس بعد قرون؟", answer: "Drogon", difficulty: "صعب", color: "bg-red-500"},
            {text: "من بنى Harrenhal؟", answer: "Harren the Black", difficulty: "صعب", color: "bg-red-500"},
            {text: "ما اسم النبوءة حول Azor Ahai؟", answer: "Prince That Was Promised", difficulty: "صعب", color: "bg-red-500"},
            {text: "من كان الـ Septon الذي زوج Lyanna و Rhaegar؟", answer: "High Septon", difficulty: "صعب", color: "bg-red-500"},
            {text: "ما اسم قلعة عائلة Tyrell؟", answer: "Highgarden", difficulty: "صعب", color: "bg-red-500"},
            {text: "من كان ملك الحديد الأول؟", answer: "Aegon Targaryen", difficulty: "صعب", color: "bg-red-500"},
            {text: "ما اسم الجزر التي حكمها Stannis؟", answer: "Dragonstone", difficulty: "صعب", color: "bg-red-500"},
            {text: "من كان مايسترز Winterfell؟", answer: "Maester Luwin", difficulty: "صعب", color: "bg-red-500"},
            {text: "ما اسم سم الـ Strangler؟", answer: "Crystal poison", difficulty: "صعب", color: "bg-red-500"},
            {text: "من أسس مدينة Oldtown؟", answer: "House Hightower", difficulty: "صعب", color: "bg-red-500"},
            {text: "ما اسم القارة شرق Westeros؟", answer: "Essos", difficulty: "صعب", color: "bg-red-500"}
        ];

        function startGame() {
            document.getElementById('welcomeScreen').classList.add('hidden');
            document.getElementById('gameScreen').classList.remove('hidden');
            showQuestion();
            startTimer();
        }

        function showQuestion() {
            const question = questions[currentQuestion];
            document.getElementById('questionNumber').textContent = currentQuestion + 1;
            document.getElementById('questionText').textContent = question.text;
            document.getElementById('difficultyBadge').textContent = question.difficulty;
            document.getElementById('difficultyBadge').className = `px-4 py-2 rounded-full text-white font-bold text-sm ${question.color}`;
            
            // Reset action button
            const actionBtn = document.getElementById('actionButton');
            actionBtn.textContent = 'عرض الإجابة 👁️';
            actionBtn.onclick = showAnswer;
            actionBtn.className = 'bg-gradient-to-r from-green-500 to-green-600 text-white px-8 py-4 rounded-2xl text-xl font-bold hover:scale-105 transform transition-all duration-300 shadow-lg';
        }

        function showAnswer() {
            const question = questions[currentQuestion];
            document.getElementById('gameScreen').classList.add('hidden');
            document.getElementById('answerScreen').classList.remove('hidden');
            document.getElementById('answerText').textContent = question.answer;
            stopTimer();
        }

        function scoreTeam(team) {
            if (team === 1) {
                team1Score++;
                document.getElementById('team1Score').textContent = team1Score;
                showNotification('🔵 نقطة لـ Team One!', 'text-blue-600');
            } else if (team === 2) {
                team2Score++;
                document.getElementById('team2Score').textContent = team2Score;
                showNotification('🔴 نقطة لـ Team Two!', 'text-red-600');
            } else {
                showNotification('❌ لا نقاط هذه المرة', 'text-gray-600');
            }
        }

        function nextQuestion() {
            currentQuestion++;
            if (currentQuestion >= questions.length) {
                endGame();
            } else {
                document.getElementById('answerScreen').classList.add('hidden');
                document.getElementById('gameScreen').classList.remove('hidden');
                showQuestion();
                resetTimer();
                startTimer();
            }
        }

        function startTimer() {
            timer = 60;
            document.getElementById('timer').textContent = timer;
            timerInterval = setInterval(() => {
                timer--;
                document.getElementById('timer').textContent = timer;
                if (timer <= 0) {
                    showAnswer();
                }
            }, 1000);
        }

        function resetTimer() {
            timer = 60;
            document.getElementById('timer').textContent = timer;
        }

        function stopTimer() {
            clearInterval(timerInterval);
        }

        function endGame() {
            document.getElementById('answerScreen').classList.add('hidden');
            document.getElementById('gameOverScreen').classList.remove('hidden');
            
            document.getElementById('finalTeam1Score').textContent = team1Score;
            document.getElementById('finalTeam2Score').textContent = team2Score;
            
            let winnerText = '';
            if (team1Score > team2Score) {
                winnerText = '🏆 Team One يفوز!';
            } else if (team2Score > team1Score) {
                winnerText = '🏆 Team Two يفوز!';
            } else {
                winnerText = '🤝 تعادل!';
            }
            document.getElementById('winnerText').textContent = winnerText;
        }

        function restartGame() {
            currentQuestion = 0;
            team1Score = 0;
            team2Score = 0;
            timer = 60;
            
            document.getElementById('team1Score').textContent = '0';
            document.getElementById('team2Score').textContent = '0';
            
            document.getElementById('gameOverScreen').classList.add('hidden');
            document.getElementById('welcomeScreen').classList.remove('hidden');
        }

        function showNotification(message, colorClass) {
            const notification = document.createElement('div');
            notification.className = `fixed top-4 left-1/2 transform -translate-x-1/2 bg-white/90 backdrop-blur-sm px-6 py-3 rounded-xl shadow-lg text-lg font-bold ${colorClass} z-50 transition-all duration-500`;
            notification.textContent = message;
            document.body.appendChild(notification);
            
            setTimeout(() => {
                notification.style.opacity = '0';
                setTimeout(() => notification.remove(), 500);
            }, 2000);
        }

        // Dark mode detection
        if (window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches) {
            document.documentElement.classList.add('dark');
        }
        window.matchMedia('(prefers-color-scheme: dark)').addEventListener('change', event => {
            if (event.matches) {
                document.documentElement.classList.add('dark');
            } else {
                document.documentElement.classList.remove('dark');
            }
        });
    </script>
</body>
</html>
