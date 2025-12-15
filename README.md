<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ESL Vocabulary Exercise</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #f0f8ff;
            margin: 0;
            padding: 20px;
            color: #333;
        }
        .container {
            max-width: 800px;
            margin: 0 auto;
            background-color: white;
            border-radius: 15px;
            padding: 25px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
        }
        h1, h2 {
            color: #008080;
        }
        .nav-buttons {
            display: flex;
            justify-content: space-between;
            margin-bottom: 20px;
            flex-wrap: wrap;
        }
        button {
            background: linear-gradient(135deg, #4CAF90, #008080);
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 8px;
            cursor: pointer;
            font-size: 14px;
            transition: all 0.3s;
        }
        button:hover {
            transform: translateY(-2px);
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
        }
        .score {
            font-size: 18px;
            font-weight: bold;
            color: #008080;
            margin-left: auto;
        }
        .section {
            display: none;
        }
        .section.active {
            display: block;
        }
        .vocab-item {
            background: linear-gradient(135deg, #e6f7ff, #b3f0ff);
            border-left: 5px solid #008080;
            padding: 15px;
            margin-bottom: 15px;
            border-radius: 8px;
        }
        .word-bank {
            background: linear-gradient(135deg, #4CAF90, #008080);
            color: white;
            padding: 15px;
            border-radius: 8px;
            margin-bottom: 20px;
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
        }
        .word-bank div {
            background: rgba(255, 255, 255, 0.2);
            padding: 8px 12px;
            border-radius: 5px;
            cursor: pointer;
            transition: all 0.2s;
        }
        .word-bank div:hover {
            background: rgba(255, 255, 255, 0.3);
        }
        .sentence {
            background: #f9f9f9;
            padding: 15px;
            border-radius: 8px;
            margin-bottom: 15px;
            border-left: 4px solid #4CAF90;
        }
        input[type="text"] {
            padding: 8px;
            border: 1px solid #ddd;
            border-radius: 4px;
            width: 200px;
        }
        .match-container {
            display: flex;
            justify-content: space-between;
            margin-bottom: 20px;
        }
        .match-column {
            width: 48%;
            background: #f9f9f9;
            padding: 15px;
            border-radius: 8px;
        }
        .match-item {
            padding: 10px;
            margin-bottom: 10px;
            border-radius: 5px;
            cursor: pointer;
            transition: all 0.2s;
        }
        .match-item:hover {
            background: #e6f7ff;
        }
        .correct {
            background-color: #d4edda !important;
            color: #155724;
        }
        .incorrect {
            background-color: #f8d7da !important;
            color: #721c24;
        }
        .selected {
            background-color: #d1ecf1 !important;
        }
        .feedback {
            margin-top: 5px;
            font-size: 14px;
            font-style: italic;
        }
        .microphone-btn {
            background: linear-gradient(135deg, #ff6b6b, #ee5a24);
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-left: 10px;
        }
        .pronunciation-input {
            display: inline-flex;
            align-items: center;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="score">Score: 0 / 15</div>
        <div class="nav-buttons">
            <button onclick="showSection('vocabulary')">Vocabulary List</button>
            <button onclick="showSection('writing')">Fill in the Gaps (Writing)</button>
            <button onclick="showSection('matching')">Match Definitions</button>
            <button onclick="showSection('pronunciation')">Fill in the Gaps (Pronunciation)</button>
        </div>

        <!-- Vocabulary List Section -->
        <div id="vocabulary" class="section active">
            <h2>Vocabulary List</h2>
            <div class="vocab-item">
                <h3>mind blowing <button onclick="speak('mind blowing')">▶️ Hear</button></h3>
                <p><strong>Context:</strong> extremely impressive or surprising</p>
                <p><strong>Meaning:</strong> so amazing or surprising that it is difficult to believe or understand</p>
                <p><strong>Example:</strong> The magic show was absolutely mind blowing!</p>
            </div>
            <div class="vocab-item">
                <h3>dying to hear all about it <button onclick="speak('dying to hear all about it')">▶️ Hear</button></h3>
                <p><strong>Context:</strong> very eager to know details</p>
                <p><strong>Meaning:</strong> extremely eager or excited to hear all the details about something</p>
                <p><strong>Example:</strong> I'm dying to hear all about your trip to Japan!</p>
            </div>
            <div class="vocab-item">
                <h3>due to <button onclick="speak('due to')">▶️ Hear</button></h3>
                <p><strong>Context:</strong> because of</p>
                <p><strong>Meaning:</strong> because of; caused by</p>
                <p><strong>Example:</strong> The flight was delayed due to bad weather.</p>
            </div>
            <div class="vocab-item">
                <h3>widow <button onclick="speak('widow')">▶️ Hear</button></h3>
                <p><strong>Context:</strong> woman whose spouse has died</p>
                <p><strong>Meaning:</strong> a woman whose husband has died and who has not married again</p>
                <p><strong>Example:</strong> She became a widow at a young age.</p>
            </div>
            <div class="vocab-item">
                <h3>between <button onclick="speak('between')">▶️ Hear</button></h3>
                <p><strong>Context:</strong> as in mezzo (in the middle of)</p>
                <p><strong>Meaning:</strong> in the space or time that separates two things, people, or places</p>
                <p><strong>Example:</strong> The bookstore is between the café and the bank.</p>
            </div>
            <div class="vocab-item">
                <h3>eager <button onclick="speak('eager')">▶️ Hear</button></h3>
                <p><strong>Context:</strong> as eager to do (very keen to do something)</p>
                <p><strong>Meaning:</strong> strongly wanting to do or have something</p>
                <p><strong>Example:</strong> She was eager to start her new job.</p>
            </div>
        </div>

        <!-- Fill in the Gaps (Writing) Section -->
        <div id="writing" class="section">
            <h2>Fill in the Gaps (Writing)</h2>
            <div class="word-bank" id="wordBank">
                <div onclick="selectWord('mind blowing')">mind blowing</div>
                <div onclick="selectWord('dying to hear all about it')">dying to hear all about it</div>
                <div onclick="selectWord('due to')">due to</div>
                <div onclick="selectWord('widow')">widow</div>
                <div onclick="selectWord('between')">between</div>
                <div onclick="selectWord('eager')">eager</div>
            </div>
            <div class="sentence" id="sentence5">
                <p>The train station is <input type="text" id="input5" placeholder="___"> the post office and the park.</p>
                <div class="feedback" id="feedback5"></div>
            </div>
            <div class="sentence" id="sentence3">
                <p>The concert was canceled <input type="text" id="input3" placeholder="___"> heavy rain.</p>
                <div class="feedback" id="feedback3"></div>
            </div>
            <div class="sentence" id="sentence1">
                <p>The special effects in that movie were absolutely <input type="text" id="input1" placeholder="___">!</p>
                <div class="feedback" id="feedback1"></div>
            </div>
            <div class="sentence" id="sentence6">
                <p>She was <input type="text" id="input6" placeholder="___"> to share her experiences with the class.</p>
                <div class="feedback" id="feedback6"></div>
            </div>
            <div class="sentence" id="sentence2">
                <p>I'm <input type="text" id="input2" placeholder="___"> your trip to Australia!</p>
                <div class="feedback" id="feedback2"></div>
            </div>
            <div class="sentence" id="sentence4">
                <p>After her husband passed away, she became a <input type="text" id="input4" placeholder="___">.</p>
                <div class="feedback" id="feedback4"></div>
            </div>
            <button onclick="checkWritingAnswers()">Check Answers</button>
            <button onclick="resetWriting()">Reset</button>
        </div>

        <!-- Match Definitions Section -->
        <div id="matching" class="section">
            <h2>Match Definitions</h2>
            <div class="match-container">
                <div class="match-column">
                    <h3>Words</h3>
                    <div class="match-item" onclick="selectWordMatch('mind blowing')">mind blowing</div>
                    <div class="match-item" onclick="selectWordMatch('dying to hear all about it')">dying to hear all about it</div>
                    <div class="match-item" onclick="selectWordMatch('due to')">due to</div>
                    <div class="match-item" onclick="selectWordMatch('widow')">widow</div>
                    <div class="match-item" onclick="selectWordMatch('between')">between</div>
                    <div class="match-item" onclick="selectWordMatch('eager')">eager</div>
                </div>
                <div class="match-column">
                    <h3>Definitions</h3>
                    <div class="match-item" onclick="selectDefinitionMatch('a woman whose husband has died and who has not married again')">a woman whose husband has died and who has not married again</div>
                    <div class="match-item" onclick="selectDefinitionMatch('in the space or time that separates two things, people, or places')">in the space or time that separates two things, people, or places</div>
                    <div class="match-item" onclick="selectDefinitionMatch('strongly wanting to do or have something')">strongly wanting to do or have something</div>
                    <div class="match-item" onclick="selectDefinitionMatch('because of; caused by')">because of; caused by</div>
                    <div class="match-item" onclick="selectDefinitionMatch('extremely eager or excited to hear all the details about something')">extremely eager or excited to hear all the details about something</div>
                    <div class="match-item" onclick="selectDefinitionMatch('so amazing or surprising that it is difficult to believe or understand')">so amazing or surprising that it is difficult to believe or understand</div>
                </div>
            </div>
            <button onclick="checkMatchingAnswers()">Check Matches</button>
            <button onclick="resetMatching()">Reset</button>
        </div>

        <!-- Fill in the Gaps (Pronunciation) Section -->
        <div id="pronunciation" class="section">
            <h2>Fill in the Gaps (Pronunciation)</h2>
            <div class="word-bank" id="pronunciationWordBank">
                <div>mind blowing</div>
                <div>dying to hear all about it</div>
                <div>due to</div>
                <div>widow</div>
                <div>between</div>
                <div>eager</div>
            </div>
            <div class="sentence">
                <p>The special effects were absolutely <span class="pronunciation-input"><input type="text" id="pronunciationInput1" placeholder="___" readonly> <button class="microphone-btn" onclick="startRecognition('mind blowing', 'pronunciationInput1')">🎤</button></span>!</p>
                <div class="feedback" id="pronunciationFeedback1"></div>
            </div>
            <div class="sentence">
                <p>I'm <span class="pronunciation-input"><input type="text" id="pronunciationInput2" placeholder="___" readonly> <button class="microphone-btn" onclick="startRecognition('dying to hear all about it', 'pronunciationInput2')">🎤</button></span> your vacation!</p>
                <div class="feedback" id="pronunciationFeedback2"></div>
            </div>
            <div class="sentence">
                <p>The flight was delayed <span class="pronunciation-input"><input type="text" id="pronunciationInput3" placeholder="___" readonly> <button class="microphone-btn" onclick="startRecognition('due to', 'pronunciationInput3')">🎤</button></span> bad weather.</p>
                <div class="feedback" id="pronunciationFeedback3"></div>
            </div>
            <div class="sentence">
                <p>She became a <span class="pronunciation-input"><input type="text" id="pronunciationInput4" placeholder="___" readonly> <button class="microphone-btn" onclick="startRecognition('widow', 'pronunciationInput4')">🎤</button></span> after her husband passed away.</p>
                <div class="feedback" id="pronunciationFeedback4"></div>
            </div>
            <div class="sentence">
                <p>The bookstore is <span class="pronunciation-input"><input type="text" id="pronunciationInput5" placeholder="___" readonly> <button class="microphone-btn" onclick="startRecognition('between', 'pronunciationInput5')">🎤</button></span> the café and the bank.</p>
                <div class="feedback" id="pronunciationFeedback5"></div>
            </div>
            <div class="sentence">
                <p>He was <span class="pronunciation-input"><input type="text" id="pronunciationInput6" placeholder="___" readonly> <button class="microphone-btn" onclick="startRecognition('eager', 'pronunciationInput6')">🎤</button></span> to start his new project.</p>
                <div class="feedback" id="pronunciationFeedback6"></div>
            </div>
        </div>
    </div>

    <script>
        let score = 0;
        const totalScore = 18;
        let selectedWord = null;
        let selectedDefinition = null;
        let selectedWordMatch = null;
        let selectedInput = null;
        let recognition = null;

        // Initialize speech recognition
        if ('webkitSpeechRecognition' in window) {
            recognition = new webkitSpeechRecognition();
        } else if ('SpeechRecognition' in window) {
            recognition = new SpeechRecognition();
        }

        if (recognition) {
            recognition.continuous = false;
            recognition.interimResults = false;
            recognition.lang = 'en-US';

            recognition.onresult = function(event) {
                const result = event.results[0][0].transcript.trim().toLowerCase();
                const expectedWord = selectedInput.dataset.expected.toLowerCase();
                const inputField = document.getElementById(selectedInput.id);

                if (result === expectedWord) {
                    inputField.value = selectedInput.dataset.expected;
                    inputField.className = 'correct';
                    document.getElementById('pronunciationFeedback' + selectedInput.id.slice(-1)).textContent = 'Correct!';
                    document.getElementById('pronunciationFeedback' + selectedInput.id.slice(-1)).style.color = 'green';
                    if (!selectedInput.dataset.scored) {
                        score++;
                        selectedInput.dataset.scored = 'true';
                        updateScore();
                    }
                } else {
                    inputField.className = 'incorrect';
                    document.getElementById('pronunciationFeedback' + selectedInput.id.slice(-1)).textContent = `Incorrect. You said: "${result}". Try again!`;
                    document.getElementById('pronunciationFeedback' + selectedInput.id.slice(-1)).style.color = 'red';
                }
            };

            recognition.onerror = function(event) {
                document.getElementById('pronunciationFeedback' + selectedInput.id.slice(-1)).textContent = 'Error occurred in recognition: ' + event.error;
                document.getElementById('pronunciationFeedback' + selectedInput.id.slice(-1)).style.color = 'red';
            };
        }

        function startRecognition(expectedWord, inputId) {
            selectedInput = document.getElementById(inputId);
            selectedInput.dataset.expected = expectedWord;
            if (recognition) {
                recognition.start();
            } else {
                alert('Speech recognition not supported in your browser.');
            }
        }

        function showSection(sectionId) {
            document.querySelectorAll('.section').forEach(section => {
                section.classList.remove('active');
            });
            document.getElementById(sectionId).classList.add('active');
        }

        function speak(word) {
            const u = new SpeechSynthesisUtterance(word);
            u.lang = "en-US";
            speechSynthesis.speak(u);
        }

        function selectWord(word) {
            selectedWord = word;
            document.querySelectorAll('#wordBank div').forEach(div => {
                div.style.backgroundColor = div.textContent === word ? '#a5d8ff' : 'rgba(255, 255, 255, 0.2)';
            });
        }

        function checkWritingAnswers() {
            // Check sentence 1
            const input1 = document.getElementById('input1').value.trim().toLowerCase();
            if (input1 === 'mind blowing') {
                document.getElementById('input1').className = 'correct';
                document.getElementById('feedback1').textContent = 'Correct!';
                document.getElementById('feedback1').style.color = 'green';
                if (!document.getElementById('input1').dataset.scored) {
                    score++;
                    document.getElementById('input1').dataset.scored = 'true';
                }
            } else {
                document.getElementById('input1').className = 'incorrect';
                document.getElementById('feedback1').textContent = 'Incorrect. Try again!';
                document.getElementById('feedback1').style.color = 'red';
            }

            // Check sentence 2
            const input2 = document.getElementById('input2').value.trim().toLowerCase();
            if (input2 === 'dying to hear all about it') {
                document.getElementById('input2').className = 'correct';
                document.getElementById('feedback2').textContent = 'Correct!';
                document.getElementById('feedback2').style.color = 'green';
                if (!document.getElementById('input2').dataset.scored) {
                    score++;
                    document.getElementById('input2').dataset.scored = 'true';
                }
            } else {
                document.getElementById('input2').className = 'incorrect';
                document.getElementById('feedback2').textContent = 'Incorrect. Try again!';
                document.getElementById('feedback2').style.color = 'red';
            }

            // Check sentence 3
            const input3 = document.getElementById('input3').value.trim().toLowerCase();
            if (input3 === 'due to') {
                document.getElementById('input3').className = 'correct';
                document.getElementById('feedback3').textContent = 'Correct!';
                document.getElementById('feedback3').style.color = 'green';
                if (!document.getElementById('input3').dataset.scored) {
                    score++;
                    document.getElementById('input3').dataset.scored = 'true';
                }
            } else {
                document.getElementById('input3').className = 'incorrect';
                document.getElementById('feedback3').textContent = 'Incorrect. Try again!';
                document.getElementById('feedback3').style.color = 'red';
            }

            // Check sentence 4
            const input4 = document.getElementById('input4').value.trim().toLowerCase();
            if (input4 === 'widow') {
                document.getElementById('input4').className = 'correct';
                document.getElementById('feedback4').textContent = 'Correct!';
                document.getElementById('feedback4').style.color = 'green';
                if (!document.getElementById('input4').dataset.scored) {
                    score++;
                    document.getElementById('input4').dataset.scored = 'true';
                }
            } else {
                document.getElementById('input4').className = 'incorrect';
                document.getElementById('feedback4').textContent = 'Incorrect. Try again!';
                document.getElementById('feedback4').style.color = 'red';
            }

            // Check sentence 5
            const input5 = document.getElementById('input5').value.trim().toLowerCase();
            if (input5 === 'between') {
                document.getElementById('input5').className = 'correct';
                document.getElementById('feedback5').textContent = 'Correct!';
                document.getElementById('feedback5').style.color = 'green';
                if (!document.getElementById('input5').dataset.scored) {
                    score++;
                    document.getElementById('input5').dataset.scored = 'true';
                }
            } else {
                document.getElementById('input5').className = 'incorrect';
                document.getElementById('feedback5').textContent = 'Incorrect. Try again!';
                document.getElementById('feedback5').style.color = 'red';
            }

            // Check sentence 6
            const input6 = document.getElementById('input6').value.trim().toLowerCase();
            if (input6 === 'eager') {
                document.getElementById('input6').className = 'correct';
                document.getElementById('feedback6').textContent = 'Correct!';
                document.getElementById('feedback6').style.color = 'green';
                if (!document.getElementById('input6').dataset.scored) {
                    score++;
                    document.getElementById('input6').dataset.scored = 'true';
                }
            } else {
                document.getElementById('input6').className = 'incorrect';
                document.getElementById('feedback6').textContent = 'Incorrect. Try again!';
                document.getElementById('feedback6').style.color = 'red';
            }

            updateScore();
        }

        function resetWriting() {
            document.querySelectorAll('#writing input[type="text"]').forEach(input => {
                input.value = '';
                input.className = '';
                input.dataset.scored = '';
            });
            document.querySelectorAll('#writing .feedback').forEach(feedback => {
                feedback.textContent = '';
            });
        }

        function selectWordMatch(word) {
            selectedWordMatch = word;
            document.querySelectorAll('.match-item').forEach(item => {
                if (item.textContent === word) {
                    item.classList.add('selected');
                } else {
                    item.classList.remove('selected');
                }
            });
        }

        function selectDefinitionMatch(definition) {
            if (selectedWordMatch) {
                const definitionElement = Array.from(document.querySelectorAll('.match-item')).find(el => el.textContent === definition);
                if (definitionElement) {
                    definitionElement.classList.add('selected');
                    checkMatch(selectedWordMatch, definition);
                }
            }
        }

        function checkMatch(word, definition) {
            const correctPairs = {
                'mind blowing': 'so amazing or surprising that it is difficult to believe or understand',
                'dying to hear all about it': 'extremely eager or excited to hear all the details about something',
                'due to': 'because of; caused by',
                'widow': 'a woman whose husband has died and who has not married again',
                'between': 'in the space or time that separates two things, people, or places',
                'eager': 'strongly wanting to do or have something'
            };

            if (correctPairs[word] === definition) {
                document.querySelectorAll('.match-item').forEach(item => {
                    if (item.textContent === word || item.textContent === definition) {
                        item.classList.add('correct');
                        item.classList.remove('selected');
                    }
                });
                if (!document.querySelector(`.match-item:not(.correct):contains('${word}')`).dataset.scored) {
                    score++;
                    document.querySelector(`.match-item:not(.correct):contains('${word}')`).dataset.scored = 'true';
                    updateScore();
                }
            } else {
                alert('Incorrect match. Try again!');
            }
            selectedWordMatch = null;
        }

        function checkMatchingAnswers() {
            updateScore();
        }

        function resetMatching() {
            document.querySelectorAll('.match-item').forEach(item => {
                item.classList.remove('correct', 'selected');
                item.dataset.scored = '';
            });
        }

        function updateScore() {
            document.querySelector('.score').textContent = `Score: ${score} / ${totalScore}`;
        }
    </script>
</body>
</html>
