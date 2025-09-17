<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DEIB 리더십 진단 도구 (전문가 조언 포함)</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@400;500;700&display=swap">
    <style>
        body {
            font-family: 'Noto Sans KR', sans-serif;
        }
        .gradient-bg {
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
        }
        .card {
            background-color: white;
            border-radius: 1.5rem;
            box-shadow: 0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1);
            transition: all 0.3s ease;
        }
        .btn-primary {
            background-color: #4A90E2;
            color: white;
            font-weight: 700;
            padding: 0.75rem 1.5rem;
            border-radius: 0.75rem;
            transition: all 0.3s ease;
        }
        .btn-primary:hover {
            background-color: #357ABD;
            transform: translateY(-2px);
            box-shadow: 0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);
        }
        .btn-secondary {
            background-color: #F3F4F6;
            color: #1F2937;
            font-weight: 700;
            padding: 0.75rem 1.5rem;
            border-radius: 0.75rem;
            transition: all 0.3s ease;
        }
        .btn-secondary:hover {
            background-color: #E5E7EB;
        }
        .progress-bar-bg {
            background-color: #e0e0e0;
            border-radius: 9999px;
            overflow: hidden;
        }
        .progress-bar-fill {
            background-color: #4A90E2;
            transition: width 0.5s ease-in-out;
        }
        .option-btn {
            border: 2px solid #D1D5DB;
            border-radius: 0.75rem;
            padding: 0.75rem;
            cursor: pointer;
            transition: all 0.2s ease;
            text-align: center;
        }
        .option-btn:hover {
            background-color: #EBF4FF;
            border-color: #4A90E2;
        }
        .option-btn.selected {
            background-color: #4A90E2;
            color: white;
            border-color: #4A90E2;
            font-weight: 700;
        }
    </style>
</head>
<body class="gradient-bg min-h-screen flex items-center justify-center p-4">
    <div id="app" class="w-full max-w-2xl mx-auto">

        <!-- 화면들은 이전과 동일 -->
        <div id="start-screen" class="card p-8 md:p-12 text-center">
            <div class="mb-6"><svg class="w-20 h-20 mx-auto text-blue-500" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z"></path></svg></div>
            <h1 class="text-3xl md:text-4xl font-bold text-gray-800 mb-4">DEIB 리더십 진단</h1>
            <p class="text-gray-600 mb-8 max-w-md mx-auto">본 진단은 이승연(2024)의 'DEI 관점에서의 일터문화지능 척도' 연구를 기반으로, 당신의 리더십을 다양성, 형평성, 포용성, 소속감(DEIB) 관점에서 점검합니다.</p>
            <button id="start-btn" class="btn-primary text-lg">진단 시작하기</button>
            <p class="text-xs text-gray-400 mt-8">※ 본 도구는 학술 연구의 척도를 참고하여 제작된 간이 진단 도구이며, 실제 연구의 측정 도구와는 다를 수 있습니다.</p>
        </div>

        <div id="assessment-screen" class="card p-8 md:p-12 hidden">
            <div class="mb-8">
                <div class="flex justify-between items-center mb-2"><span id="question-category" class="text-sm font-bold text-blue-600 bg-blue-100 px-3 py-1 rounded-full"></span><span class="text-sm text-gray-500 font-medium"><span id="current-question-number"></span> / <span id="total-questions"></span></span></div>
                <div class="progress-bar-bg h-2.5"><div id="progress-bar" class="progress-bar-fill h-2.5" style="width: 0%"></div></div>
            </div>
            <h2 id="question-text" class="text-2xl font-bold text-gray-800 mb-8 text-center min-h-[6rem] flex items-center justify-center"></h2>
            <div id="options-container" class="grid grid-cols-1 md:grid-cols-5 gap-3"></div>
        </div>

        <div id="result-screen" class="card p-8 md:p-12 hidden">
            <h1 class="text-3xl md:text-4xl font-bold text-gray-800 text-center mb-2">진단 결과</h1>
            <p id="result-title" class="text-xl font-bold text-blue-600 text-center mb-8"></p>
            <div class="mb-8 max-w-md mx-auto"><canvas id="result-chart"></canvas></div>
            <div id="result-details" class="space-y-6"></div>
            <div class="text-center mt-10">
                <button id="view-debrief-btn" class="btn-primary">전문가 조언 보기</button>
            </div>
        </div>
        
        <!-- 전문가 조언 화면 (새로 추가) -->
        <div id="debrief-screen" class="card p-8 md:p-12 hidden">
            <h1 class="text-3xl md:text-4xl font-bold text-gray-800 text-center mb-6">전문가 디브리핑</h1>
            <div class="flex items-center justify-center gap-4 mb-8 bg-slate-50 p-4 rounded-xl">
                <img src="https://placehold.co/80x80/EBF4FF/4A90E2?text=DEIB&font=sans" class="rounded-full" alt="DEIB Expert">
                <div>
                    <h2 class="font-bold text-lg text-gray-800">김민준 컨설턴트</h2>
                    <p class="text-sm text-gray-600">DEIB 전략 전문가</p>
                </div>
            </div>
            <div id="debrief-content" class="space-y-8">
                <!-- 전문가 조언 내용이 동적으로 추가됩니다. -->
            </div>
            <div class="flex justify-center items-center gap-4 mt-10">
                <button id="back-to-result-btn" class="btn-secondary">결과로 돌아가기</button>
                <button id="restart-btn" class="btn-primary">다시 진단하기</button>
            </div>
        </div>

    </div>

    <script>
        const app = {
            // questions, options, scores 등 기존 데이터는 동일
            questions: [
                { category: '다양성', text: '나는 팀원의 다양한 배경(성별, 연령, 문화 등)이 우리 팀의 강점이라고 생각한다.' },
                { category: '다양성', text: '나는 나와 다른 의견이나 관점을 가진 팀원의 이야기를 의도적으로 경청한다.' },
                { category: '다양성', text: '나는 팀원을 평가하거나 업무를 분배할 때, 개인에 대한 선입견이나 편견을 경계한다.' },
                { category: '다양성', text: '나는 팀 내에 다양한 목소리가 나올 수 있는 환경을 적극적으로 만든다.' },
                { category: '다양성', text: '나는 새로운 아이디어나 접근 방식에 대해 개방적인 태도를 유지한다.' },
                { category: '형평성', text: '나는 모든 팀원에게 성장과 발전의 기회를 공정하게 제공하려고 노력한다.' },
                { category: '형평성', text: '나는 업무 성과에 대한 보상이나 인정을 할 때, 명확하고 일관된 기준을 적용한다.' },
                { category: '형평성', text: '나는 팀원 개개인의 필요와 상황을 고려하여 지원 방식을 조절할 필요가 있다고 생각한다.' },
                { category: '형평성', text: '나는 의사결정 과정에서 특정인에게만 정보가 집중되지 않도록 투명하게 공유한다.' },
                { category: '형평성', text: '나는 팀 내의 보이지 않는 장벽이나 불리한 규칙이 있다면 이를 찾아 개선하려고 한다.' },
                { category: '포용성', text: '나는 모든 팀원이 회의나 중요한 논의에서 자유롭게 자신의 의견을 말할 수 있다고 생각한다.' },
                { category: '포용성', text: '나는 팀의 목표를 설정하거나 중요한 결정을 내릴 때, 다양한 팀원의 의견을 구하고 반영한다.' },
                { category: '포용성', text: '나는 팀원의 기여가 아무리 작더라도 그 가치를 인정하고 공개적으로 칭찬한다.' },
                { category: '포용성', text: '나는 팀 내에서 누군가 소외감을 느끼지 않도록 세심하게 살핀다.' },
                { category: '포용성', text: '나는 팀원이 자신의 업무에 주도성을 갖고 기여할 수 있도록 권한을 위임한다.' },
                { category: '소속감', text: '나는 팀원들이 업무 공간에서 긴장하거나 불안해하지 않고, 본연의 모습으로 일할 수 있다고 믿는다.' },
                { category: '소속감', text: '나는 팀원이 실수를 했을 때, 비난하기보다는 배움의 기회로 삼을 수 있도록 돕는다.' },
                { category: '소속감', text: '나는 팀원들 사이의 긍정적이고 신뢰 기반의 관계 형성을 장려한다.' },
                { category: '소속감', text: '나는 우리 팀의 성공을 함께 축하하며, 팀의 일원이라는 것에 자부심을 느끼도록 격려한다.' },
                { category: '소속감', text: '나는 각 팀원이 조직의 비전과 자신의 업무가 어떻게 연결되는지 이해하도록 돕는다.' },
            ],
            options: [
                { text: '전혀 그렇지 않다', value: 1 },
                { text: '그렇지 않다', value: 2 },
                { text: '보통이다', value: 3 },
                { text: '그렇다', value: 4 },
                { text: '매우 그렇다', value: 5 }
            ],
            currentQuestionIndex: 0,
            scores: { '다양성': 0, '형평성': 0, '포용성': 0, '소속감': 0, },
            finalScores: {},
            resultTexts: { /* 기존과 동일 */ 
                titles: { high: "포용의 잠재력을 지닌 리더", mid: "성장하는 DEIB 파트너", low: "인식의 씨앗을 품은 리더" },
                details: {
                    '다양성': { high: '팀의 다채로움을 가치있게 여기며, 다양한 관점을 수용하는 능력이 뛰어납니다. 이를 통해 혁신적인 아이디어를 발굴하고 있습니다.', mid: '다양성의 중요성을 이해하고 있으나, 때로는 익숙한 방식을 선호할 수 있습니다. 의도적으로 새로운 관점을 찾아보세요.', low: '다양한 배경을 가진 팀원들을 이해하고 존중하는 부분에서 성장의 여지가 있습니다. 각자의 고유함을 인정하는 것에서 시작해보세요.' },
                    '형평성': { high: '공정한 기회 제공과 투명한 프로세스를 통해 팀원들에게 깊은 신뢰를 주고 있습니다. 이는 조직의 안정성에 크게 기여합니다.', mid: '공정성을 추구하지만, 무의식적인 편향이 개입될 수 있습니다. 중요한 결정 전 자신의 기준을 다시 한번 점검하는 습관을 들여보세요.', low: '모든 팀원에게 공평한 기회가 주어지고 있는지 점검이 필요합니다. 자원과 기회 배분 과정을 투명하게 만들어보세요.' },
                    '포용성': { high: '모든 팀원이 의사결정 과정에 참여하고 있다는 느낌을 받도록 하는 탁월한 리더입니다. 팀의 시너지를 극대화하고 있습니다.', mid: '팀원들의 의견을 듣고자 노력하지만, 일부 목소리가 더 크게 반영될 수 있습니다. 조용한 팀원에게 발언 기회를 주는 건 어떨까요?', low: '팀원들이 자유롭게 의견을 내는 데 어려움을 느낄 수 있습니다. 반대 의견도 환영한다는 신호를 명확히 보내주세요.' },
                    '소속감': { high: '팀원들이 심리적 안정감을 느끼며, 조직의 일원으로서 강한 유대감을 갖도록 이끌고 있습니다. 이는 높은 몰입도의 기반이 됩니다.', mid: '팀원들이 편안함을 느끼지만, 더 깊은 유대감과 자부심을 형성할 기회가 있습니다. 팀의 작은 성공을 함께 축하하는 문화를 만들어보세요.', low: '팀원들이 조직에 깊이 연결되어 있다는 느낌을 받기 어려울 수 있습니다. 실수에 대한 관용과 개인적인 관심 표현을 늘려보세요.' }
                }
            },

            // 전문가 조언 데이터 (새로 추가)
            debriefTexts: {
                '다양성': {
                    high: "현재 팀의 다양성을 훌륭하게 활용하고 계십니다. 여기서 한 단계 더 나아가, 다음 분기에는 '역멘토링'을 도입해 보세요. 주니어 팀원이 시니어에게 최신 트렌드나 새로운 기술을 공유하며 세대 간 이해를 높이고 혁신을 만들 수 있습니다.",
                    mid: "다양성의 가치를 이해하고 계시지만, 이를 팀의 성과로 연결하는 데에는 더 노력이 필요합니다. 매주 팀 회의 시, 의도적으로 자신과 배경이 가장 다른 팀원에게 먼저 의견을 물어보는 작은 습관을 들여보세요.",
                    low: "다양성 리더십의 첫걸음은 '관심'입니다. 이번 달엔 팀원들과 함께 다른 문화나 관점을 다룬 책/영화를 보고 토론하는 시간을 가져보세요. '다름'을 자연스럽게 알아가는 경험이 중요합니다."
                },
                '형평성': {
                    high: "리더님의 공정한 시스템 운영은 팀의 큰 자산입니다. 이제는 '결과의 형평성'에 주목해 보세요. 팀 성과 데이터를 분석하여 특정 그룹이 지속적으로 낮은 평가를 받고 있지는 않은지 확인하고, 구조적 개선을 이끌어낼 수 있습니다.",
                    mid: "공정성을 지향하시지만, 때로 보이지 않는 편향이 작용할 수 있습니다. 중요한 업무 배분 전 '편향 점검 리스트'를 만들어 스스로 질문해보세요. '이 결정이 특정인에게 유리/불리하지 않은가?'",
                    low: "형평성은 '투명성'에서 시작됩니다. 먼저 팀 내 정보 접근 기회가 모두에게 동등한지 점검해 보세요. 주요 정보를 팀 전체가 접근할 수 있는 공유 채널을 활성화하는 것이 좋은 출발입니다."
                },
                '포용성': {
                    high: "모든 팀원이 존중받는 환경을 만드는 탁월한 리더입니다. 이제 '적극적 경청'을 넘어 '적극적 지지'로 나아가 보세요. 소수 의견이 나왔을 때, '좋은 지적이네요, 더 들어볼까요?'라며 공개적으로 힘을 실어주세요.",
                    mid: "회의를 주재할 때, 발언이 없는 팀원을 지목하여 'OO님의 생각은 어떠신가요?'라고 직접 물어보세요. 모든 팀원이 논의에 기여하고 있다는 느낌을 갖게 하는 것이 포용의 핵심입니다.",
                    low: "팀원들이 자유롭게 의견을 내는 데 어려움을 느낄 수 있습니다. 먼저 리더 본인의 취약한 점이나 실수 경험을 공유하며 '실수해도 괜찮다'는 심리적 안전감을 만들어주는 것부터 시작해보세요."
                },
                '소속감': {
                    high: "팀원들이 강한 유대감을 느끼고 있습니다. 이 에너지를 '공동의 목표' 달성으로 연결시켜보세요. 팀의 성공 스토리를 만들어 외부에도 공유하며, 팀원들의 자부심을 고취시키는 것이 중요합니다.",
                    mid: "업무 이야기 외에, 팀원들의 개인적인 관심사나 기념일을 기억하고 축하해주세요. '일'을 넘어 '사람'으로서 연결되어 있다는 느낌이 소속감을 강화합니다.",
                    low: "소속감은 '인정'에서 자라납니다. 이번 주, 팀원 한 명 한 명의 작은 기여를 찾아 구체적으로 칭찬하는 메모를 전달해보세요. '나의 노력을 리더가 알고 있구나'라는 믿음을 주는 것이 중요합니다."
                }
            },

            elements: {
                startScreen: document.getElementById('start-screen'),
                assessmentScreen: document.getElementById('assessment-screen'),
                resultScreen: document.getElementById('result-screen'),
                debriefScreen: document.getElementById('debrief-screen'), // 추가
                startBtn: document.getElementById('start-btn'),
                restartBtn: document.getElementById('restart-btn'),
                viewDebriefBtn: document.getElementById('view-debrief-btn'), // 추가
                backToResultBtn: document.getElementById('back-to-result-btn'), // 추가
                questionCategory: document.getElementById('question-category'),
                currentQuestionNumber: document.getElementById('current-question-number'),
                totalQuestions: document.getElementById('total-questions'),
                progressBar: document.getElementById('progress-bar'),
                questionText: document.getElementById('question-text'),
                optionsContainer: document.getElementById('options-container'),
                resultTitle: document.getElementById('result-title'),
                resultChart: document.getElementById('result-chart'),
                resultDetails: document.getElementById('result-details'),
                debriefContent: document.getElementById('debrief-content'), // 추가
            },

            init() {
                this.elements.startBtn.addEventListener('click', () => this.startAssessment());
                this.elements.restartBtn.addEventListener('click', () => this.restartAssessment());
                this.elements.viewDebriefBtn.addEventListener('click', () => this.showDebrief()); // 추가
                this.elements.backToResultBtn.addEventListener('click', () => this.backToResult()); // 추가
                this.elements.totalQuestions.textContent = this.questions.length;
                this.renderOptions();
            },

            startAssessment() {
                // ... 기존과 동일
                this.currentQuestionIndex = 0;
                this.scores = { '다양성': 0, '형평성': 0, '포용성': 0, '소속감': 0 };
                this.elements.startScreen.classList.add('hidden');
                this.elements.resultScreen.classList.add('hidden');
                this.elements.debriefScreen.classList.add('hidden');
                this.elements.assessmentScreen.classList.remove('hidden');
                this.renderQuestion();
            },

            showResults() {
                this.elements.assessmentScreen.classList.add('hidden');
                this.elements.resultScreen.classList.remove('hidden');

                let totalScore = 0;
                const categories = Object.keys(this.scores);
                const questionsPerCategory = this.questions.length / categories.length;

                categories.forEach(category => {
                    const averageScore = this.scores[category] / questionsPerCategory;
                    this.finalScores[category] = parseFloat(averageScore.toFixed(2));
                    totalScore += averageScore;
                });
                
                const overallAverage = totalScore / categories.length;

                if (overallAverage >= 4.0) { this.elements.resultTitle.textContent = this.resultTexts.titles.high; } 
                else if (overallAverage >= 2.5) { this.elements.resultTitle.textContent = this.resultTexts.titles.mid; } 
                else { this.elements.resultTitle.textContent = this.resultTexts.titles.low; }

                this.renderResultDetails(this.finalScores);
                this.renderChart(this.finalScores);
            },

            // 전문가 조언 화면을 보여주는 함수 (새로 추가)
            showDebrief() {
                this.elements.resultScreen.classList.add('hidden');
                this.elements.debriefScreen.classList.remove('hidden');
                this.renderDebrief(this.finalScores);
            },
            
            // 결과 화면으로 돌아가는 함수 (새로 추가)
            backToResult() {
                this.elements.debriefScreen.classList.add('hidden');
                this.elements.resultScreen.classList.remove('hidden');
            },
            
            // 전문가 조언 내용을 렌더링하는 함수 (새로 추가)
            renderDebrief(scores) {
                this.elements.debriefContent.innerHTML = '';
                Object.keys(scores).forEach(category => {
                    const score = scores[category];
                    let level = 'mid';
                    if (score >= 4.0) level = 'high';
                    else if (score < 2.5) level = 'low';

                    const adviceText = this.debriefTexts[category][level];

                    const debriefElement = document.createElement('div');
                    debriefElement.innerHTML = `
                        <div class="border-l-4 border-blue-500 pl-4">
                            <h3 class="text-xl font-bold text-gray-800">${category} 역량 향상 방안</h3>
                            <p class="text-gray-600 mt-2 text-base">${adviceText}</p>
                        </div>
                    `;
                    this.elements.debriefContent.appendChild(debriefElement);
                });
            },

            restartAssessment() {
                // ... 기존과 동일
                this.elements.resultScreen.classList.add('hidden');
                this.elements.debriefScreen.classList.add('hidden');
                this.elements.startScreen.classList.remove('hidden');
            },

            // 기존 함수들은 대부분 그대로 유지
            renderQuestion() {
                if (this.currentQuestionIndex >= this.questions.length) { this.showResults(); return; }
                const question = this.questions[this.currentQuestionIndex];
                this.elements.questionCategory.textContent = question.category;
                this.elements.questionText.textContent = question.text;
                this.elements.currentQuestionNumber.textContent = this.currentQuestionIndex + 1;
                const progress = ((this.currentQuestionIndex + 1) / this.questions.length) * 100;
                this.elements.progressBar.style.width = `${progress}%`;
            },
            renderOptions() {
                this.elements.optionsContainer.innerHTML = '';
                this.options.forEach(option => {
                    const button = document.createElement('button');
                    button.className = 'option-btn';
                    button.textContent = option.text;
                    button.dataset.value = option.value;
                    button.addEventListener('click', (e) => this.selectOption(e));
                    this.elements.optionsContainer.appendChild(button);
                });
            },
            selectOption(e) {
                const selectedValue = parseInt(e.target.dataset.value);
                const currentCategory = this.questions[this.currentQuestionIndex].category;
                this.scores[currentCategory] += selectedValue;
                const buttons = this.elements.optionsContainer.querySelectorAll('.option-btn');
                buttons.forEach(btn => btn.classList.remove('selected'));
                e.target.classList.add('selected');
                setTimeout(() => {
                    this.currentQuestionIndex++;
                    this.renderQuestion();
                    buttons.forEach(btn => btn.classList.remove('selected'));
                }, 300);
            },
            renderResultDetails(scores) {
                this.elements.resultDetails.innerHTML = '';
                Object.keys(scores).forEach(category => {
                    const score = scores[category];
                    let level = 'mid';
                    if (score >= 4.0) level = 'high';
                    else if (score < 2.5) level = 'low';
                    const detailText = this.resultTexts.details[category][level];
                    const detailElement = document.createElement('div');
                    detailElement.className = 'p-4 border rounded-xl bg-white';
                    detailElement.innerHTML = `<div class="flex items-center justify-between"><h3 class="text-lg font-bold text-gray-700">${category}</h3><span class="text-lg font-bold text-blue-600">${score.toFixed(1)}점</span></div><p class="text-gray-600 mt-2">${detailText}</p>`;
                    this.elements.resultDetails.appendChild(detailElement);
                });
            },
            renderChart(scores) {
                const ctx = this.elements.resultChart.getContext('2d');
                if(this.chartInstance) { this.chartInstance.destroy(); }
                this.chartInstance = new Chart(ctx, {
                    type: 'radar',
                    data: {
                        labels: Object.keys(scores),
                        datasets: [{
                            label: 'DEIB 리더십 점수',
                            data: Object.values(scores),
                            backgroundColor: 'rgba(74, 144, 226, 0.2)',
                            borderColor: 'rgba(74, 144, 226, 1)',
                            borderWidth: 2,
                            pointBackgroundColor: 'rgba(74, 144, 226, 1)',
                            pointBorderColor: '#fff',
                            pointHoverBackgroundColor: '#fff',
                            pointHoverBorderColor: 'rgba(74, 144, 226, 1)'
                        }]
                    },
                    options: {
                        responsive: true, maintainAspectRatio: true,
                        scales: { r: { beginAtZero: true, max: 5, min: 0, pointLabels: { font: { size: 14, weight: 'bold' } }, ticks: { stepSize: 1, backdropColor: 'rgba(0,0,0,0)' } } },
                        plugins: { legend: { display: false } }
                    }
                });
            },
        };

        app.init();
    </script>
</body>
</html>
