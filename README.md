<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>은빛 도우미 - 어르신 스마트폰 길잡이</title>
    <!-- Tailwind CSS 로드 -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Font Awesome 아이콘 로드 -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- 가독성이 좋은 Noto Sans KR 폰트 -->
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@400;500;700;900&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Noto Sans KR', sans-serif;
            background-color: #F8F9FA;A
            color: #1A1A1A;
            -webkit-tap-highlight-color: transparent;
        }
        /* 고대비 포커스 및 터치 피드백 */
        .big-btn {
            transition: transform 0.1s ease, box-shadow 0.1s ease;
        }
        .big-btn:active {
            transform: scale(0.97);
        }
        /* 음성 녹음 파동 애니메이션 */
        @keyframes pulse-ring {
            0% { transform: scale(0.8); opacity: 0.8; }
            100% { transform: scale(1.6); opacity: 0; }
        }
        .pulse-ring::before {
            content: '';
            position: absolute;
            left: 0; top: 0; right: 0; bottom: 0;
            border-radius: 50%;
            background-color: #EF4444;
            animation: pulse-ring 1.5s cubic-bezier(0.215, 0.61, 0.355, 1) infinite;
            z-index: -1;
        }
        /* 스크롤바 숨김 */
        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
        /* 튜토리얼 터치 유도 반짝임 애니메이션 */
        @keyframes tap-guide {
            0%, 100% { transform: scale(1); box-shadow: 0 0 0 0 rgba(250, 204, 21, 0.8); }
            50% { transform: scale(1.06); box-shadow: 0 0 0 18px rgba(250, 204, 21, 0); }
        }
        .tap-guide {
            animation: tap-guide 1.4s infinite;
            border: 4px solid #FACC15 !important;
        }

        /* 글씨 크기 조절 시 겹침 완벽 방지 + 튜토리얼 미리보기 크기(16px / 22px / 34px)와 동일하게 맞춤 */
        body.font-large main p,
        body.font-large main button,
        body.font-large main input,
        body.font-large main h2,
        body.font-large main h3 {
            line-height: 1.55 !important;
            word-break: keep-all;
            overflow-wrap: break-word;
            height: auto !important;
        }
        body.font-large main p { font-size: 22px !important; }
        body.font-large main button { font-size: 20px !important; }
        body.font-large main h2 { font-size: 26px !important; }
        body.font-large main h3 { font-size: 24px !important; }
        body.font-large main input { font-size: 22px !important; }

        body.font-xlarge main p,
        body.font-xlarge main button,
        body.font-xlarge main input,
        body.font-xlarge main h2,
        body.font-xlarge main h3 {
            line-height: 1.45 !important;
            word-break: keep-all;
            overflow-wrap: break-word;
            height: auto !important;
        }
        body.font-xlarge main p { font-size: 34px !important; }
        body.font-xlarge main button { font-size: 28px !important; }
        body.font-xlarge main h2 { font-size: 36px !important; }
        body.font-xlarge main h3 { font-size: 32px !important; }
        body.font-xlarge main input { font-size: 30px !important; }

        /* 하단 고정 내비게이션 바 글씨 크기 연동 (한 줄 유지 및 겹침 방지) */
        body.font-large nav .nav-btn span {
            font-size: 15px !important;
            line-height: 1.2 !important;
            white-space: nowrap;
        }
        body.font-xlarge nav .nav-btn span {
            font-size: 18px !important;
            line-height: 1.2 !important;
            white-space: nowrap;
        }
    </style>
</head>
<body class="font-large flex flex-col min-h-screen max-w-md mx-auto bg-white shadow-2xl relative overflow-x-hidden">

    <!-- 앱 실행 시 바로 나타나는 터치형 튜토리얼 오버레이 -->
    <div id="tutorialOverlay" class="fixed inset-0 z-[100] bg-white max-w-md mx-auto flex flex-col hidden">
        <!-- 튜토리얼 상단 헤더 -->
        <div class="bg-blue-900 text-white px-4 py-3 flex items-center justify-between shadow-md">
            <div class="flex items-center space-x-2">
                <span id="tutStepBadge" class="bg-yellow-400 text-gray-900 px-3 py-1 rounded-full font-black text-sm">1 / 8 단계</span>
                <h2 id="tutTitle" class="text-xl font-black">전화 걸어보기</h2>
            </div>
            <button onclick="closeTutorial()" class="bg-white/20 hover:bg-white/30 text-white px-3 py-1.5 rounded-full text-sm font-bold shrink-0">
                건너뛰기
            </button>
        </div>

        <!-- 튜토리얼 음성/텍스트 안내 바 -->
        <div class="bg-yellow-100 border-b-2 border-yellow-300 px-4 py-3 flex items-center justify-between space-x-3">
            <p id="tutInstruction" class="text-lg font-black text-gray-900 leading-snug">
                반짝이는 초록색 전화 버튼을<br>손가락으로 눌러보세요!
            </p>
            <button onclick="speakTutorial()" class="bg-blue-700 text-white p-3 rounded-full shrink-0 shadow">
                <i class="fa-solid fa-volume-high text-xl"></i>
            </button>
        </div>

        <!-- 실제 스마트폰처럼 보이는 가상 화면 영역 -->
        <div id="tutScreen" class="flex-1 bg-gradient-to-b from-sky-100 to-indigo-100 p-5 flex flex-col justify-between relative overflow-hidden">
            <!-- 자바스크립트로 단계별 가상 화면 렌더링 -->
        </div>
    </div>

    <!-- 상단 헤더 (글자 크기 조절 포함) -->
    <header class="bg-blue-800 text-white p-4 sticky top-0 z-50 shadow-md flex items-center justify-between">
        <div class="flex items-center space-x-2" onclick="switchTab('home')" style="cursor:pointer;">
            <i class="fa-solid fa-hands-holding-circle text-3xl text-yellow-300"></i>
            <h1 class="text-2xl font-black tracking-tight">은빛 도우미</h1>
        </div>
        <div class="flex items-center space-x-2">
            <button onclick="toggleFontSize()" id="fontSizeBtn" class="bg-white text-blue-900 px-3 py-1.5 rounded-full font-bold text-sm shadow border-2 border-yellow-300 flex items-center space-x-1">
                <i class="fa-solid fa-magnifying-glass-plus"></i>
                <span>왕크게</span>
            </button>
        </div>
    </header>

    <!-- 알림 메시지 박스 (alert 대체) -->
    <div id="toastMsg" class="fixed top-20 left-1/2 transform -translate-x-1/2 bg-gray-900 text-white px-6 py-3 rounded-2xl shadow-xl z-50 hidden text-lg font-bold text-center w-11/12 max-w-sm border-2 border-yellow-400">
        알림 내용
    </div>

    <!-- 메인 콘텐츠 영역 -->
    <main id="mainContent" class="flex-1 p-4 pb-24 overflow-y-auto no-scrollbar">

        <!-- 1. 홈 화면 -->
        <section id="tab-home" class="space-y-5">
            <div class="bg-blue-50 border-2 border-blue-200 rounded-3xl p-5 text-center shadow-sm">
                <p class="text-xl font-bold text-blue-900 leading-snug">
                    안녕하세요, 어르신!<br>오늘 어떤 도움이 필요하신가요?
                </p>
                <p class="text-base text-gray-700 mt-2">아래의 큰 버튼을 눌러보세요.</p>
            </div>

            <div class="grid grid-cols-1 gap-4">
                <!-- 음성 대화 버튼 -->
                <button onclick="switchTab('voice')" class="big-btn bg-red-600 hover:bg-red-700 text-white p-6 rounded-3xl shadow-lg flex items-center space-x-5 border-b-4 border-red-800 text-left">
                    <div class="bg-white/20 p-4 rounded-2xl">
                        <i class="fa-solid fa-microphone text-4xl"></i>
                    </div>
                    <div>
                        <h2 class="text-2xl font-black">말로 물어보기</h2>
                        <p class="text-red-100 text-lg mt-1">버튼을 누르고 말씀하세요</p>
                    </div>
                </button>

                <!-- 인공지능 챗봇 버튼 -->
                <button onclick="switchTab('chat')" class="big-btn bg-emerald-600 hover:bg-emerald-700 text-white p-6 rounded-3xl shadow-lg flex items-center space-x-5 border-b-4 border-emerald-800 text-left">
                    <div class="bg-white/20 p-4 rounded-2xl">
                        <i class="fa-solid fa-comments text-4xl"></i>
                    </div>
                    <div>
                        <h2 class="text-2xl font-black">글로 대화하기</h2>
                        <p class="text-emerald-100 text-lg mt-1">똑똑한 AI 비서와 채팅</p>
                    </div>
                </button>

                <!-- 문제 해결 퀴즈 버튼 -->
                <button onclick="switchTab('quiz')" class="big-btn bg-amber-500 hover:bg-amber-600 text-gray-900 p-6 rounded-3xl shadow-lg flex items-center space-x-5 border-b-4 border-amber-700 text-left">
                    <div class="bg-white/40 p-4 rounded-2xl">
                        <i class="fa-solid fa-circle-question text-4xl"></i>
                    </div>
                    <div>
                        <h2 class="text-2xl font-black">재미있는 퀴즈</h2>
                        <p class="text-gray-800 text-lg mt-1">문제로 배우는 해결 방법</p>
                    </div>
                </button>

                <!-- 기본 핸드폰 학습 도우미 버튼 -->
                <button onclick="switchTab('learn')" class="big-btn bg-indigo-600 hover:bg-indigo-700 text-white p-6 rounded-3xl shadow-lg flex items-center space-x-5 border-b-4 border-indigo-800 text-left">
                    <div class="bg-white/20 p-4 rounded-2xl">
                        <i class="fa-solid fa-mobile-screen-button text-4xl"></i>
                    </div>
                    <div>
                        <h2 class="text-2xl font-black">핸드폰 기초 배우기</h2>
                        <p class="text-indigo-100 text-lg mt-1">전화, 문자, 글씨 키우기</p>
                    </div>
                </button>
            </div>
        </section>

        <!-- 2. 음성 대화 AI (Voice Assistant) -->
        <section id="tab-voice" class="hidden space-y-6 text-center py-4">
            <h2 class="text-3xl font-black text-gray-900">말로 물어보기</h2>
            <p class="text-xl text-gray-600">궁금한 것을 편하게 말씀하세요.<br>예: "오늘 날씨 어때?", "글씨 어떻게 키워?"</p>

            <!-- 마이크 버튼 -->
            <div class="relative inline-flex items-center justify-center my-8">
                <button id="micBtn" onclick="toggleVoiceRecognition()" class="w-44 h-44 rounded-full bg-red-600 text-white shadow-2xl flex flex-col items-center justify-center border-8 border-red-200 z-10 big-btn">
                    <i id="micIcon" class="fa-solid fa-microphone text-6xl mb-2"></i>
                    <span id="micText" class="text-xl font-bold">누르고 말하기</span>
                </button>
            </div>

            <!-- 상태 표시 -->
            <div id="voiceStatus" class="text-xl font-bold text-blue-800 min-h-[2rem]"></div>

            <!-- 대화 내용 표시 카드 -->
            <div id="voiceResultBox" class="hidden text-left space-y-4">
                <div class="bg-gray-100 p-4 rounded-2xl border-l-8 border-gray-400">
                    <p class="text-sm font-bold text-gray-500 mb-1">내가 한 말:</p>
                    <p id="userSpeechText" class="text-xl font-bold text-gray-900"></p>
                </div>
                <div class="bg-blue-50 p-5 rounded-2xl border-l-8 border-blue-600 shadow">
                    <div class="flex justify-between items-center mb-2">
                        <p class="text-sm font-bold text-blue-700">은빛 도우미의 답변:</p>
                        <button onclick="speakCurrentAnswer()" class="bg-blue-600 text-white px-3 py-1 rounded-full text-sm font-bold flex items-center space-x-1">
                            <i class="fa-solid fa-volume-high"></i>
                            <span>다시 듣기</span>
                        </button>
                    </div>
                    <p id="aiSpeechText" class="text-xl font-medium text-gray-900 leading-relaxed"></p>
                </div>
            </div>
        </section>

        <!-- 3. 인공지능 챗봇 (Chatbot) -->
        <section id="tab-chat" class="hidden flex flex-col h-full min-h-0">
            <div class="mb-2 shrink-0">
                <h2 class="text-2xl font-black text-gray-900">AI 챗봇 도우미</h2>
                <!-- 자주 묻는 질문 칩 -->
                <div class="flex space-x-2 overflow-x-auto no-scrollbar py-2">
                    <button onclick="sendQuickChat('카카오톡 사진 보내는 법 알려줘')" class="whitespace-nowrap bg-emerald-100 text-emerald-900 px-4 py-2 rounded-full text-base font-bold border border-emerald-300 shrink-0">사진 보내는 법</button>
                    <button onclick="sendQuickChat('모르는 번호로 문자가 왔어. 어떻게 해?')" class="whitespace-nowrap bg-emerald-100 text-emerald-900 px-4 py-2 rounded-full text-base font-bold border border-emerald-300 shrink-0">스미싱 대처법</button>
                    <button onclick="sendQuickChat('건강하게 걷는 방법 알려줘')" class="whitespace-nowrap bg-emerald-100 text-emerald-900 px-4 py-2 rounded-full text-base font-bold border border-emerald-300 shrink-0">건강 걷기 팁</button>
                </div>
            </div>

            <!-- 채팅 메시지 영역 -->
            <div id="chatMessages" class="flex-1 min-h-[120px] overflow-y-auto space-y-4 p-2 bg-gray-50 rounded-2xl border border-gray-200 mb-2">
                <div class="flex items-start space-x-2">
                    <div class="bg-emerald-600 text-white w-10 h-10 rounded-full flex items-center justify-center shrink-0">
                        <i class="fa-solid fa-robot text-lg"></i>
                    </div>
                    <div class="bg-white p-4 rounded-2xl rounded-tl-none shadow-sm border border-gray-200 max-w-[85%]">
                        <p class="text-lg leading-relaxed">안녕하세요! 궁금한 것이 있으시면 아래에 글을 쓰거나 위 버튼을 눌러주세요.</p>
                    </div>
                </div>
            </div>

            <!-- 입력창 -->
            <div class="flex items-center space-x-2 shrink-0">
                <input type="text" id="chatInput" placeholder="여기에 질문을 입력하세요" class="flex-1 min-w-0 border-2 border-gray-300 rounded-2xl px-4 py-3 text-lg focus:outline-none focus:border-emerald-600" onkeypress="if(event.key==='Enter') sendChat()">
                <button onclick="sendChat()" class="bg-emerald-600 text-white px-5 py-3 rounded-2xl font-bold text-lg shadow-md big-btn shrink-0 whitespace-nowrap">
                    전송
                </button>
            </div>
        </section>

        <!-- 4. 문제 해결 퀴즈 (Quiz) -->
        <section id="tab-quiz" class="hidden space-y-5">
            <div class="flex justify-between items-center">
                <h2 class="text-2xl font-black text-gray-900">문제 해결 퀴즈</h2>
                <div class="flex items-center space-x-2">
                    <button onclick="speakCurrentQuiz()" class="bg-blue-700 text-white px-3 py-1 rounded-full font-bold text-base flex items-center space-x-1 shadow big-btn">
                        <i class="fa-solid fa-volume-high"></i>
                        <span>문제 듣기</span>
                    </button>
                    <span id="quizProgress" class="bg-amber-200 text-amber-900 px-4 py-1 rounded-full font-bold text-lg">1 / 4</span>
                </div>
            </div>

            <div class="bg-white border-4 border-amber-400 rounded-3xl p-6 shadow-lg space-y-5">
                <div class="flex items-start space-x-3">
                    <i class="fa-solid fa-lightbulb text-3xl text-amber-500 mt-1"></i>
                    <p id="quizQuestion" class="text-2xl font-bold text-gray-900 leading-snug"></p>
                </div>

                <!-- 선택지 영역 -->
                <div id="quizOptions" class="space-y-3"></div>

                <!-- 해설 영역 -->
                <div id="quizFeedback" class="hidden p-4 rounded-2xl text-lg font-medium leading-relaxed"></div>

                <!-- 다음 문제 버튼 -->
                <button id="nextQuizBtn" onclick="nextQuiz()" class="hidden w-full bg-blue-700 text-white py-4 rounded-2xl text-xl font-black shadow-md big-btn">
                    다음 문제 풀기 <i class="fa-solid fa-arrow-right ml-2"></i>
                </button>
            </div>
        </section>

        <!-- 5. 기본 핸드폰 사용능력 학습 도우미 -->
        <section id="tab-learn" class="hidden space-y-5">
            <h2 class="text-2xl font-black text-gray-900">핸드폰 기초 배우기</h2>
            <p class="text-lg text-gray-700">항목을 누르면 큰 글씨와 소리로 쉽게 알려드립니다.</p>

            <!-- 터치 튜토리얼 다시 시작 버튼 -->
            <button onclick="startTutorial()" class="w-full bg-yellow-400 hover:bg-yellow-500 text-gray-900 p-5 rounded-3xl shadow-md font-black text-xl flex items-center justify-center space-x-3 border-b-4 border-yellow-600 big-btn">
                <i class="fa-solid fa-hand-pointer text-2xl"></i>
                <span>직접 누르며 배우기 (다시 시작)</span>
            </button>

            <div id="learnList" class="space-y-4">
                <!-- 자바스크립트로 카드 렌더링 -->
            </div>
        </section>

    </main>

    <!-- 하단 고정 내비게이션 바 -->
    <nav class="fixed bottom-0 left-1/2 transform -translate-x-1/2 w-full max-w-md bg-white border-t-2 border-gray-200 flex justify-around py-2 px-1 z-50 shadow-[0_-4px_10px_rgba(0,0,0,0.05)]">
        <button onclick="switchTab('home')" id="nav-home" class="nav-btn flex flex-col items-center p-2 rounded-xl text-blue-800 bg-blue-50 w-1/5">
            <i class="fa-solid fa-house text-2xl"></i>
            <span class="text-xs font-bold mt-1">홈</span>
        </button>
        <button onclick="switchTab('voice')" id="nav-voice" class="nav-btn flex flex-col items-center p-2 rounded-xl text-gray-600 w-1/5">
            <i class="fa-solid fa-microphone text-2xl"></i>
            <span class="text-xs font-bold mt-1">말하기</span>
        </button>
        <button onclick="switchTab('chat')" id="nav-chat" class="nav-btn flex flex-col items-center p-2 rounded-xl text-gray-600 w-1/5">
            <i class="fa-solid fa-comments text-2xl"></i>
            <span class="text-xs font-bold mt-1">챗봇</span>
        </button>
        <button onclick="switchTab('quiz')" id="nav-quiz" class="nav-btn flex flex-col items-center p-2 rounded-xl text-gray-600 w-1/5">
            <i class="fa-solid fa-circle-question text-2xl"></i>
            <span class="text-xs font-bold mt-1">퀴즈</span>
        </button>
        <button onclick="switchTab('learn')" id="nav-learn" class="nav-btn flex flex-col items-center p-2 rounded-xl text-gray-600 w-1/5">
            <i class="fa-solid fa-book-open text-2xl"></i>
            <span class="text-xs font-bold mt-1">배우기</span>
        </button>
    </nav>

    <script>
        // ==========================================
        // 1. 전역 상태 및 공통 유틸리티
        // ==========================================
        // 0: 보통(16px), 1: 크게(19px, 기본값), 2: 왕크게(23px)
        let fontSizeLevel = 1;
        let currentAiAnswer = "";
        const apiKey = ""; // 런타임 환경에서 자동 주입됨

        // 알림창 표시 (alert 대체)
        function showToast(message) {
            const toast = document.getElementById('toastMsg');
            toast.innerText = message;
            toast.classList.remove('hidden');
            setTimeout(() => {
                toast.classList.add('hidden');
            }, 3000);
        }
        // 글자 크기 3단계(보통 → 크게 → 왕크게) 순환 토글 - 화면은 그대로 두고 글씨만 조절
        function toggleFontSize() {
            fontSizeLevel = (fontSizeLevel + 1) % 3;
            const body = document.body;
            const btnText = document.querySelector('#fontSizeBtn span');
            const btnIcon = document.querySelector('#fontSizeBtn i');

            body.classList.remove('font-large', 'font-xlarge');

            if (fontSizeLevel === 0) {
                btnText.innerText = '크게';
                btnIcon.className = 'fa-solid fa-magnifying-glass-plus';
                showToast('보통 글씨로 바뀌었습니다.');
            } else if (fontSizeLevel === 1) {
                body.classList.add('font-large');
                btnText.innerText = '왕크게';
                btnIcon.className = 'fa-solid fa-magnifying-glass-plus';
                showToast('글씨가 커졌습니다!');
            } else {
                body.classList.add('font-xlarge');
                btnText.innerText = '보통 글씨';
                btnIcon.className = 'fa-solid fa-magnifying-glass-minus';
                showToast('왕크게 글씨로 바뀌었습니다!');
            }
        }

        // 탭 전환 함수
        function switchTab(tabId) {
            const sections = ['home', 'voice', 'chat', 'quiz', 'learn'];
            sections.forEach(id => {
                document.getElementById(`tab-${id}`).classList.add('hidden');
                const navBtn = document.getElementById(`nav-${id}`);
                navBtn.classList.remove('text-blue-800', 'bg-blue-50');
                navBtn.classList.add('text-gray-600');
            });

            document.getElementById(`tab-${tabId}`).classList.remove('hidden');
            const activeNav = document.getElementById(`nav-${tabId}`);
            activeNav.classList.remove('text-gray-600');
            activeNav.classList.add('text-blue-800', 'bg-blue-50');

            // 음성 중단
            if ('speechSynthesis' in window) {
                window.speechSynthesis.cancel();
            }

            if (tabId === 'quiz') renderQuiz();
            if (tabId === 'learn') renderLearnCards();
            document.getElementById('mainContent').scrollTop = 0;
        }

        // 브라우저 TTS(음성 읽기) 함수
        function speakText(text) {
            if (!('speechSynthesis' in window)) {
                showToast('이 기기는 소리 읽어주기를 지원하지 않습니다.');
                return;
            }
            window.speechSynthesis.cancel();
            const utterance = new SpeechSynthesisUtterance(text);
            utterance.lang = 'ko-KR';
            utterance.rate = 0.9; // 어르신들을 위해 약간 천천히
            utterance.pitch = 1.0;
            window.speechSynthesis.speak(utterance);
        }

        // Gemini API 호출 함수 (지수 백오프 포함)
        async function callGeminiAPI(prompt, isVoice = false) {
            const systemPrompt = "당신은 어르신들을 돕는 매우 친절하고 다정한 스마트폰 안내 도우미 '은빛 도우미'입니다. 존댓말을 사용하고, 어려운 영어 용어는 쉽게 풀어서 2~3문장 이내로 짧고 명확하게 답변하세요.";
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;

            const payload = {
                contents: [{ parts: [{ text: prompt }] }],
                systemInstruction: { parts: [{ text: systemPrompt }] }
            };

            const delays = [1000, 2000, 4000];
            for (let i = 0; i <= delays.length; i++) {
                try {
                    const response = await fetch(apiUrl, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(payload)
                    });
                    if (!response.ok) throw new Error('API Error');
                    const data = await response.json();
                    const text = data.candidates?.[0]?.content?.parts?.[0]?.text;
                    if (text) return text;
                } catch (e) {
                    if (i === delays.length) {
                        return "죄송합니다, 어르신. 지금은 연결이 잠시 원활하지 않습니다. 잠시 후 다시 시도해 주세요.";
                    }
                    await new Promise(res => setTimeout(res, delays[i]));
                }
            }
        }

        // ==========================================
        // 2. 음성 대화 AI (STT + Gemini + TTS)
        // ==========================================
        let recognition = null;
        let isListening = false;

        function toggleVoiceRecognition() {
            const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
            if (!SpeechRecognition) {
                showToast('이 브라우저는 음성 인식을 지원하지 않습니다. 크롬이나 사파리를 이용해 주세요.');
                return;
            }

            if (isListening && recognition) {
                recognition.stop();
                return;
            }

            recognition = new SpeechRecognition();
            recognition.lang = 'ko-KR';
            recognition.interimResults = false;

            const micBtn = document.getElementById('micBtn');
            const micIcon = document.getElementById('micIcon');
            const micText = document.getElementById('micText');
            const status = document.getElementById('voiceStatus');

            recognition.onstart = () => {
                isListening = true;
                micBtn.classList.add('pulse-ring', 'bg-red-700');
                micIcon.className = 'fa-solid fa-stop text-5xl mb-2';
                micText.innerText = '듣고 있어요...';
                status.innerText = '말씀이 끝나면 잠시 기다려 주세요.';
            };

            recognition.onresult = async (event) => {
                const transcript = event.results[0][0].transcript;
                document.getElementById('userSpeechText').innerText = transcript;
                document.getElementById('voiceResultBox').classList.remove('hidden');
                document.getElementById('aiSpeechText').innerText = '답변을 생각하고 있어요...';
                status.innerText = 'AI가 답변을 준비 중입니다.';

                const answer = await callGeminiAPI(transcript, true);
                currentAiAnswer = answer;
                document.getElementById('aiSpeechText').innerText = answer;
                status.innerText = '답변이 완료되었습니다!';
                speakText(answer);
            };

            recognition.onerror = () => {
                status.innerText = '소리를 잘 듣지 못했습니다. 다시 눌러서 말씀해 주세요.';
            };

            recognition.onend = () => {
                isListening = false;
                micBtn.classList.remove('pulse-ring', 'bg-red-700');
                micIcon.className = 'fa-solid fa-microphone text-6xl mb-2';
                micText.innerText = '누르고 말하기';
            };

            recognition.start();
        }

        function speakCurrentAnswer() {
            if (currentAiAnswer) speakText(currentAiAnswer);
        }

        // ==========================================
        // 3. 인공지능 챗봇 기능
        // ==========================================
        function appendMessage(text, isUser = false) {
            const container = document.getElementById('chatMessages');
            const wrapper = document.createElement('div');
            wrapper.className = isUser ? 'flex justify-end' : 'flex items-start space-x-2';

            if (isUser) {
                wrapper.innerHTML = `
                    <div class="bg-blue-700 text-white p-4 rounded-2xl rounded-tr-none shadow-sm max-w-[85%]">
                        <p class="text-lg leading-relaxed">${text}</p>
                    </div>
                `;
            } else {
                wrapper.innerHTML = `
                    <div class="bg-emerald-600 text-white w-10 h-10 rounded-full flex items-center justify-center shrink-0">
                        <i class="fa-solid fa-robot text-lg"></i>
                    </div>
                    <div class="bg-white p-4 rounded-2xl rounded-tl-none shadow-sm border border-gray-200 max-w-[85%]">
                        <p class="text-lg leading-relaxed">${text}</p>
                    </div>
                `;
            }

            container.appendChild(wrapper);
            container.scrollTop = container.scrollHeight;
        }

        async function sendChat() {
            const input = document.getElementById('chatInput');
            const text = input.value.trim();
            if (!text) return;

            input.value = '';
            appendMessage(text, true);

            const loadingId = 'loading-' + Date.now();
            const container = document.getElementById('chatMessages');
            const loadingDiv = document.createElement('div');
            loadingDiv.id = loadingId;
            loadingDiv.className = 'text-gray-500 text-base pl-12';
            loadingDiv.innerText = '은빛 도우미가 답변을 쓰고 있어요...';
            container.appendChild(loadingDiv);
            container.scrollTop = container.scrollHeight;

            const reply = await callGeminiAPI(text, false);
            const el = document.getElementById(loadingId);
            if (el) el.remove();

            appendMessage(reply, false);
            speakText(reply);
        }

        function sendQuickChat(text) {
            document.getElementById('chatInput').value = text;
            sendChat();
        }

        // ==========================================
        // 4. 문제 해결 퀴즈 기능
        // ==========================================
        const quizData = [
            {
                q: "모르는 번호로 '택배 주소가 잘못되었습니다'라며 인터넷 주소(링크)가 적힌 문자가 왔습니다. 어떻게 해야 할까요?",
                options: [
                    "주소를 눌러서 바로 확인한다",
                    "누르지 않고 바로 삭제한다",
                    "친구에게 전달해 본다"
                ],
                answer: 1,
                explanation: "출처가 불분명한 문자의 인터넷 주소는 누르면 사기 피해를 입을 수 있습니다. 절대 누르지 말고 삭제하세요!"
            },
            {
                q: "식당이나 카페에서 와이파이(무료 인터넷)를 쓰려면 어디로 들어가야 할까요?",
                options: [
                    "설정 → 와이파이(Wi-Fi)",
                    "카메라 앱",
                    "전화번호부"
                ],
                answer: 0,
                explanation: "톱니바퀴 모양의 '설정'을 누른 뒤 '와이파이(Wi-Fi)'를 켜면 무료 인터넷을 쓸 수 있습니다."
            },
            {
                q: "핸드폰 화면의 글씨가 너무 작아서 안 보일 때 가장 좋은 방법은?",
                options: [
                    "돋보기를 항상 들고 다닌다",
                    "설정에서 '글자 크기'를 키운다",
                    "핸드폰을 새로 산다"
                ],
                answer: 1,
                explanation: "설정 → 디스플레이 → 글자 크기에서 원하시는 만큼 크게 키우실 수 있습니다."
            },
            {
                q: "전화 통화 중에 실수로 음소거를 눌러 내 목소리가 상대방에게 안 들립니다. 어떤 그림을 다시 눌러야 할까요?",
                options: [
                    "빨간 전화기 그림",
                    "스피커 그림",
                    "마이크에 사선이 그어진 그림"
                ],
                answer: 2,
                explanation: "마이크에 사선이 그어져 있으면 내 소리가 차단된 상태입니다. 한 번 더 누르면 다시 목소리가 전달됩니다."
            },
            {
                q: "어두운 밤에 핸드폰으로 손전등을 켜려면 어떻게 해야 할까요?",
                options: [
                    "화면 맨 위를 아래로 쓸어내려 '손전등'을 누른다",
                    "카메라를 켜고 셔터를 계속 누른다",
                    "볼륨 버튼을 길게 누른다"
                ],
                answer: 0,
                explanation: "화면 맨 위에서 아래로 손가락을 쓸어내리면 나오는 빠른 설정창에서 '손전등' 그림을 누르면 불이 켜집니다."
            },
            {
                q: "실수로 잘못 찍은 사진을 지우고 싶을 때는 사진 아래의 어떤 그림을 눌러야 할까요?",
                options: [
                    "하트 그림",
                    "휴지통 그림",
                    "연필 그림"
                ],
                answer: 1,
                explanation: "사진을 누른 뒤 아래쪽에 있는 '휴지통' 그림을 누르면 필요 없는 사진을 깔끔하게 지울 수 있습니다."
            },
            {
                q: "경찰이나 은행 직원이라며 돈을 보내라거나 개인정보를 물어보는 전화가 왔습니다. 어떻게 해야 할까요?",
                options: [
                    "놀라서 시키는 대로 한다",
                    "전화를 바로 끊고 가족이나 112에 확인한다",
                    "통장 비밀번호를 알려준다"
                ],
                answer: 1,
                explanation: "경찰이나 은행은 전화로 돈이나 비밀번호를 요구하지 않습니다. 바로 끊고 가족이나 경찰에 확인하세요!"
            },
            {
                q: "카카오톡 대화방의 글씨만 따로 크게 키우고 싶을 때는 어디로 가야 할까요?",
                options: [
                    "카카오톡 설정 → 화면 → 글자 크기",
                    "전화번호부 → 내 연락처",
                    "사진첩 → 설정"
                ],
                answer: 0,
                explanation: "카카오톡 오른쪽 위 톱니바퀴(설정) → 화면 → 글자 크기에서 대화 글씨를 크게 키울 수 있습니다."
            },
            {
                q: "외출 중에 배터리가 얼마 남지 않았을 때, 배터리를 아끼는 가장 좋은 방법은?",
                options: [
                    "화면 밝기를 어둡게 줄인다",
                    "동영상을 계속 틀어둔다",
                    "소리 크기를 최대로 키운다"
                ],
                answer: 0,
                explanation: "화면 밝기를 낮추고 안 쓰는 앱을 닫으면 배터리를 훨씬 오래 쓰실 수 있습니다."
            },
            {
                q: "여러 앱을 누르다가 화면이 헷갈릴 때, 처음 화면(홈 화면)으로 돌아가려면 어떤 버튼을 누를까요?",
                options: [
                    "맨 아래 가운데 동그라미(홈) 버튼",
                    "옆면 전원 버튼을 길게 누른다",
                    "음량 줄이기 버튼"
                ],
                answer: 0,
                explanation: "화면 맨 아래 가운데에 있는 동그라미(홈) 버튼을 누르면 언제든지 처음 화면으로 안전하게 돌아옵니다."
            }
        ];

        const QUIZ_COUNT = 4; // 한 번에 풀 문제 수
        let currentQuizSet = [];
        let currentQuizIdx = 0;
        let quizScore = 0;

        // 배열을 무작위로 섞어 QUIZ_COUNT만큼 뽑기
        function pickRandomQuizzes() {
            const shuffled = [...quizData].sort(() => Math.random() - 0.5);
            currentQuizSet = shuffled.slice(0, QUIZ_COUNT);
            currentQuizIdx = 0;
            quizScore = 0;
        }

        function speakCurrentQuiz() {
            const data = currentQuizSet[currentQuizIdx];
            if (!data) return;
            const optionsText = data.options.map((opt, idx) => `${idx + 1}번, ${opt}`).join('. ');
            speakText(`문제입니다. ${data.q}. 보기는 다음과 같습니다. ${optionsText}`);
        }

        function renderQuiz() {
            if (currentQuizSet.length === 0) {
                pickRandomQuizzes();
            }
            const data = currentQuizSet[currentQuizIdx];
            document.getElementById('quizProgress').innerText = `${currentQuizIdx + 1} / ${currentQuizSet.length}`;
            document.getElementById('quizQuestion').innerText = data.q;

            const optionsEl = document.getElementById('quizOptions');
            optionsEl.innerHTML = '';

            const feedbackEl = document.getElementById('quizFeedback');
            feedbackEl.classList.add('hidden');

            const nextBtn = document.getElementById('nextQuizBtn');
            nextBtn.classList.add('hidden');
            nextBtn.innerHTML = currentQuizIdx === currentQuizSet.length - 1
                ? '결과 확인하기 <i class="fa-solid fa-check ml-2"></i>'
                : '다음 문제 풀기 <i class="fa-solid fa-arrow-right ml-2"></i>';
            nextBtn.onclick = nextQuiz;

            data.options.forEach((opt, idx) => {
                const btn = document.createElement('button');
                btn.className = 'w-full text-left p-4 rounded-2xl border-2 border-gray-300 text-xl font-bold bg-gray-50 hover:bg-amber-50 big-btn';
                btn.innerText = `${idx + 1}. ${opt}`;
                btn.onclick = () => checkQuizAnswer(idx, btn);
                optionsEl.appendChild(btn);
            });

            // 퀴즈가 열리거나 다음 문제로 넘어갈 때 자동으로 음성 읽기
            speakCurrentQuiz();
        }

        function checkQuizAnswer(selectedIdx, btn) {
            const data = currentQuizSet[currentQuizIdx];
            const feedbackEl = document.getElementById('quizFeedback');
            const buttons = document.querySelectorAll('#quizOptions button');
            buttons.forEach(b => b.disabled = true);

            feedbackEl.classList.remove('hidden', 'bg-green-100', 'text-green-900', 'bg-red-100', 'text-red-900');

            if (selectedIdx === data.answer) {
                quizScore++;
                btn.classList.add('bg-green-200', 'border-green-600');
                feedbackEl.classList.add('bg-green-100', 'text-green-900');
                feedbackEl.innerHTML = `<strong>정답입니다! 훌륭하세요 👏</strong><br>${data.explanation}`;
                speakText("정답입니다! " + data.explanation);
            } else {
                btn.classList.add('bg-red-200', 'border-red-600');
                buttons[data.answer].classList.add('bg-green-200', 'border-green-600');
                feedbackEl.classList.add('bg-red-100', 'text-red-900');
                feedbackEl.innerHTML = `<strong>아쉽네요! 정답은 ${data.answer + 1}번입니다.</strong><br>${data.explanation}`;
                speakText("아쉽네요. 정답은 " + (data.answer + 1) + "번입니다. " + data.explanation);
            }

            document.getElementById('nextQuizBtn').classList.remove('hidden');
        }

        function nextQuiz() {
            if (currentQuizIdx < currentQuizSet.length - 1) {
                currentQuizIdx++;
                renderQuiz();
            } else {
                showQuizComplete();
            }
        }

        function showQuizComplete() {
            document.getElementById('quizProgress').innerText = `완료!`;
            document.getElementById('quizQuestion').innerText = `${currentQuizSet.length}문제를 모두 푸셨습니다!`;
            const optionsEl = document.getElementById('quizOptions');
            optionsEl.innerHTML = `
                <div class="bg-amber-50 border-2 border-amber-300 rounded-2xl p-6 text-center space-y-2">
                    <p class="text-4xl">🎉</p>
                    <p class="text-2xl font-black text-gray-900">총 ${currentQuizSet.length}문제 중 ${quizScore}문제 정답!</p>
                    <p class="text-lg text-gray-700">참 잘하셨습니다, 어르신!</p>
                </div>
            `;
            document.getElementById('quizFeedback').classList.add('hidden');

            const nextBtn = document.getElementById('nextQuizBtn');
            nextBtn.classList.remove('hidden');
            nextBtn.innerHTML = '새로운 문제로 다시 풀기 <i class="fa-solid fa-rotate-right ml-2"></i>';
            nextBtn.onclick = restartQuiz;

            speakText(`${currentQuizSet.length}문제를 모두 푸셨습니다! 총 ${currentQuizSet.length}문제 중 ${quizScore}문제를 맞히셨습니다. 참 잘하셨습니다!`);
        }

        function restartQuiz() {
            pickRandomQuizzes();
            renderQuiz();
        }

        // ==========================================
        // 5. 기본 핸드폰 사용능력 학습 도우미
        // ==========================================
        const learnItems = [
            {
                icon: 'fa-phone',
                color: 'bg-blue-600',
                title: '전화 걸고 받기 · 스피커폰',
                subtitle: '전화 연습 3단계 바로 하기',
                tutStartStep: 0,
                tutEndStep: 2
            },
            {
                icon: 'fa-comment-dots',
                color: 'bg-yellow-500',
                title: '문자·카톡 사진 보내기',
                subtitle: '사진 보내기 3단계 바로 하기',
                tutStartStep: 3,
                tutEndStep: 5
            },
            {
                icon: 'fa-volume-high',
                color: 'bg-teal-600',
                title: '화면 밝기 · 소리 조절하기',
                subtitle: '밝기·소리 조절 1단계 바로 하기',
                tutStartStep: 6,
                tutEndStep: 6
            },
            {
                icon: 'fa-text-height',
                color: 'bg-purple-600',
                title: '화면 글씨 키우기',
                subtitle: '글씨 키우기 연습 바로 하기',
                tutStartStep: 7,
                tutEndStep: 7
            },
            {
                icon: 'fa-comments',
                color: 'bg-emerald-600',
                title: 'AI 챗봇 대화 연습하기',
                subtitle: '챗봇 질문 보내기 1단계 바로 하기',
                tutStartStep: 8,
                tutEndStep: 8
            }
        ];

        function renderLearnCards() {
            const container = document.getElementById('learnList');
            container.innerHTML = '';

            learnItems.forEach((item) => {
                const card = document.createElement('button');
                card.className = 'w-full text-left bg-white border-2 border-gray-200 hover:border-yellow-400 rounded-3xl p-5 shadow-sm flex items-center justify-between big-btn';
                card.onclick = () => {
                    startTutorial(item.tutStartStep, item.tutEndStep);
                };
                card.innerHTML = `
                    <div class="flex items-center space-x-4">
                        <div class="${item.color} text-white w-14 h-14 rounded-2xl flex items-center justify-center shrink-0">
                            <i class="fa-solid ${item.icon} text-2xl"></i>
                        </div>
                        <div>
                            <h3 class="text-xl font-black text-gray-900">${item.title}</h3>
                            <p class="text-base font-bold text-indigo-700 mt-0.5">${item.subtitle}</p>
                        </div>
                    </div>
                    <i class="fa-solid fa-chevron-right text-2xl text-indigo-500"></i>
                `;
                container.appendChild(card);
            });
        }

        // ==========================================
        // 6. 앱 실행 시 바로 시작하는 터치 튜토리얼
        // ==========================================
        let tutStep = 0;
        let tutRangeStart = 0;
        let tutRangeEnd = 8;
        let selectedTutPhoto = { icon: 'fa-spa', color: 'text-pink-500', bg: 'bg-pink-100', border: 'border-pink-300', name: '예쁜 꽃 사진.jpg' };

        function selectTutPhoto(name, icon, color, bg, border) {
            selectedTutPhoto = { name, icon, color, bg, border };
            speakText(name + '을 선택하셨습니다. 이제 전송 버튼을 눌러보세요.');
            nextTutorialStep();
        }

        function updateTutBrightness(val) {
            const box = document.getElementById('tutBrightPreview');
            const label = document.getElementById('tutBrightVal');
            if (box) box.style.filter = `brightness(${val}%)`;
            if (label) label.innerText = `${val}%`;
        }

        function updateTutVolume(val) {
            const label = document.getElementById('tutVolVal');
            if (label) label.innerText = `${val}%`;
        }

        function updateTutFontSize(sizePx, labelText) {
            const preview = document.getElementById('tutFontPreview');
            const status = document.getElementById('tutFontStatus');
            if (preview) {
                preview.style.fontSize = `${sizePx}px`;
            }
            if (status) {
                status.innerText = `현재 크기: ${labelText}`;
            }
            speakText(`${labelText} 글씨 크기입니다.`);
        }

        function simulateTutChat(question, answer) {
            const area = document.getElementById('tutChatArea');
            if (area) {
                area.innerHTML += `
                    <div class="flex justify-end">
                        <div class="bg-blue-700 text-white p-3 rounded-2xl rounded-tr-none max-w-[85%] font-bold text-base shadow">
                            ${question}
                        </div>
                    </div>
                    <div class="flex items-start space-x-2">
                        <div class="bg-emerald-600 text-white w-9 h-9 rounded-full flex items-center justify-center shrink-0">
                            <i class="fa-solid fa-robot text-sm"></i>
                        </div>
                        <div class="bg-white p-3 rounded-2xl rounded-tl-none max-w-[85%] font-bold text-base shadow border border-gray-200">
                            ${answer}
                        </div>
                    </div>
                `;
                area.scrollTop = area.scrollHeight;
            }
            speakText(answer);
        }

        const tutSteps = [
            {
                title: '전화 걸어보기',
                instruction: '반짝이는 초록색 전화 버튼을<br>손가락으로 눌러보세요!',
                voice: '먼저 전화를 걸어볼까요? 반짝이는 초록색 전화 버튼을 손가락으로 눌러보세요.',
                render: () => `
                    <div class="text-center text-gray-700 font-bold text-lg mt-4">내 핸드폰 화면 (연습용)</div>
                    <div class="grid grid-cols-2 gap-6 my-auto px-2">
                        <div class="bg-white/70 rounded-3xl p-6 flex flex-col items-center opacity-50">
                            <i class="fa-solid fa-camera text-5xl text-gray-500 mb-2"></i>
                            <span class="text-gray-600 font-bold text-lg">카메라</span>
                        </div>
                        <button onclick="nextTutorialStep()" class="tap-guide bg-green-500 text-white rounded-3xl p-6 flex flex-col items-center shadow-2xl cursor-pointer">
                            <i class="fa-solid fa-phone text-5xl mb-2"></i>
                            <span class="font-black text-2xl">전화</span>
                        </button>
                        <div class="bg-white/70 rounded-3xl p-6 flex flex-col items-center opacity-50">
                            <i class="fa-solid fa-gear text-5xl text-gray-500 mb-2"></i>
                            <span class="text-gray-600 font-bold text-lg">설정</span>
                        </div>
                        <div class="bg-white/70 rounded-3xl p-6 flex flex-col items-center opacity-50">
                            <i class="fa-solid fa-image text-5xl text-gray-500 mb-2"></i>
                            <span class="text-gray-600 font-bold text-lg">사진첩</span>
                        </div>
                    </div>
                    <div class="text-center text-blue-900 font-black text-lg pb-2">👆 노란 테두리 버튼을 누르세요</div>
                `
            },
            {
                title: '통화 연결하기',
                instruction: '잘하셨어요! 이제 아래의<br>초록색 통화 버튼을 눌러보세요!',
                voice: '잘하셨어요! 이제 아래의 초록색 통화 버튼을 눌러보세요.',
                render: () => `
                    <div class="bg-white rounded-3xl p-6 text-center shadow-md mt-6">
                        <p class="text-gray-500 font-bold text-lg">딸 (큰딸)</p>
                        <p class="text-3xl font-black text-gray-900 tracking-wider mt-1">010-1234-5678</p>
                    </div>
                    <div class="flex flex-col items-center my-auto">
                        <button onclick="nextTutorialStep()" class="tap-guide w-32 h-32 rounded-full bg-green-500 text-white flex flex-col items-center justify-center shadow-2xl cursor-pointer">
                            <i class="fa-solid fa-phone-volume text-5xl"></i>
                            <span class="font-black text-lg mt-1">통화</span>
                        </button>
                    </div>
                    <div class="text-center text-blue-900 font-black text-lg pb-2">👆 통화 버튼을 누르면 다음으로 넘어갑니다</div>
                `
            },
            {
                title: '스피커폰 켜기',
                instruction: '통화가 연결됐어요! 소리를 크게 들으려면<br>반짝이는 <span class="text-blue-700">스피커</span> 버튼을 눌러보세요.',
                voice: '통화가 연결됐습니다! 귀에 대지 않고 소리를 크게 들으려면 반짝이는 스피커 버튼을 눌러보세요.',
                render: () => `
                    <div class="bg-gray-900 text-white rounded-3xl p-6 text-center shadow-xl mt-4">
                        <p class="text-green-400 font-bold text-lg animate-pulse">● 통화 중 00:05</p>
                        <p class="text-3xl font-black mt-2">딸 (큰딸)</p>
                    </div>
                    <div class="grid grid-cols-3 gap-4 my-auto">
                        <div class="bg-white/70 rounded-2xl p-4 flex flex-col items-center opacity-50">
                            <i class="fa-solid fa-microphone-slash text-3xl text-gray-600 mb-2"></i>
                            <span class="text-gray-700 font-bold text-base">음소거</span>
                        </div>
                        <button onclick="nextTutorialStep()" class="tap-guide bg-blue-600 text-white rounded-2xl p-4 flex flex-col items-center shadow-2xl cursor-pointer">
                            <i class="fa-solid fa-volume-high text-4xl mb-2"></i>
                            <span class="font-black text-lg">스피커</span>
                        </button>
                        <div class="bg-white/70 rounded-2xl p-4 flex flex-col items-center opacity-50">
                            <i class="fa-solid fa-table-cells text-3xl text-gray-600 mb-2"></i>
                            <span class="text-gray-700 font-bold text-base">키패드</span>
                        </div>
                    </div>
                    <div class="flex justify-center pb-2">
                        <div class="w-20 h-20 rounded-full bg-red-600/40 flex items-center justify-center opacity-50">
                            <i class="fa-solid fa-phone-slash text-3xl text-white"></i>
                        </div>
                    </div>
                `
            },
            {
                title: '사진 보내기',
                instruction: '이번엔 문자·카톡에서 사진 보낼 때!<br>아래 더하기(+) 버튼을 눌러보세요.',
                voice: '이번엔 사진 보내기 연습입니다. 왼쪽 아래의 더하기 버튼을 눌러보세요.',
                render: () => `
                    <div class="space-y-3 mt-4">
                        <div class="bg-yellow-300 text-gray-900 p-4 rounded-2xl rounded-tr-none ml-auto max-w-[80%] font-bold text-lg shadow">
                            엄마, 사진 하나 보내줘!
                        </div>
                        <div class="bg-white text-gray-900 p-4 rounded-2xl rounded-tl-none max-w-[80%] font-bold text-lg shadow">
                            그래~ 잠깐만 기다려라.
                        </div>
                    </div>
                    <div class="bg-white p-3 rounded-2xl shadow-lg flex items-center space-x-3 mt-auto mb-2">
                        <button onclick="nextTutorialStep()" class="tap-guide w-16 h-16 rounded-2xl bg-blue-600 text-white flex items-center justify-center shadow-xl shrink-0 cursor-pointer">
                            <i class="fa-solid fa-plus text-4xl"></i>
                        </button>
                        <div class="flex-1 bg-gray-100 h-14 rounded-xl flex items-center px-4 text-gray-400 font-bold text-lg">
                            여기에 글자 입력...
                        </div>
                    </div>
                `
            },
            {
                title: '사진 직접 선택',
                instruction: '보내고 싶은 사진을<br>하나 직접 눌러서 골라보세요!',
                voice: '보내고 싶은 사진을 아래에서 하나 직접 눌러서 골라보세요.',
                render: () => `
                    <div class="text-center text-gray-800 font-black text-lg mt-2">내 사진첩 (하나를 누르세요)</div>
                    <div class="grid grid-cols-2 gap-4 my-auto">
                        <button onclick="selectTutPhoto('예쁜 꽃 사진', 'fa-spa', 'text-pink-500', 'bg-pink-100', 'border-pink-400')" class="tap-guide bg-pink-100 border-2 border-pink-300 rounded-3xl p-5 flex flex-col items-center shadow-md cursor-pointer">
                            <i class="fa-solid fa-spa text-5xl text-pink-500 mb-2"></i>
                            <span class="font-black text-pink-900 text-lg">예쁜 꽃</span>
                        </button>
                        <button onclick="selectTutPhoto('귀여운 강아지', 'fa-dog', 'text-amber-600', 'bg-amber-100', 'border-amber-400')" class="bg-amber-100 border-4 border-amber-300 hover:border-yellow-400 rounded-3xl p-5 flex flex-col items-center shadow-md cursor-pointer big-btn">
                            <i class="fa-solid fa-dog text-5xl text-amber-600 mb-2"></i>
                            <span class="font-black text-amber-900 text-lg">강아지</span>
                        </button>
                        <button onclick="selectTutPhoto('맑은 하늘', 'fa-sun', 'text-sky-500', 'bg-sky-100', 'border-sky-400')" class="bg-sky-100 border-4 border-sky-300 hover:border-yellow-400 rounded-3xl p-5 flex flex-col items-center shadow-md cursor-pointer big-btn">
                            <i class="fa-solid fa-sun text-5xl text-sky-500 mb-2"></i>
                            <span class="font-black text-sky-900 text-lg">맑은 하늘</span>
                        </button>
                        <button onclick="selectTutPhoto('맛있는 과일', 'fa-apple-whole', 'text-red-500', 'bg-red-100', 'border-red-400')" class="bg-red-100 border-4 border-red-300 hover:border-yellow-400 rounded-3xl p-5 flex flex-col items-center shadow-md cursor-pointer big-btn">
                            <i class="fa-solid fa-apple-whole text-5xl text-red-500 mb-2"></i>
                            <span class="font-black text-red-900 text-lg">과일</span>
                        </button>
                    </div>
                    <div class="text-center text-blue-900 font-black text-base pb-2">👆 마음에 드는 사진을 터치하세요!</div>
                `
            },
            {
                title: '전송하기',
                instruction: '고르신 사진이 맞나요? 오른쪽의<br>노란색 전송 버튼을 눌러보세요!',
                voice: '고르신 사진이 맞으신가요? 오른쪽의 노란색 전송 버튼을 눌러보세요.',
                render: () => `
                    <div class="bg-white rounded-3xl p-4 shadow-md my-auto text-center">
                        <div class="${selectedTutPhoto.bg} rounded-2xl h-44 flex flex-col items-center justify-center border-2 ${selectedTutPhoto.border}">
                            <i class="fa-solid ${selectedTutPhoto.icon} text-6xl ${selectedTutPhoto.color} mb-2"></i>
                            <span class="text-gray-900 font-black text-xl">${selectedTutPhoto.name}</span>
                        </div>
                    </div>
                    <div class="bg-white p-3 rounded-2xl shadow-lg flex items-center justify-between space-x-3 mb-2">
                        <span class="text-gray-700 font-bold text-lg pl-2">사진 1장 선택됨</span>
                        <button onclick="nextTutorialStep()" class="tap-guide bg-yellow-400 text-gray-900 px-8 py-4 rounded-2xl font-black text-2xl shadow-xl cursor-pointer">
                            전송
                        </button>
                    </div>
                `
            },
            {
                title: '밝기 · 소리 조절',
                instruction: '막대를 좌우로 밀어 <span class="text-amber-700">밝기</span>와 <span class="text-blue-700">소리</span>를<br>조절해 보고 다음을 눌러보세요!',
                voice: '막대를 좌우로 밀어 화면 밝기와 벨소리 크기를 조절해 보고 아래 버튼을 눌러보세요.',
                render: () => `
                    <div id="tutBrightPreview" class="bg-white rounded-3xl p-5 shadow-lg space-y-6 my-auto transition-all">
                        <div>
                            <div class="flex justify-between items-center mb-2">
                                <span class="text-xl font-black text-gray-900"><i class="fa-solid fa-sun text-amber-500 mr-2"></i>화면 밝기</span>
                                <span id="tutBrightVal" class="text-lg font-bold text-amber-700">100%</span>
                            </div>
                            <input type="range" min="40" max="120" value="100" oninput="updateTutBrightness(this.value)" class="w-full h-4 accent-amber-500 cursor-pointer">
                        </div>
                        <div class="border-t-2 border-gray-100 pt-5">
                            <div class="flex justify-between items-center mb-2">
                                <span class="text-xl font-black text-gray-900"><i class="fa-solid fa-volume-high text-blue-600 mr-2"></i>소리 크기</span>
                                <span id="tutVolVal" class="text-lg font-bold text-blue-700">80%</span>
                            </div>
                            <input type="range" min="0" max="100" value="80" oninput="updateTutVolume(this.value)" class="w-full h-4 accent-blue-600 cursor-pointer">
                        </div>
                    </div>
                    <button onclick="nextTutorialStep()" class="tap-guide w-full bg-green-600 text-white py-4 rounded-2xl font-black text-2xl shadow-xl cursor-pointer mb-2">
                        ${tutStep === tutRangeEnd ? '연습 완료하기!' : '다음 연습으로!'}
                    </button>
                `
            },
            {
                title: '화면 글씨 키우기',
                instruction: '아래 버튼을 눌러 <span class="text-purple-700">글씨 크기</span>를<br>직접 키워보세요!',
                voice: '마지막으로 화면 글씨 키우기 연습입니다. 아래의 크게, 아주 크게, 왕크게 버튼을 눌러 글씨가 커지는지 확인해 보세요.',
                render: () => `
                    <div class="bg-white rounded-3xl p-5 shadow-lg my-auto space-y-5 text-center">
                        <span id="tutFontStatus" class="inline-block bg-purple-100 text-purple-900 px-4 py-1 rounded-full font-bold text-base">현재 크기: 보통</span>
                        <div class="bg-gray-50 border-2 border-purple-200 rounded-2xl p-4 min-h-[130px] flex items-center justify-center">
                            <p id="tutFontPreview" class="font-bold text-gray-900 leading-snug transition-all" style="font-size: 18px;">
                                안녕하세요 어르신!<br>글씨가 잘 보이시나요?
                            </p>
                        </div>
                        <div class="grid grid-cols-2 gap-3">
                            <button onclick="updateTutFontSize(16, '보통')" class="bg-gray-200 hover:bg-gray-300 text-gray-900 py-3 rounded-2xl font-black text-base big-btn">
                                보통
                            </button>
                            <button onclick="updateTutFontSize(22, '크게')" class="bg-purple-200 hover:bg-purple-300 text-purple-900 py-3 rounded-2xl font-black text-lg big-btn">
                                크게
                            </button>
                            <button onclick="updateTutFontSize(28, '아주 크게')" class="bg-purple-400 hover:bg-purple-500 text-white py-3 rounded-2xl font-black text-xl big-btn">
                                아주 크게
                            </button>
                            <button onclick="updateTutFontSize(34, '왕크게')" class="tap-guide bg-purple-700 text-white py-3 rounded-2xl font-black text-2xl shadow-lg cursor-pointer">
                                왕크게
                            </button>
                        </div>
                    </div>
                    <button onclick="nextTutorialStep()" class="w-full bg-green-600 text-white py-4 rounded-2xl font-black text-2xl shadow-xl cursor-pointer mb-2 big-btn">
                        ${tutStep === tutRangeEnd ? '연습 완료하기!' : '다음 연습으로!'}
                    </button>
                `
            },
            {
                title: 'AI 챗봇 사용하기',
                instruction: '반짝이는 <span class="text-emerald-700">추천 질문 버튼</span>을 눌러<br>AI 챗봇에게 물어보세요!',
                voice: 'AI 챗봇 사용 연습입니다. 아래에 있는 초록색 추천 질문 버튼을 눌러 AI에게 질문해 보세요.',
                render: () => `
                    <div id="tutChatArea" class="bg-gray-50 border-2 border-emerald-200 rounded-3xl p-4 space-y-3 flex-1 overflow-y-auto mb-3 shadow-inner">
                        <div class="flex items-start space-x-2">
                            <div class="bg-emerald-600 text-white w-9 h-9 rounded-full flex items-center justify-center shrink-0">
                                <i class="fa-solid fa-robot text-sm"></i>
                            </div>
                            <div class="bg-white p-3 rounded-2xl rounded-tl-none max-w-[85%] font-bold text-base shadow border border-gray-200">
                                안녕하세요! 궁금한 버튼을 눌러보시거나 아래에 글을 쓰고 전송을 눌러보세요.
                            </div>
                        </div>
                    </div>
                    <div class="space-y-2 mb-3">
                        <p class="text-sm font-bold text-emerald-900 text-center">👇 아래 버튼을 눌러 질문을 보내보세요</p>
                        <div class="flex space-x-2 justify-center">
                            <button onclick="simulateTutChat('건강 걷기 팁 알려줘', '하루 30분 정도 가볍게 걸으시고, 중간중간 물을 꼭 드세요!')" class="tap-guide bg-emerald-600 text-white px-4 py-3 rounded-2xl font-black text-base shadow-lg cursor-pointer">
                                건강 걷기 팁
                            </button>
                            <button onclick="simulateTutChat('오늘 날씨 어때?', '외출하실 때는 겉옷을 챙기시고, 바람이 부니 따뜻하게 입으세요!')" class="bg-emerald-100 text-emerald-900 border-2 border-emerald-300 px-4 py-3 rounded-2xl font-black text-base shadow cursor-pointer big-btn">
                                오늘 날씨 어때?
                            </button>
                        </div>
                    </div>
                    <button onclick="nextTutorialStep()" class="w-full bg-green-600 text-white py-4 rounded-2xl font-black text-2xl shadow-xl cursor-pointer mb-1 big-btn">
                        연습 완료하기!
                    </button>
                `
            }
        ];

        function startTutorial(stepIndex = 0, endStepIndex = tutSteps.length - 1) {
            tutStep = stepIndex;
            tutRangeStart = stepIndex;
            tutRangeEnd = endStepIndex;
            document.getElementById('tutorialOverlay').classList.remove('hidden');
            renderTutorialStep();
        }

        function renderTutorialStep() {
            const step = tutSteps[tutStep];
            const currentInRange = tutStep - tutRangeStart + 1;
            const totalInRange = tutRangeEnd - tutRangeStart + 1;
            document.getElementById('tutStepBadge').innerText = `${currentInRange} / ${totalInRange} 단계`;
            document.getElementById('tutTitle').innerText = step.title;
            document.getElementById('tutInstruction').innerHTML = step.instruction;
            document.getElementById('tutScreen').innerHTML = step.render();
            speakText(step.voice);
        }

        function nextTutorialStep() {
            if (tutStep < tutRangeEnd && tutStep < tutSteps.length - 1) {
                tutStep++;
                renderTutorialStep();
            } else {
                finishTutorial();
            }
        }

        function speakTutorial() {
            if (tutSteps[tutStep]) {
                speakText(tutSteps[tutStep].voice);
            }
        }

        function finishTutorial() {
            closeTutorial();
            showToast('참 잘하셨어요! 이제 앱을 편하게 사용하세요.');
            speakText('참 잘하셨어요! 이제 은빛 도우미를 편하게 사용해 보세요.');
        }

        function closeTutorial() {
            document.getElementById('tutorialOverlay').classList.add('hidden');
            if ('speechSynthesis' in window) window.speechSynthesis.cancel();
        }

        // 앱이 열리자마자 자동으로 튜토리얼 시작
        window.addEventListener('DOMContentLoaded', () => {
            startTutorial();
        });
    </script>
</body>
</html>
