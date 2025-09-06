# unbeatable_entrepreneur_quiz.html
The 15 Faces of the Unbeatable Entrepreneur Quiz 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The 15 Faces of the Unbeatable Entrepreneur™ Quiz</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #0d1117;
            color: #e6edf3;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 1rem;
        }
        .container {
            max-width: 900px;
            width: 100%;
            background-color: #161b22;
            border: 1px solid #30363d;
            border-radius: 1.5rem;
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.2), 0 8px 10px -6px rgba(0, 0, 0, 0.2);
            padding: 2rem;
            transition: all 0.5s ease-in-out;
            position: relative;
        }
        .quiz-option {
            background-color: #1f252c;
            border: 2px solid transparent;
            border-radius: 1rem;
            padding: 1rem 1.5rem;
            cursor: pointer;
            transition: all 0.2s ease-in-out;
            margin-bottom: 0.75rem;
        }
        .quiz-option:hover {
            background-color: #2e353e;
            transform: translateY(-2px);
        }
        .quiz-option:active {
            transform: translateY(0);
        }
        .quiz-option.selected {
            border-color: #8b5cf6; /* A vibrant purple */
            box-shadow: 0 0 10px rgba(139, 92, 246, 0.5);
        }
        .hidden {
            display: none;
        }
    </style>
</head>
<body>

<div id="app-container" class="container">

    <!-- Cover Page -->
    <div id="cover-page" class="flex flex-col items-center text-center">
        <h1 class="text-4xl md:text-5xl lg:text-6xl font-extrabold mb-4 bg-gradient-to-r from-purple-400 to-pink-600 text-transparent bg-clip-text leading-tight">
            The 15 Faces of the Unbeatable Entrepreneur™ Quiz
        </h1>
        <p class="text-lg md:text-xl text-gray-400 mb-8 max-w-2xl">
            12 questions that reveal your current entrepreneurial face and set up the prophetic shift.
        </p>
        <div class="rounded-xl overflow-hidden mb-8 max-w-sm md:max-w-md lg:max-w-lg shadow-2xl">
            <img src="https://placehold.co/800x600/1e293b/a5b4fc?text=Your+Cover+Image+Here" alt="A powerful, stylized image of an unbeatable entrepreneur in a superhero pose." class="w-full h-auto object-cover">
        </div>
        <button id="start-button" class="bg-purple-600 hover:bg-purple-700 text-white font-bold py-4 px-12 rounded-full shadow-lg transition-transform transform hover:scale-105 active:scale-100">
            Start Quiz
        </button>
    </div>

    <!-- Quiz Page -->
    <div id="quiz-page" class="hidden">
        <h2 id="question-text" class="text-2xl md:text-3xl font-bold mb-6 text-center"></h2>
        <div id="options-container" class="flex flex-col space-y-4"></div>
        <div class="flex justify-between items-center mt-6">
            <p id="progress-text" class="text-gray-500 font-semibold"></p>
            <button id="next-button" class="bg-purple-600 hover:bg-purple-700 text-white font-bold py-2 px-6 rounded-full shadow-lg transition-transform transform hover:scale-105 active:scale-100 hidden">
                Next
            </button>
        </div>
    </div>

    <!-- Results Page -->
    <div id="results-page" class="hidden text-center">
        <h2 class="text-3xl md:text-4xl lg:text-5xl font-extrabold mb-4 bg-gradient-to-r from-teal-400 to-blue-600 text-transparent bg-clip-text leading-tight">
            Your Entrepreneurial Profile
        </h2>
        <div id="results-content" class="text-lg text-gray-300 mb-8 max-w-lg mx-auto">
            <p class="text-2xl font-semibold mb-4 text-purple-400">Your Current Face:</p>
            <p id="highest-face" class="text-4xl font-bold mb-8 text-white"></p>
            
            <p class="text-xl font-semibold mb-4 text-purple-400">Your Rising Potential:</p>
            <p id="secondary-face" class="text-3xl font-bold mb-8 text-white"></p>
        </div>
        <button id="restart-button" class="bg-purple-600 hover:bg-purple-700 text-white font-bold py-4 px-12 rounded-full shadow-lg transition-transform transform hover:scale-105 active:scale-100">
            Retake Quiz
        </button>
    </div>

</div>

<script>
    const quizData = [
        {
            question: "When a new opportunity lands in front of you, what’s your instinctive move?",
            options: [
                { text: "Jump in and grind until it works", face: "Hustler" },
                { text: "Research data and test carefully", face: "Researcher" },
                { text: "Spot the gap and fill it quickly", face: "Opportunist" },
                { text: "Acquire or partner rather than start from scratch", face: "Buyer" }
            ]
        },
        {
            question: "How do you define success?",
            options: [
                { text: "Freedom and lifestyle balance", face: "Lifestyle" },
                { text: "Creating massive impact for others", face: "Social" },
                { text: "Scaling until the world can’t ignore me", face: "Scalable" },
                { text: "Building multiple empires", face: "Serial" }
            ]
        },
        {
            question: "What frustrates you most right now?",
            options: [
                { text: "Burnout from grinding too hard", face: "Hustler" },
                { text: "Feeling overlooked despite my skill", face: "Small Business" },
                { text: "Hitting ceilings inside corporate structures", face: "Intrapreneur" },
                { text: "Surviving instead of soaring", face: "Necessity" }
            ]
        },
        {
            question: "When people describe your energy, what do they notice?",
            options: [
                { text: "Relentless worker", face: "Hustler" },
                { text: "Big picture dreamer", face: "Visionary" },
                { text: "Systematic problem solver", face: "Researcher" },
                { text: "Bold disruptor", face: "Techpreneur" }
            ]
        },
        {
            question: "If money and time were no object, what would you build first?",
            options: [
                { text: "A company that changes the world", face: "Social / Scalable" },
                { text: "A brand that gives me freedom to live anywhere", face: "Lifestyle" },
                { text: "A portfolio of businesses to pass on", face: "Buyer / Serial" },
                { text: "A local business that dominates my city", face: "Small Business" }
            ]
        },
        {
            question: "What’s your current leadership edge?",
            options: [
                { text: "I grind harder than anyone else", face: "Hustler" },
                { text: "I see possibilities others miss", face: "Visionary" },
                { text: "I can adapt and innovate quickly", face: "Innovator" },
                { text: "I thrive when I lead from within bigger systems", face: "Intrapreneur" }
            ]
        },
        {
            question: "Which tool do you lean on most?",
            options: [
                { text: "Sweat and persistence", face: "Hustler" },
                { text: "Data and strategy", face: "Researcher" },
                { text: "Tech and automation", face: "Techpreneur" },
                { text: "Networks and partnerships", face: "Buyer / Opportunist" }
            ]
        },
        {
            question: "When you hit a wall, what do you do?",
            options: [
                { text: "Push through no matter the cost", face: "Hustler" },
                { text: "Reframe the model and innovate", face: "Innovator" },
                { text: "Step back, study the data, then move", face: "Researcher" },
                { text: "Find another business or asset to acquire", face: "Buyer / Serial" }
            ]
        },
        {
            question: "Which statement feels most true for you?",
            options: [
                { text: "I’m working harder than I want, but don’t see enough fruit", face: "Necessity / Hustler" },
                { text: "I know I’m meant for more but haven’t broken through yet", face: "Visionary" },
                { text: "I want my work to serve a bigger purpose than profit", face: "Social" },
                { text: "I’m ready to scale and dominate a bigger market", face: "Scalable" }
            ]
        },
        {
            question: "Where do you shine most?",
            options: [
                { text: "On the grind, making it happen", face: "Hustler" },
                { text: "In strategy and systems", face: "Researcher" },
                { text: "Rallying people to a bigger vision", face: "Visionary / Social" },
                { text: "Disrupting with fresh ideas and tech", face: "Innovator / Techpreneur" }
            ]
        },
        {
            question: "What’s your next move if you had $1M dropped in your lap?",
            options: [
                { text: "Invest in scaling my current company", face: "Scalable" },
                { text: "Acquire 1–2 businesses and multiply them", face: "Buyer / Serial" },
                { text: "Launch a purpose-driven movement", face: "Social / Visionary" },
                { text: "Build a lifestyle brand around my passions", face: "Lifestyle" }
            ]
        },
        {
            question: "Deep down, what do you crave most?",
            options: [
                { text: "Freedom to live and lead on my terms", face: "Lifestyle" },
                { text: "Legacy that outlives me", face: "Serial / Visionary" },
                { text: "Power to disrupt industries and rewrite rules", face: "Techpreneur / Innovator" },
                { text: "The crown of being Unbeatable in every arena", face: "Unbeatable" }
            ]
        }
    ];

    let currentQuestionIndex = 0;
    let scores = {};
    let selectedOption = null;

    const coverPage = document.getElementById('cover-page');
    const startButton = document.getElementById('start-button');
    const quizPage = document.getElementById('quiz-page');
    const resultsPage = document.getElementById('results-page');
    const questionText = document.getElementById('question-text');
    const optionsContainer = document.getElementById('options-container');
    const progressText = document.getElementById('progress-text');
    const nextButton = document.getElementById('next-button');
    const highestFaceText = document.getElementById('highest-face');
    const secondaryFaceText = document.getElementById('secondary-face');
    const restartButton = document.getElementById('restart-button');

    function startQuiz() {
        coverPage.classList.add('hidden');
        quizPage.classList.remove('hidden');
        currentQuestionIndex = 0;
        scores = {};
        renderQuestion();
    }

    function renderQuestion() {
        if (currentQuestionIndex >= quizData.length) {
            showResults();
            return;
        }

        const currentQuestion = quizData[currentQuestionIndex];
        questionText.textContent = `Q${currentQuestionIndex + 1}. ${currentQuestion.question}`;
        optionsContainer.innerHTML = '';
        selectedOption = null;
        nextButton.classList.add('hidden');

        progressText.textContent = `Question ${currentQuestionIndex + 1} of ${quizData.length}`;

        currentQuestion.options.forEach(option => {
            const optionElement = document.createElement('div');
            optionElement.textContent = option.text;
            optionElement.classList.add('quiz-option');
            optionElement.onclick = () => handleAnswer(option.face, optionElement);
            optionsContainer.appendChild(optionElement);
        });
    }

    function handleAnswer(face, element) {
        if (selectedOption) {
            selectedOption.classList.remove('selected');
        }
        selectedOption = element;
        element.classList.add('selected');

        const faces = face.split(' / ').map(f => f.trim());
        faces.forEach(f => {
            scores[f] = (scores[f] || 0) + 1;
        });

        nextButton.classList.remove('hidden');
    }

    function nextQuestion() {
        if (selectedOption) {
            currentQuestionIndex++;
            renderQuestion();
        }
    }

    function showResults() {
        quizPage.classList.add('hidden');
        resultsPage.classList.remove('hidden');

        const sortedFaces = Object.entries(scores).sort(([, a], [, b]) => b - a);

        const highestFace = sortedFaces[0] ? sortedFaces[0][0] : 'N/A';
        const secondaryFace = sortedFaces[1] ? sortedFaces[1][0] : 'N/A';

        highestFaceText.textContent = highestFace;
        secondaryFaceText.textContent = secondaryFace;
    }

    startButton.addEventListener('click', startQuiz);
    nextButton.addEventListener('click', nextQuestion);
    restartButton.addEventListener('click', startQuiz);
    
</script>

</body>
</html>
