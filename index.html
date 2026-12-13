```html
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>한자 훈·음 매칭 테스트</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Noto Serif KR (한자 가독성) & Pretendard/Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Noto+Sans+KR:wght@400;500;700;800&family=Noto+Serif+KR:wght@600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Noto Sans KR', 'Inter', sans-serif;
            background-color: #f8fafc;
            color: #0f172a;
            -webkit-tap-highlight-color: transparent;
        }
        .hanja-font {
            font-family: 'Noto Serif KR', serif;
        }
        /* 부드러운 전환 효과 */
        .btn-option {
            transition: all 0.15s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .btn-option:active {
            transform: scale(0.98);
        }
        @keyframes shake {
            0%, 100% { transform: translateX(0); }
            25% { transform: translateX(-6px); }
            75% { transform: translateX(6px); }
        }
        .animate-shake {
            animation: shake 0.3s ease-in-out;
        }
        @keyframes pop {
            0% { transform: scale(0.95); }
            50% { transform: scale(1.03); }
            100% { transform: scale(1); }
        }
        .animate-pop {
            animation: pop 0.25s ease-out;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col">

    <!-- 상단 네비게이션 바 -->
    <header class="bg-white border-b border-slate-200 sticky top-0 z-10 shadow-sm">
        <div class="max-w-3xl mx-auto px-4 h-16 flex items-center justify-between">
            <div class="flex items-center gap-2 cursor-pointer" onclick="goHome()">
                <div class="w-9 h-9 rounded-xl bg-indigo-600 text-white flex items-center justify-center font-bold hanja-font text-xl shadow-sm">
                    漢
                </div>
                <div>
                    <h1 class="font-bold text-lg text-slate-800 leading-tight">한자 훈·음 마스터</h1>
                    <p class="text-xs text-slate-500">시험범위 완벽 대비 매칭 앱</p>
                </div>
            </div>
            <div class="flex items-center gap-2">
                <button onclick="openStudyListModal()" class="text-sm font-medium text-slate-600 hover:text-indigo-600 bg-slate-100 hover:bg-indigo-50 px-3 py-2 rounded-lg transition">
                    전체 한자표 (<span id="total-count-badge">0</span>)
                </button>
            </div>
        </div>
    </header>

    <!-- 메인 컨테이너 -->
    <main class="flex-1 max-w-3xl w-full mx-auto px-4 py-6 flex flex-col justify-center">

        <!-- 1. 홈 화면 (모드 선택) -->
        <section id="home-screen" class="space-y-6">
            <div class="bg-gradient-to-br from-indigo-600 to-violet-700 rounded-3xl p-6 sm:p-8 text-white shadow-lg">
                <span class="inline-block px-3 py-1 bg-white/20 rounded-full text-xs font-semibold tracking-wide mb-3">
                    시험 범위 데이터 탑재 완료
                </span>
                <h2 class="text-2xl sm:text-3xl font-extrabold mb-2">
                    뜻(훈)과 음을 동시에 매칭하세요!
                </h2>
                <p class="text-indigo-100 text-sm sm:text-base leading-relaxed">
                    제시된 한자를 보고 알맞은 <strong>뜻 후보 4개 중 1개</strong>, <strong>음 후보 4개 중 1개</strong>를 각각 선택하여 짝을 맞추는 클래스카드 스타일 암기 테스트입니다.
                </p>
            </div>

            <!-- 테스트 모드 선택 카드 -->
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <button onclick="startQuiz(20)" class="group bg-white p-6 rounded-2xl border-2 border-slate-200 hover:border-indigo-500 shadow-sm hover:shadow-md transition text-left flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between mb-3">
                            <span class="w-11 h-11 rounded-xl bg-indigo-50 text-indigo-600 flex items-center justify-center font-bold text-lg group-hover:bg-indigo-600 group-hover:text-white transition">20</span>
                            <span class="text-xs font-semibold text-indigo-600 bg-indigo-50 px-2.5 py-1 rounded-full">빠른 복습</span>
                        </div>
                        <h3 class="text-lg font-bold text-slate-800 mb-1">20문제 테스트</h3>
                        <p class="text-sm text-slate-500">시험 범위 중 무작위 20문제를 출제합니다.</p>
                    </div>
                </button>

                <button onclick="startQuiz(50)" class="group bg-white p-6 rounded-2xl border-2 border-slate-200 hover:border-violet-500 shadow-sm hover:shadow-md transition text-left flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between mb-3">
                            <span class="w-11 h-11 rounded-xl bg-violet-50 text-violet-600 flex items-center justify-center font-bold text-lg group-hover:bg-violet-600 group-hover:text-white transition">50</span>
                            <span class="text-xs font-semibold text-violet-600 bg-violet-50 px-2.5 py-1 rounded-full">실전 대비</span>
                        </div>
                        <h3 class="text-lg font-bold text-slate-800 mb-1">50문제 테스트</h3>
                        <p class="text-sm text-slate-500">집중력 있게 50문제를 연속으로 테스트합니다.</p>
                    </div>
                </button>

                <button onclick="startQuiz('ALL')" class="group bg-white p-6 rounded-2xl border-2 border-slate-200 hover:border-emerald-500 shadow-sm hover:shadow-md transition text-left flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between mb-3">
                            <span class="w-11 h-11 rounded-xl bg-emerald-50 text-emerald-600 flex items-center justify-center font-bold text-lg group-hover:bg-emerald-600 group-hover:text-white transition">ALL</span>
                            <span class="text-xs font-semibold text-emerald-600 bg-emerald-50 px-2.5 py-1 rounded-full">마스터 도전</span>
                        </div>
                        <h3 class="text-lg font-bold text-slate-800 mb-1">전체 범위 테스트</h3>
                        <p class="text-sm text-slate-500">수록된 모든 한자(<span id="home-all-count">0</span>자)를 빠짐없이 풉니다.</p>
                    </div>
                </button>

                <button id="wrong-note-btn" onclick="startWrongQuiz()" class="group bg-white p-6 rounded-2xl border-2 border-slate-200 hover:border-rose-500 shadow-sm hover:shadow-md transition text-left flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between mb-3">
                            <span class="w-11 h-11 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center font-bold text-lg group-hover:bg-rose-600 group-hover:text-white transition">!</span>
                            <span id="wrong-count-badge" class="text-xs font-semibold text-rose-600 bg-rose-50 px-2.5 py-1 rounded-full">0개 저장됨</span>
                        </div>
                        <h3 class="text-lg font-bold text-slate-800 mb-1">오답 집중 테스트</h3>
                        <p class="text-sm text-slate-500">틀렸던 한자들만 모아서 완벽히 외울 때까지 반복합니다.</p>
                    </div>
                </button>
            </div>
        </section>

        <!-- 2. 퀴즈 진행 화면 -->
        <section id="quiz-screen" class="hidden space-y-5">
            <!-- 상단 진행바 및 상태 -->
            <div class="bg-white p-4 rounded-2xl border border-slate-200 shadow-sm">
                <div class="flex items-center justify-between text-sm font-semibold mb-2">
                    <span class="text-slate-600">진행도: <span id="progress-text" class="text-indigo-600">1 / 20</span></span>
                    <div class="flex items-center gap-3">
                        <span class="text-emerald-600">정답 <span id="score-correct">0</span></span>
                        <span class="text-rose-500">오답 <span id="score-wrong">0</span></span>
                    </div>
                </div>
                <div class="w-full bg-slate-100 h-2.5 rounded-full overflow-hidden">
                    <div id="progress-bar" class="bg-indigo-600 h-full transition-all duration-300 rounded-full" style="width: 5%"></div>
                </div>
            </div>

            <!-- 문제 카드 (한자 표시) -->
            <div id="question-card" class="bg-white rounded-3xl border border-slate-200 shadow-sm p-6 sm:p-8 text-center relative overflow-hidden">
                <span class="inline-block text-xs font-semibold text-slate-400 bg-slate-100 px-3 py-1 rounded-full mb-3">
                    알맞은 뜻(훈)과 음을 각각 선택하세요
                </span>
                <div id="target-hanja" class="hanja-font text-7xl sm:text-8xl font-bold text-slate-900 my-4 select-none">
                    天
                </div>

                <!-- 현재 선택된 조합 미리보기 바 -->
                <div class="mt-4 inline-flex items-center justify-center gap-2 bg-slate-50 border border-slate-200 px-5 py-2.5 rounded-2xl min-w-[220px]">
                    <span id="preview-meaning" class="font-bold text-base sm:text-lg text-slate-400">뜻 선택</span>
                    <span class="text-slate-300">|</span>
                    <span id="preview-sound" class="font-bold text-base sm:text-lg text-slate-400">음 선택</span>
                </div>
            </div>

            <!-- 선택지 영역: 뜻(훈) 4개 & 음 4개 -->
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                <!-- 뜻(훈) 선택 박스 -->
                <div class="bg-white p-4 sm:p-5 rounded-2xl border border-slate-200 shadow-sm">
                    <div class="flex items-center justify-between mb-3">
                        <span class="text-xs font-bold uppercase tracking-wider text-indigo-600 bg-indigo-50 px-2.5 py-1 rounded-md">
                            1. 뜻 (훈) 후보
                        </span>
                        <span id="meaning-status" class="text-xs text-slate-400">1개를 고르세요</span>
                    </div>
                    <div id="meaning-options" class="grid grid-cols-1 gap-2.5">
                        <!-- JS로 4개 버튼 생성 -->
                    </div>
                </div>

                <!-- 음 선택 박스 -->
                <div class="bg-white p-4 sm:p-5 rounded-2xl border border-slate-200 shadow-sm">
                    <div class="flex items-center justify-between mb-3">
                        <span class="text-xs font-bold uppercase tracking-wider text-violet-600 bg-violet-50 px-2.5 py-1 rounded-md">
                            2. 소리 (음) 후보
                        </span>
                        <span id="sound-status" class="text-xs text-slate-400">1개를 고르세요</span>
                    </div>
                    <div id="sound-options" class="grid grid-cols-2 gap-2.5">
                        <!-- JS로 4개 버튼 생성 -->
                    </div>
                </div>
            </div>

            <!-- 피드백 & 다음 문제 버튼 영역 -->
            <div id="feedback-area" class="hidden rounded-2xl p-4 sm:p-5 border text-center space-y-3 animate-pop">
                <div id="feedback-title" class="font-bold text-lg"></div>
                <p id="feedback-desc" class="text-sm"></p>
                <button id="next-btn" onclick="nextQuestion()" class="w-full sm:w-auto px-8 py-3 bg-slate-900 hover:bg-slate-800 text-white font-bold rounded-xl shadow transition">
                    다음 문제로 →
                </button>
            </div>
        </section>

        <!-- 3. 결과 화면 -->
        <section id="result-screen" class="hidden space-y-6">
            <div class="bg-white rounded-3xl border border-slate-200 shadow-sm p-6 sm:p-8 text-center">
                <div class="w-16 h-16 rounded-2xl bg-indigo-100 text-indigo-600 flex items-center justify-center mx-auto mb-4 text-3xl font-bold">
                    ✓
                </div>
                <h2 class="text-2xl font-extrabold text-slate-800 mb-1">테스트 완료!</h2>
                <p class="text-slate-500 text-sm mb-6">수고하셨습니다. 학습 결과를 확인해보세요.</p>

                <div class="grid grid-cols-3 gap-3 max-w-md mx-auto mb-6">
                    <div class="bg-slate-50 p-4 rounded-2xl border border-slate-100">
                        <div class="text-xs text-slate-500 mb-1">총 문제</div>
                        <div id="res-total" class="text-xl font-extrabold text-slate-800">20</div>
                    </div>
                    <div class="bg-emerald-50 p-4 rounded-2xl border border-emerald-100">
                        <div class="text-xs text-emerald-600 mb-1">정답</div>
                        <div id="res-correct" class="text-xl font-extrabold text-emerald-700">18</div>
                    </div>
                    <div class="bg-indigo-50 p-4 rounded-2xl border border-indigo-100">
                        <div class="text-xs text-indigo-600 mb-1">정답률</div>
                        <div id="res-rate" class="text-xl font-extrabold text-indigo-700">90%</div>
                    </div>
                </div>

                <div class="flex flex-col sm:flex-row gap-3 justify-center">
                    <button id="retry-wrong-session-btn" onclick="retrySessionWrong()" class="hidden px-6 py-3.5 bg-rose-600 hover:bg-rose-700 text-white font-bold rounded-xl shadow-sm transition">
                        이번에 틀린 문제만 다시 풀기
                    </button>
                    <button onclick="goHome()" class="px-6 py-3.5 bg-slate-800 hover:bg-slate-900 text-white font-bold rounded-xl shadow-sm transition">
                        홈으로 돌아가기
                    </button>
                </div>
            </div>

            <!-- 오답 리스트 요약 -->
            <div id="session-wrong-list-container" class="hidden bg-white rounded-3xl border border-slate-200 shadow-sm p-6">
                <h3 class="font-bold text-slate-800 mb-4 flex items-center gap-2">
                    <span class="w-2 h-2 rounded-full bg-rose-500"></span>
                    이번 테스트에서 틀린 한자
                </h3>
                <div id="session-wrong-list" class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <!-- JS 렌더링 -->
                </div>
            </div>
        </section>

    </main>

    <!-- 전체 한자표 모달 -->
    <div id="study-modal" class="fixed inset-0 bg-slate-900/50 backdrop-blur-xs z-50 hidden flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-2xl w-full max-h-[85vh] flex flex-col shadow-2xl overflow-hidden">
            <div class="p-5 border-b border-slate-200 flex items-center justify-between">
                <div>
                    <h3 class="font-bold text-lg text-slate-800">시험범위 전체 한자표</h3>
                    <p class="text-xs text-slate-500">검색하거나 카드를 눌러 암기 상태를 점검하세요.</p>
                </div>
                <button onclick="closeStudyListModal()" class="w-9 h-9 rounded-full bg-slate-100 hover:bg-slate-200 flex items-center justify-center text-slate-600 font-bold">
                    ✕
                </button>
            </div>
            <div class="p-4 border-b border-slate-100 bg-slate-50">
                <input type="text" id="search-input" oninput="filterHanjaList()" placeholder="한자, 뜻, 음으로 검색 (예: 하늘, 천, 龍)..." class="w-full px-4 py-2.5 rounded-xl border border-slate-300 focus:outline-none focus:border-indigo-500 text-sm">
            </div>
            <div id="study-list-grid" class="p-4 overflow-y-auto grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 gap-3">
                <!-- JS 렌더링 -->
            </div>
        </div>
    </div>

    <!-- 커스텀 알림 메시지 토스트 -->
    <div id="toast-msg" class="fixed bottom-6 left-1/2 -translate-x-1/2 bg-slate-900 text-white text-sm font-medium px-5 py-3 rounded-full shadow-lg opacity-0 pointer-events-none transition-opacity duration-300 z-50">
        메시지
    </div>

    <script>
        /**
         * 시험 범위 한자 데이터 (제공된 2장의 학습지 전체 수록, 중복 한자 통합 정리)
         * 형식: { hanja: '한자', meaning: '뜻(훈)', sound: '음' }
         */
        const RAW_HANJA_DATA = [
            // --- 첫 번째 페이지 ---
            { hanja: "天", meaning: "하늘", sound: "천" },
            { hanja: "干", meaning: "방패, 천간", sound: "간" },
            { hanja: "甲", meaning: "첫째천간, 갑옷", sound: "갑" },
            { hanja: "乙", meaning: "둘째천간, 새", sound: "을" },
            { hanja: "丙", meaning: "셋째천간, 남녘", sound: "병" },
            { hanja: "丁", meaning: "넷째천간, 고무래", sound: "정" },
            { hanja: "戊", meaning: "다섯째천간", sound: "무" },
            { hanja: "己", meaning: "여섯째천간, 몸", sound: "기" },
            { hanja: "庚", meaning: "일곱째천간", sound: "경" },
            { hanja: "辛", meaning: "여덟째천간, 맵다", sound: "신" },

            { hanja: "壬", meaning: "아홉째천간", sound: "임" },
            { hanja: "癸", meaning: "열째천간", sound: "계" },
            { hanja: "地", meaning: "땅, 처지", sound: "지" },
            { hanja: "支", meaning: "지탱하다, 지지", sound: "지" },
            { hanja: "子", meaning: "첫째지지, 아들, 쥐", sound: "자" },
            { hanja: "丑", meaning: "둘째지지, 소", sound: "축" },
            { hanja: "寅", meaning: "셋째지지, 범", sound: "인" },
            { hanja: "卯", meaning: "넷째지지, 토끼", sound: "묘" },
            { hanja: "辰", meaning: "다섯째지지, 용", sound: "진" },
            { hanja: "巳", meaning: "여섯째지지, 뱀", sound: "사" },

            { hanja: "午", meaning: "일곱째지지, 낮, 말", sound: "오" },
            { hanja: "未", meaning: "여덟째지지, 양", sound: "미" },
            { hanja: "申", meaning: "아홉째지지, 잔나비", sound: "신" },
            { hanja: "酉", meaning: "열째지지, 닭", sound: "유" },
            { hanja: "戌", meaning: "열한째지지, 개", sound: "술" },
            { hanja: "亥", meaning: "열둘째지지, 돼지", sound: "해" },
            { hanja: "前", meaning: "앞", sound: "전" },
            { hanja: "正", meaning: "바르다", sound: "정" },

            { hanja: "後", meaning: "뒤", sound: "후" },
            { hanja: "同", meaning: "같다", sound: "동" },
            { hanja: "回", meaning: "돌아오다", sound: "회" },
            { hanja: "名", meaning: "이름, 명예", sound: "명" },
            { hanja: "節", meaning: "마디, 절기", sound: "절" },

            { hanja: "元", meaning: "으뜸", sound: "원" },
            { hanja: "日", meaning: "해, 날", sound: "일" },
            { hanja: "上", meaning: "위", sound: "상" },
            { hanja: "端", meaning: "끝", sound: "단" },
            { hanja: "秋", meaning: "가을", sound: "추" },
            { hanja: "夕", meaning: "저녁", sound: "석" },
            { hanja: "歲", meaning: "해, 나이", sound: "세" },
            { hanja: "時", meaning: "때", sound: "시" },

            { hanja: "風", meaning: "바람", sound: "풍" },
            { hanja: "俗", meaning: "풍속", sound: "속" },
            { hanja: "拜", meaning: "절", sound: "배" },
            { hanja: "德", meaning: "덕", sound: "덕" },
            { hanja: "談", meaning: "말씀", sound: "담" },
            { hanja: "省", meaning: "살피다", sound: "성" },
            { hanja: "墓", meaning: "무덤", sound: "묘" },
            { hanja: "于", meaning: "어조사", sound: "우" },
            { hanja: "山", meaning: "산", sound: "산" },

            { hanja: "武", meaning: "무사", sound: "무" },
            { hanja: "陵", meaning: "언덕", sound: "릉" },
            { hanja: "二", meaning: "둘", sound: "이" },
            { hanja: "島", meaning: "섬", sound: "도" },
            { hanja: "在", meaning: "있다", sound: "재" },
            { hanja: "縣", meaning: "고을", sound: "현" },
            { hanja: "東", meaning: "동쪽", sound: "동" },
            { hanja: "海", meaning: "바다", sound: "해" },
            { hanja: "中", meaning: "가운데", sound: "중" },

            { hanja: "相", meaning: "서로", sound: "상" },
            { hanja: "去", meaning: "가다, 거리", sound: "거" },
            { hanja: "不", meaning: "아니다", sound: "불/부" },
            { hanja: "遠", meaning: "멀다", sound: "원" },
            { hanja: "淸", meaning: "맑다", sound: "청" },
            { hanja: "明", meaning: "밝다", sound: "명" },

            { hanja: "則", meaning: "법칙, 곧", sound: "칙/즉" },
            { hanja: "可", meaning: "옳다, 할 수 있다", sound: "가" },
            { hanja: "望", meaning: "바라다", sound: "망" },
            { hanja: "見", meaning: "보다", sound: "견" },
            { hanja: "吾", meaning: "나", sound: "오" },
            { hanja: "鼻", meaning: "코", sound: "비" },
            { hanja: "三", meaning: "셋", sound: "삼" },
            { hanja: "尺", meaning: "자", sound: "척" },
            { hanja: "坐", meaning: "앉다", sound: "좌" },
            { hanja: "井", meaning: "우물", sound: "정" },

            { hanja: "觀", meaning: "보다", sound: "관" },
            { hanja: "之", meaning: "어조사, 그것", sound: "지" },
            { hanja: "習", meaning: "익히다, 버릇", sound: "습" },
            { hanja: "至", meaning: "이르다", sound: "지" },
            { hanja: "八", meaning: "여덟", sound: "팔" },
            { hanja: "十", meaning: "열", sound: "십" },

            { hanja: "虎", meaning: "범", sound: "호" },
            { hanja: "人", meaning: "사람", sound: "인" },
            { hanja: "鳥", meaning: "까마귀", sound: "오" },
            { hanja: "飛", meaning: "날다", sound: "비" },

            { hanja: "梨", meaning: "배", sound: "이" },
            { hanja: "落", meaning: "떨어지다", sound: "락" },
            { hanja: "牛", meaning: "소", sound: "우" },
            { hanja: "耳", meaning: "귀", sound: "이" },
            { hanja: "讀", meaning: "읽다", sound: "독" },
            { hanja: "經", meaning: "글, 책", sound: "경" },
            { hanja: "目", meaning: "눈", sound: "목" },
            { hanja: "識", meaning: "알다", sound: "식" },

            { hanja: "愚", meaning: "어리석다", sound: "우" },
            { hanja: "公", meaning: "공평하다, 공", sound: "공" },
            { hanja: "移", meaning: "옮기다", sound: "이" },
            { hanja: "過", meaning: "지나다, 잘못, 지나치다", sound: "과" },
            { hanja: "猶", meaning: "오히려, 같다", sound: "유" },
            { hanja: "及", meaning: "미치다", sound: "급" },
            { hanja: "好", meaning: "좋다", sound: "호" },

            { hanja: "者", meaning: "사람", sound: "자" },
            { hanja: "如", meaning: "같다", sound: "여" },
            { hanja: "樂", meaning: "즐겁다, 음악, 좋아하다", sound: "락/악/요" },
            { hanja: "精", meaning: "자세하다", sound: "정" },
            { hanja: "神", meaning: "귀신, 혼", sound: "신" },
            { hanja: "一", meaning: "하나", sound: "일" },
            { hanja: "到", meaning: "이르다", sound: "도" },

            // --- 두 번째 페이지 ---
            { hanja: "何", meaning: "어찌, 무엇", sound: "하" },
            { hanja: "事", meaning: "일", sound: "사" },
            { hanja: "成", meaning: "이루다", sound: "성" },
            { hanja: "作", meaning: "짓다", sound: "작" },
            { hanja: "心", meaning: "마음", sound: "심" },
            { hanja: "初", meaning: "처음", sound: "초" },
            { hanja: "志", meaning: "뜻", sound: "지" },

            { hanja: "貫", meaning: "꿰다", sound: "관" },
            { hanja: "多", meaning: "많다", sound: "다" },
            { hanja: "益", meaning: "더하다", sound: "익" },
            { hanja: "善", meaning: "착하다, 좋다", sound: "선" },
            { hanja: "大", meaning: "크다", sound: "대" },
            { hanja: "器", meaning: "그릇", sound: "기" },
            { hanja: "晚", meaning: "늦다", sound: "만" },

            { hanja: "仁", meaning: "어질다", sound: "인" },
            { hanja: "無", meaning: "없다", sound: "무" },
            { hanja: "敵", meaning: "적", sound: "적" },
            { hanja: "欲", meaning: "하고자하다", sound: "욕" },
            { hanja: "勝", meaning: "이기다", sound: "승" },
            { hanja: "必", meaning: "반드시", sound: "필" },
            { hanja: "先", meaning: "먼저", sound: "선" },

            { hanja: "自", meaning: "스스로", sound: "자" },
            { hanja: "登", meaning: "오르다", sound: "등" },
            { hanja: "高", meaning: "높다", sound: "고" },
            { hanja: "知", meaning: "알다", sound: "지" },

            { hanja: "也", meaning: "어조사", sound: "야" },
            { hanja: "百", meaning: "일백", sound: "백" },
            { hanja: "千", meaning: "일천", sound: "천" },
            { hanja: "身", meaning: "몸", sound: "신" },

            { hanja: "克", meaning: "이기다", sound: "극" },
            { hanja: "復", meaning: "회복하다, 다시", sound: "복/부" },
            { hanja: "禮", meaning: "예도", sound: "례" },
            { hanja: "反", meaning: "돌이키다, 돌아오다", sound: "반" },
            { hanja: "求", meaning: "구하다", sound: "구" },
            { hanja: "諸", meaning: "모두, 어조사", sound: "제/저" },
            { hanja: "他", meaning: "다르다", sound: "타" },

            { hanja: "石", meaning: "돌", sound: "석" },
            { hanja: "足", meaning: "발, 만족하다", sound: "족" },
            { hanja: "富", meaning: "부유하다", sound: "부" },
            { hanja: "貴", meaning: "귀하다", sound: "귀" },
            { hanja: "亦", meaning: "또", sound: "역" },
            { hanja: "憂", meaning: "근심", sound: "우" },

            { hanja: "父", meaning: "아버지", sound: "부" },
            { hanja: "慈", meaning: "사랑하다", sound: "자" },
            { hanja: "孝", meaning: "효도", sound: "효" },
            { hanja: "兄", meaning: "형, 맏", sound: "형" },
            { hanja: "友", meaning: "벗", sound: "우" },
            { hanja: "弟", meaning: "아우", sound: "제" },
            { hanja: "恭", meaning: "공손하다", sound: "공" },
            { hanja: "出", meaning: "나가다", sound: "출" },

            { hanja: "告", meaning: "알리다, 아뢰다", sound: "고/곡" },
            { hanja: "面", meaning: "얼굴", sound: "면" },
            { hanja: "樹", meaning: "나무", sound: "수" },
            { hanja: "靜", meaning: "고요하다", sound: "정" },
            { hanja: "而", meaning: "말잇다", sound: "이" },

            { hanja: "止", meaning: "그치다", sound: "지" },
            { hanja: "養", meaning: "기르다", sound: "양" },
            { hanja: "親", meaning: "친하다, 어버이", sound: "친" },
            { hanja: "待", meaning: "기다리다", sound: "대" },
            { hanja: "易", meaning: "바꾸다, 쉽다", sound: "역/이" },

            { hanja: "思", meaning: "생각", sound: "사" },
            { hanja: "若", meaning: "같다", sound: "약" },
            { hanja: "水", meaning: "물", sound: "수" },
            { hanja: "陰", meaning: "그늘", sound: "음" },
            { hanja: "陽", meaning: "볕", sound: "양" },
            { hanja: "報", meaning: "갚다", sound: "보" },

            { hanja: "所", meaning: "바", sound: "소" },
            { hanja: "勿", meaning: "말다", sound: "물" },
            { hanja: "施", meaning: "베풀다", sound: "시" },
            { hanja: "於", meaning: "어조사", sound: "어" },
            { hanja: "愛", meaning: "사랑하다", sound: "애" },

            { hanja: "恒", meaning: "항상", sound: "항" },
            { hanja: "利", meaning: "이롭다", sound: "리" },
            { hanja: "義", meaning: "옳다", sound: "의" },

            { hanja: "危", meaning: "위태롭다", sound: "위" },
            { hanja: "授", meaning: "주다", sound: "수" },
            { hanja: "命", meaning: "목숨", sound: "명" },
            { hanja: "爲", meaning: "하다", sound: "위" },
            { hanja: "勇", meaning: "날래다", sound: "용" },

            { hanja: "潤", meaning: "윤택하다", sound: "윤" },
            { hanja: "屋", meaning: "집", sound: "옥" },
            { hanja: "得", meaning: "얻다", sound: "득" },

            { hanja: "難", meaning: "어렵다", sound: "난" },
            { hanja: "保", meaning: "지키다", sound: "보" }
        ];

        // 중복 한자 제거 및 고유 데이터셋 생성
        const HANJA_LIST = Array.from(
            new Map(RAW_HANJA_DATA.map(item => [item.hanja, item])).values()
        );

        // 고유 뜻 목록과 고유 음 목록 추출 (오답 보기 생성용)
        const UNIQUE_MEANINGS = Array.from(new Set(HANJA_LIST.map(item => item.meaning)));
        const UNIQUE_SOUNDS = Array.from(new Set(HANJA_LIST.map(item => item.sound)));

        // 앱 상태 변수
        let quizQueue = [];
        let currentIndex = 0;
        let correctCount = 0;
        let wrongCount = 0;
        let sessionWrongItems = [];
        let selectedMeaning = null;
        let selectedSound = null;
        let isAnswered = false;

        // 로컬 스토리지 오답 노트 관리
        const STORAGE_KEY = 'hanja_master_wrong_list_v1';

        function getSavedWrongHanjas() {
            try {
                const data = localStorage.getItem(STORAGE_KEY);
                return data ? JSON.parse(data) : [];
            } catch (e) {
                return [];
            }
        }

        function saveWrongHanja(hanjaChar) {
            const list = getSavedWrongHanjas();
            if (!list.includes(hanjaChar)) {
                list.push(hanjaChar);
                localStorage.setItem(STORAGE_KEY, JSON.stringify(list));
            }
            updateHomeBadges();
        }

        function removeWrongHanja(hanjaChar) {
            let list = getSavedWrongHanjas();
            list = list.filter(h => h !== hanjaChar);
            localStorage.setItem(STORAGE_KEY, JSON.stringify(list));
            updateHomeBadges();
        }

        // 초기화
        window.onload = function () {
            document.getElementById('total-count-badge').textContent = HANJA_LIST.length;
            document.getElementById('home-all-count').textContent = HANJA_LIST.length;
            updateHomeBadges();
            renderStudyList(HANJA_LIST);
        };

        function updateHomeBadges() {
            const wrongList = getSavedWrongHanjas();
            const badge = document.getElementById('wrong-count-badge');
            badge.textContent = `${wrongList.length}개 저장됨`;
        }

        function showToast(msg) {
            const toast = document.getElementById('toast-msg');
            toast.textContent = msg;
            toast.classList.remove('opacity-0');
            setTimeout(() => {
                toast.classList.add('opacity-0');
            }, 2200);
        }

        // 배열 셔플 함수 (Fisher-Yates)
        function shuffle(array) {
            const arr = [...array];
            for (let i = arr.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [arr[i], arr[j]] = [arr[j], arr[i]];
            }
            return arr;
        }

        // 화면 전환
        function switchScreen(screenId) {
            ['home-screen', 'quiz-screen', 'result-screen'].forEach(id => {
                document.getElementById(id).classList.add('hidden');
            });
            document.getElementById(screenId).classList.remove('hidden');
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function goHome() {
            updateHomeBadges();
            switchScreen('home-screen');
        }

        // 퀴즈 시작
        function startQuiz(count) {
            const shuffled = shuffle(HANJA_LIST);
            if (count === 'ALL') {
                quizQueue = shuffled;
            } else {
                quizQueue = shuffled.slice(0, Math.min(count, shuffled.length));
            }
            initQuizSession();
        }

        function startWrongQuiz() {
            const wrongChars = getSavedWrongHanjas();
            if (wrongChars.length === 0) {
                showToast('저장된 오답 한자가 없습니다! 테스트를 먼저 진행해 보세요.');
                return;
            }
            const wrongItems = HANJA_LIST.filter(item => wrongChars.includes(item.hanja));
            quizQueue = shuffle(wrongItems);
            initQuizSession();
        }

        function retrySessionWrong() {
            if (sessionWrongItems.length === 0) return;
            quizQueue = shuffle(sessionWrongItems);
            initQuizSession();
        }

        function initQuizSession() {
            currentIndex = 0;
            correctCount = 0;
            wrongCount = 0;
            sessionWrongItems = [];
            switchScreen('quiz-screen');
            renderQuestion();
        }

        // 오답 후보 3개 뽑기 (정답과 겹치지 않게)
        function getDistractors(correctValue, pool, count = 3) {
            const candidates = pool.filter(v => v !== correctValue);
            return shuffle(candidates).slice(0, count);
        }

        // 현재 문제 렌더링
        function renderQuestion() {
            isAnswered = false;
            selectedMeaning = null;
            selectedSound = null;

            const currentItem = quizQueue[currentIndex];
            const total = quizQueue.length;

            // 진행도 업데이트
            document.getElementById('progress-text').textContent = `${currentIndex + 1} / ${total}`;
            document.getElementById('progress-bar').style.width = `${((currentIndex + 1) / total) * 100}%`;
            document.getElementById('score-correct').textContent = correctCount;
            document.getElementById('score-wrong').textContent = wrongCount;

            // 한자 및 미리보기 초기화
            const hanjaEl = document.getElementById('target-hanja');
            hanjaEl.textContent = currentItem.hanja;
            hanjaEl.classList.remove('animate-pop');
            void hanjaEl.offsetWidth; // reflow
            hanjaEl.classList.add('animate-pop');

            const previewMeaning = document.getElementById('preview-meaning');
            const previewSound = document.getElementById('preview-sound');
            previewMeaning.textContent = '뜻 선택';
            previewMeaning.className = 'font-bold text-base sm:text-lg text-slate-400';
            previewSound.textContent = '음 선택';
            previewSound.className = 'font-bold text-base sm:text-lg text-slate-400';

            document.getElementById('meaning-status').textContent = '1개를 고르세요';
            document.getElementById('sound-status').textContent = '1개를 고르세요';
            document.getElementById('feedback-area').classList.add('hidden');

            // 후보 4개 생성 (정답 1 + 오답 3)
            const meaningChoices = shuffle([
                currentItem.meaning,
                ...getDistractors(currentItem.meaning, UNIQUE_MEANINGS, 3)
            ]);

            const soundChoices = shuffle([
                currentItem.sound,
                ...getDistractors(currentItem.sound, UNIQUE_SOUNDS, 3)
            ]);

            // 뜻 버튼 렌더링
            const meaningContainer = document.getElementById('meaning-options');
            meaningContainer.innerHTML = '';
            meaningChoices.forEach(m => {
                const btn = document.createElement('button');
                btn.type = 'button';
                btn.dataset.value = m;
                btn.textContent = m;
                btn.className = 'btn-option w-full py-3 px-4 rounded-xl border-2 border-slate-200 bg-slate-50 hover:bg-indigo-50 hover:border-indigo-300 text-slate-700 font-semibold text-sm sm:text-base text-center';
                btn.onclick = () => selectMeaning(m);
                meaningContainer.appendChild(btn);
            });

            // 음 버튼 렌더링
            const soundContainer = document.getElementById('sound-options');
            soundContainer.innerHTML = '';
            soundChoices.forEach(s => {
                const btn = document.createElement('button');
                btn.type = 'button';
                btn.dataset.value = s;
                btn.textContent = s;
                btn.className = 'btn-option w-full py-3.5 px-3 rounded-xl border-2 border-slate-200 bg-slate-50 hover:bg-violet-50 hover:border-violet-300 text-slate-700 font-bold text-base sm:text-lg text-center';
                btn.onclick = () => selectSound(s);
                soundContainer.appendChild(btn);
            });
        }

        // 뜻 선택 핸들러
        function selectMeaning(val) {
            if (isAnswered) return;
            selectedMeaning = val;

            const preview = document.getElementById('preview-meaning');
            preview.textContent = val;
            preview.className = 'font-bold text-base sm:text-lg text-indigo-600';
            document.getElementById('meaning-status').textContent = '선택됨';

            // 버튼 스타일 업데이트
            document.querySelectorAll('#meaning-options button').forEach(btn => {
                if (btn.dataset.value === val) {
                    btn.className = 'btn-option w-full py-3 px-4 rounded-xl border-2 border-indigo-600 bg-indigo-600 text-white font-bold text-sm sm:text-base text-center shadow-sm';
                } else {
                    btn.className = 'btn-option w-full py-3 px-4 rounded-xl border-2 border-slate-200 bg-slate-50 hover:bg-indigo-50 text-slate-700 font-semibold text-sm sm:text-base text-center';
                }
            });

            checkIfBothSelected();
        }

        // 음 선택 핸들러
        function selectSound(val) {
            if (isAnswered) return;
            selectedSound = val;

            const preview = document.getElementById('preview-sound');
            preview.textContent = val;
            preview.className = 'font-bold text-base sm:text-lg text-violet-600';
            document.getElementById('sound-status').textContent = '선택됨';

            // 버튼 스타일 업데이트
            document.querySelectorAll('#sound-options button').forEach(btn => {
                if (btn.dataset.value === val) {
                    btn.className = 'btn-option w-full py-3.5 px-3 rounded-xl border-2 border-violet-600 bg-violet-600 text-white font-bold text-base sm:text-lg text-center shadow-sm';
                } else {
                    btn.className = 'btn-option w-full py-3.5 px-3 rounded-xl border-2 border-slate-200 bg-slate-50 hover:bg-violet-50 text-slate-700 font-bold text-base sm:text-lg text-center';
                }
            });

            checkIfBothSelected();
        }

        // 뜻과 음 둘 다 골랐을 때 자동 채점
        function checkIfBothSelected() {
            if (selectedMeaning !== null && selectedSound !== null) {
                evaluateAnswer();
            }
        }

        function evaluateAnswer() {
            isAnswered = true;
            const currentItem = quizQueue[currentIndex];
            const isMeaningCorrect = (selectedMeaning === currentItem.meaning);
            const isSoundCorrect = (selectedSound === currentItem.sound);
            const isAllCorrect = isMeaningCorrect && isSoundCorrect;

            // 버튼 색상 정답/오답 표시
            document.querySelectorAll('#meaning-options button').forEach(btn => {
                const v = btn.dataset.value;
                if (v === currentItem.meaning) {
                    btn.className = 'w-full py-3 px-4 rounded-xl border-2 border-emerald-600 bg-emerald-600 text-white font-bold text-sm sm:text-base text-center';
                } else if (v === selectedMeaning && !isMeaningCorrect) {
                    btn.className = 'w-full py-3 px-4 rounded-xl border-2 border-rose-500 bg-rose-500 text-white font-bold text-sm sm:text-base text-center';
                } else {
                    btn.className = 'w-full py-3 px-4 rounded-xl border-2 border-slate-100 bg-slate-50 text-slate-400 font-medium text-sm sm:text-base text-center opacity-60';
                }
            });

            document.querySelectorAll('#sound-options button').forEach(btn => {
                const v = btn.dataset.value;
                if (v === currentItem.sound) {
                    btn.className = 'w-full py-3.5 px-3 rounded-xl border-2 border-emerald-600 bg-emerald-600 text-white font-bold text-base sm:text-lg text-center';
                } else if (v === selectedSound && !isSoundCorrect) {
                    btn.className = 'w-full py-3.5 px-3 rounded-xl border-2 border-rose-500 bg-rose-500 text-white font-bold text-base sm:text-lg text-center';
                } else {
                    btn.className = 'w-full py-3.5 px-3 rounded-xl border-2 border-slate-100 bg-slate-50 text-slate-400 font-medium text-base sm:text-lg text-center opacity-60';
                }
            });

            const feedbackArea = document.getElementById('feedback-area');
            const feedbackTitle = document.getElementById('feedback-title');
            const feedbackDesc = document.getElementById('feedback-desc');
            const nextBtn = document.getElementById('next-btn');

            feedbackArea.classList.remove('hidden', 'bg-emerald-50', 'border-emerald-200', 'text-emerald-800', 'bg-rose-50', 'border-rose-200', 'text-rose-800');

            if (isAllCorrect) {
                correctCount++;
                removeWrongHanja(currentItem.hanja); // 맞히면 오답노트에서 제거
                feedbackArea.classList.add('bg-emerald-50', 'border-emerald-200', 'text-emerald-900');
                feedbackTitle.textContent = '정답입니다! 완벽해요 🎉';
                feedbackDesc.innerHTML = `<strong class="hanja-font text-lg">${currentItem.hanja}</strong> : <strong>${currentItem.meaning} ${currentItem.sound}</strong>`;
            } else {
                wrongCount++;
                sessionWrongItems.push(currentItem);
                saveWrongHanja(currentItem.hanja); // 틀리면 오답노트에 저장
                const card = document.getElementById('question-card');
                card.classList.remove('animate-shake');
                void card.offsetWidth;
                card.classList.add('animate-shake');

                feedbackArea.classList.add('bg-rose-50', 'border-rose-200', 'text-rose-900');
                feedbackTitle.textContent = '아쉬워요! 다시 확인해 보세요';
                feedbackDesc.innerHTML = `정답은 <strong class="hanja-font text-lg">${currentItem.hanja}</strong> : <strong class="underline">${currentItem.meaning} ${currentItem.sound}</strong> 입니다.`;
            }

            document.getElementById('score-correct').textContent = correctCount;
            document.getElementById('score-wrong').textContent = wrongCount;

            nextBtn.textContent = (currentIndex === quizQueue.length - 1) ? '결과 확인하기' : '다음 문제로 →';
        }

        function nextQuestion() {
            if (currentIndex < quizQueue.length - 1) {
                currentIndex++;
                renderQuestion();
            } else {
                showResults();
            }
        }

        // 키보드 단축키 (Enter / Space로 다음 문제 넘어가기)
        document.addEventListener('keydown', (e) => {
            if (isAnswered && (e.key === 'Enter' || e.key === ' ')) {
                e.preventDefault();
                nextQuestion();
            }
        });

        // 결과 화면 표시
        function showResults() {
            switchScreen('result-screen');
            const total = quizQueue.length;
            const rate = Math.round((correctCount / total) * 100);

            document.getElementById('res-total').textContent = `${total}문제`;
            document.getElementById('res-correct').textContent = `${correctCount}개`;
            document.getElementById('res-rate').textContent = `${rate}%`;

            const retryBtn = document.getElementById('retry-wrong-session-btn');
            const wrongContainer = document.getElementById('session-wrong-list-container');
            const wrongListEl = document.getElementById('session-wrong-list');

            if (sessionWrongItems.length > 0) {
                retryBtn.classList.remove('hidden');
                wrongContainer.classList.remove('hidden');
                wrongListEl.innerHTML = '';

                sessionWrongItems.forEach(item => {
                    const div = document.createElement('div');
                    div.className = 'flex items-center justify-between p-3.5 rounded-2xl bg-rose-50/70 border border-rose-100';
                    div.innerHTML = `
                        <span class="hanja-font text-3xl font-bold text-slate-800 pl-2">${item.hanja}</span>
                        <div class="text-right pr-2">
                            <div class="font-bold text-rose-700">${item.meaning} <span class="text-slate-900">${item.sound}</span></div>
                            <div class="text-xs text-slate-400">오답 노트에 자동 저장됨</div>
                        </div>
                    `;
                    wrongListEl.appendChild(div);
                });
            } else {
                retryBtn.classList.add('hidden');
                wrongContainer.classList.add('hidden');
            }
        }

        // 전체 한자표 모달 제어
        function openStudyListModal() {
            document.getElementById('search-input').value = '';
            renderStudyList(HANJA_LIST);
            document.getElementById('study-modal').classList.remove('hidden');
        }

        function closeStudyListModal() {
            document.getElementById('study-modal').classList.add('hidden');
        }

        function filterHanjaList() {
            const q = document.getElementById('search-input').value.trim().toLowerCase();
            if (!q) {
                renderStudyList(HANJA_LIST);
                return;
            }
            const filtered = HANJA_LIST.filter(item =>
                item.hanja.includes(q) ||
                item.meaning.toLowerCase().includes(q) ||
                item.sound.toLowerCase().includes(q)
            );
            renderStudyList(filtered);
        }

        function renderStudyList(items) {
            const grid = document.getElementById('study-list-grid');
            grid.innerHTML = '';
            const wrongSet = new Set(getSavedWrongHanjas());

            items.forEach(item => {
                const isWrong = wrongSet.has(item.hanja);
                const card = document.createElement('div');
                card.className = `p-3.5 rounded-2xl border text-center flex flex-col items-center justify-center transition ${
                    isWrong ? 'bg-rose-50/60 border-rose-200' : 'bg-white border-slate-200 hover:border-indigo-300'
                }`;
                card.innerHTML = `
                    <div class="hanja-font text-3xl font-bold text-slate-800 mb-1.5">${item.hanja}</div>
                    <div class="text-xs font-semibold text-slate-600">${item.meaning} <span class="text-indigo-600 font-bold">${item.sound}</span></div>
                `;
                grid.appendChild(card);
            });
        }
    </script>
</body>
</html>
```
