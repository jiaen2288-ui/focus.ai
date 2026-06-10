<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FocusOS HyperMax Ultra v3.0 | Extended Neuro-Workspace</title>
    <style>
        /* ADJUSTABLE DESIGN SCHEMES (THEME PALETTES) */
        :root {
            --bg-base: #0c0f12;
            --surface: #161c24;
            --surface-card: #1f2732;
            --text-main: #f3f4f6;
            --text-muted: #9ca3af;
            --accent-teal: #2dd4bf;
            --accent-teal-glow: rgba(45, 212, 191, 0.2);
            --accent-coral: #fb7185;
            --accent-purple: #c084fc;
            --accent-amber: #f59e0b;
        }

        [data-theme="nordic"] {
            --bg-base: #1e2530;
            --surface: #2b3547;
            --surface-card: #38455c;
            --text-main: #f8fafc;
            --text-muted: #cbd5e1;
            --accent-teal: #38bdf8;
            --accent-teal-glow: rgba(56, 189, 248, 0.2);
            --accent-coral: #fda4af;
            --accent-purple: #f472b6;
            --accent-amber: #fbbf24;
        }

        [data-theme="cyberpunk"] {
            --bg-base: #110c1a;
            --surface: #1f1430;
            --surface-card: #2f1d47;
            --text-main: #f5f3ff;
            --text-muted: #c084fc;
            --accent-teal: #fbbf24;
            --accent-teal-glow: rgba(251, 191, 36, 0.2);
            --accent-coral: #f43f5e;
            --accent-purple: #a78bfa;
            --accent-amber: #ec4899;
        }

        [data-theme="forest"] {
            --bg-base: #0a0f0d;
            --surface: #121f1a;
            --surface-card: #1b3028;
            --text-main: #ecfdf5;
            --text-muted: #a7f3d0;
            --accent-teal: #34d399;
            --accent-teal-glow: rgba(52, 211, 153, 0.2);
            --accent-coral: #f87171;
            --accent-purple: #6ee7b7;
            --accent-amber: #10b981;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: system-ui, -apple-system, BlinkMacSystemFont, sans-serif;
        }

        body {
            background-color: var(--bg-base);
            color: var(--text-main);
            padding: 24px 16px;
            line-height: 1.6;
            transition: background-color 0.3s ease, color 0.3s ease;
        }

        /* READING PROGRESS INDICATOR */
        .progress-container {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 6px;
            background: transparent;
            z-index: 10000;
        }

        .progress-bar {
            height: 100%;
            background: var(--accent-teal);
            width: 0%;
            transition: width 0.1s ease;
            border-top-right-radius: 4px;
            border-bottom-right-radius: 4px;
        }

        /* LAYOUT ENGINE */
        .dashboard-container {
            max-width: 1300px;
            margin: 20px auto 0 auto;
            display: grid;
            grid-template-columns: 1fr;
            gap: 24px;
        }

        @media (min-width: 900px) {
            .dashboard-container {
                grid-template-columns: 1.6fr 1fr;
            }
            .span-full { grid-column: span 2; }
        }

        .panel-card {
            background-color: var(--surface);
            border: 1px solid rgba(255, 255, 255, 0.08);
            border-radius: 16px;
            padding: 24px;
            box-shadow: 0 4px 25px rgba(0,0,0,0.3);
            transition: background-color 0.3s ease, border 0.3s ease;
        }

        header h1 {
            font-size: 1.75rem;
            color: #ffffff;
            font-weight: 800;
        }

        h2 {
            font-size: 1.25rem;
            color: #ffffff;
            margin-bottom: 16px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
            padding-bottom: 8px;
        }

        p {
            font-size: 0.95rem;
            color: var(--text-muted);
            margin-bottom: 12px;
        }

        .bionic-prefix {
            font-weight: 700;
            color: #ffffff;
        }

        /* METRICS PANELS */
        .metrics-bar {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
            gap: 12px;
            margin-bottom: 16px;
        }
        .metric-pill {
            background: rgba(0,0,0,0.2);
            padding: 8px 12px;
            border-radius: 8px;
            border: 1px solid rgba(255,255,255,0.05);
            font-size: 0.85rem;
            display: flex;
            flex-direction: column;
        }
        .metric-pill span:first-child { color: var(--text-muted); font-size: 0.75rem; font-weight: 600; text-transform: uppercase;}
        .metric-pill span:last-child { color: #fff; font-size: 1.1rem; font-weight: 700; margin-top: 2px;}

        /* FORM FIELD CONTROLS */
        input[type="text"], select, textarea {
            background: rgba(0, 0, 0, 0.2);
            border: 1px solid rgba(255, 255, 255, 0.15);
            color: #ffffff;
            padding: 12px;
            border-radius: 8px;
            font-size: 1rem;
            width: 100%;
            margin-bottom: 12px;
        }

        input[type="text"]:focus, select:focus, textarea:focus {
            outline: 2px solid var(--accent-teal);
        }

        /* BUTTON SYSTEM */
        .btn-row {
            display: flex;
            gap: 10px;
            margin-bottom: 8px;
        }

        .btn {
            background-color: var(--accent-teal);
            color: var(--bg-base);
            border: none;
            padding: 12px 20px;
            border-radius: 8px;
            font-weight: 700;
            cursor: pointer;
            font-size: 1rem;
            transition: all 0.2s ease;
            white-space: nowrap;
        }

        .btn:hover {
            transform: translateY(-1px);
            box-shadow: 0 4px 12px var(--accent-teal-glow);
        }

        .btn-secondary {
            background: rgba(255, 255, 255, 0.05);
            color: #ffffff;
            border: 1px solid rgba(255, 255, 255, 0.1);
        }
        .btn-secondary:hover { background: rgba(255, 255, 255, 0.1); }
        .btn-secondary.audio-active {
            background: var(--accent-teal) !important;
            color: var(--bg-base) !important;
            border-color: var(--accent-teal) !important;
            font-weight: 700;
        }

        /* MATRIX LAYOUT */
        .split-matrix {
            display: grid;
            grid-template-columns: 1fr;
            gap: 16px;
            margin-top: 16px;
        }

        @media (min-width: 600px) {
            .split-matrix { grid-template-columns: 1fr 1fr; }
        }

        .matrix-bucket {
            background: rgba(0, 0, 0, 0.15);
            border-radius: 12px;
            padding: 16px;
            border-top: 4px solid var(--text-muted);
        }
        .matrix-bucket.high-energy { border-top-color: var(--accent-coral); }
        .matrix-bucket.low-energy { border-top-color: var(--accent-teal); }

        .bucket-lbl {
            font-size: 0.85rem;
            font-weight: 800;
            text-transform: uppercase;
            margin-bottom: 12px;
            color: var(--text-muted);
        }

        /* TASK & ELEMENT STYLING */
        .task-node, .schedule-row, .store-item {
            display: flex;
            align-items: center;
            justify-content: space-between;
            background: var(--surface-card);
            padding: 12px;
            border-radius: 8px;
            margin-bottom: 8px;
            border: 2px solid transparent;
            transition: all 0.2s ease;
        }

        .task-node.done span {
            text-decoration: line-through;
            opacity: 0.4;
        }

        .task-node.target-highlight {
            border-color: var(--accent-amber);
            box-shadow: 0 0 12px rgba(245, 158, 11, 0.3);
            background: rgba(245, 158, 11, 0.05);
            transform: scale(1.01);
        }

        .node-left {
            display: flex;
            align-items: center;
            gap: 10px;
            max-width: 75%;
        }

        .task-node input[type="checkbox"], .schedule-row input[type="checkbox"] {
            width: 18px;
            height: 18px;
            accent-color: var(--accent-teal);
            cursor: pointer;
        }

        .node-txt-btn {
            background: transparent;
            border: none;
            color: white;
            font-size: 1rem;
            cursor: pointer;
            text-align: left;
        }
        .node-txt-btn:hover { text-decoration: underline; }

        .remove-node-btn {
            background: transparent;
            border: none;
            color: var(--accent-coral);
            cursor: pointer;
            font-size: 0.85rem;
        }

        .badge {
            font-size: 0.8rem;
            background: rgba(0,0,0,0.3);
            padding: 4px 10px;
            border-radius: 12px;
            color: var(--accent-teal);
        }

        .time-label {
            font-weight: 700;
            color: var(--accent-purple);
            min-width: 75px;
        }

        .schedule-input {
            background: transparent !important;
            border: none !important;
            border-bottom: 1px dashed rgba(255,255,255,0.2) !important;
            margin-bottom: 0 !important;
            padding: 4px !important;
            border-radius: 0 !important;
        }

        /* TIMER GRAPHICS */
        .timer-numeric-box {
            font-size: 4.5rem;
            font-weight: 800;
            text-align: center;
            font-variant-numeric: tabular-nums;
            color: var(--accent-teal);
            margin: 12px 0;
            text-shadow: 0 0 20px var(--accent-teal-glow);
        }

        .preset-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 8px;
            margin-bottom: 16px;
        }

        /* COGNITIVE RECOVERY BREATHING CIRCLE */
        .fidget-container {
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 15px 0;
        }

        .breathing-ring {
            width: 60px;
            height: 60px;
            border: 4px solid var(--accent-teal);
            border-radius: 50%;
            animation: breathe 8s infinite ease-in-out;
            box-shadow: 0 0 15px var(--accent-teal-glow);
        }

        @keyframes breathe {
            0%, 100% { transform: scale(0.8); opacity: 0.5; box-shadow: 0 0 5px var(--accent-teal-glow); }
            50% { transform: scale(1.4); opacity: 1; box-shadow: 0 0 25px var(--accent-teal-glow); }
        }

        /* FULLSCREEN MODAL BLINDER */
        #focus-shutter-overlay {
            display: none;
            position: fixed;
            top:0; left:0; width:100%; height:100%;
            background-color: var(--bg-base);
            z-index: 99999;
            align-items: center;
            justify-content: center;
            flex-direction: column;
            padding: 24px;
        }

        #shutter-mission-box {
            font-size: 2.5rem;
            font-weight: 800;
            text-align: center;
            max-width: 750px;
            margin-bottom: 32px;
            color: #ffffff;
        }
    </style>
</head>
<body>

    <div class="progress-container">
        <div class="progress-bar" id="reading-indicator"></div>
    </div>

    <div class="dashboard-container">
        
        <header class="panel-card span-full" style="display:flex; justify-content:space-between; align-items:center; flex-wrap: wrap; gap:15px;">
            <div>
                <h1><span class="bionic-prefix">Foc</span>usOS HyperMax Ultra</h1>
                <p style="margin-bottom:0; font-size:0.85rem;">Premium executive-function alignment dashboard</p>
            </div>
            <div style="display: flex; align-items: center; gap: 12px;">
                <select id="theme-selector" onchange="alterAppTheme(this.value)" style="margin-bottom:0; width:160px; padding:8px;">
                    <option value="default">🛸 Deep Space</option>
                    <option value="nordic">❄️ Nordic Frost</option>
                    <option value="cyberpunk">🌆 Cyberpunk</option>
                    <option value="forest">🌲 Midnight Forest</option>
                </select>
                <div class="badge" id="date-badge"></div>
            </div>
        </header>

        <main style="display:flex; flex-direction:column; gap:24px;">

            <section class="panel-card" style="padding: 16px 24px;">
                <div class="metrics-bar">
                    <div class="metric-pill"><span>Friction Load</span><span id="metric-total">0 Nodes</span></div>
                    <div class="metric-pill"><span>Quick Wins</span><span id="metric-low" style="color: var(--accent-teal);">0 Left</span></div>
                    <div class="metric-pill"><span>Heavy Burners</span><span id="metric-high" style="color: var(--accent-coral);">0 Left</span></div>
                    <div class="metric-pill"><span>Dopamine Reserve</span><span id="metric-score" style="color: var(--accent-amber);">0 🔥</span></div>
                </div>
            </section>

            <section class="panel-card">
                <h2>
                    <span><span class="bionic-prefix">1. Dyn</span>amic Task Sorter</span>
                    <button class="btn btn-secondary" style="padding: 4px 12px; font-size: 0.8rem; border-color: var(--accent-amber); color: var(--accent-amber);" onclick="pickRandomTask()">🎯 Paralyzed? Pick For Me</button>
                </h2>
                <p><span class="bionic-prefix">So</span>rt milestones by cognitive load. Select any title line to launch absolute blackout focus mapping mode.</p>
                
                <div style="margin-top: 16px;">
                    <input type="text" id="task-entry" placeholder="What is your next concrete micro-step?">
                    <div class="btn-row">
                        <select id="task-energy-level" style="margin-bottom: 0;">
                            <option value="low">⚡ Low Mental Energy (Quick Wins)</option>
                            <option value="high">💥 High Mental Energy (Deep Focus)</option>
                        </select>
                        <button class="btn" onclick="addNewTaskNode()">Deploy</button>
                    </div>
                </div>

                <div class="split-matrix">
                    <div class="matrix-bucket high-energy">
                        <div class="bucket-lbl">Heavy Burners 💥</div>
                        <div id="high-energy-container"></div>
                    </div>
                    <div class="matrix-bucket low-energy">
                        <div class="bucket-lbl">Quick Wins ⚡</div>
                        <div id="low-energy-container"></div>
                    </div>
                </div>
            </section>

            <section class="panel-card" style="border-left: 4px solid var(--accent-purple);">
                <h2><span><span class="bionic-prefix">✨ Exe</span>cutive Break Down Engine</span></h2>
                <p>Overwhelmed by a large project objective? Write it down below to instantly splinter it into 3 microscopic, friction-free task lines.</p>
                <input type="text" id="complex-project-input" placeholder="e.g., File overdue tax frameworks or Reset room layout structural grid...">
                <button class="btn" style="background-color: var(--accent-purple);" onclick="triggerProjectSplinter()">Splinter Project Target</button>
            </section>

            <section class="panel-card">
                <h2><span><span class="bionic-prefix">2. Micro</span>-Time Scheduler</span></h2>
                <p>Map out clean hour-by-hour milestones to bypass time blindness throughout your afternoon/day.</p>
                <div id="schedule-container" style="margin-top: 15px;"></div>
            </section>
        </main>

        <aside style="display:flex; flex-direction:column; gap:24px;">
            
            <section class="panel-card">
                <h2><span><span class="bionic-prefix">3. Fric</span>tionless Engine Timer</span></h2>
                <div class="timer-numeric-box" id="timer-readout">25:00</div>
                
                <div class="preset-grid">
                    <button class="btn btn-secondary" style="padding: 8px 4px; font-size: 0.85rem;" onclick="applyPreset(5)">⚡ 5m</button>
                    <button class="btn btn-secondary" style="padding: 8px 4px; font-size: 0.85rem;" onclick="applyPreset(15)">☕ 15m</button>
                    <button class="btn btn-secondary" style="padding: 8px 4px; font-size: 0.85rem;" onclick="applyPreset(25)">🧱 25m</button>
                    <button class="btn btn-secondary" style="padding: 8px 4px; font-size: 0.85rem; border-color: var(--accent-coral); color: var(--accent-coral);" onclick="applyPreset(5, true)">🚀 Just 5</button>
                </div>

                <div class="btn-row">
                    <button class="btn" id="timer-toggle-action" style="flex:2;" onclick="toggleTimerState()">Start Engine</button>
                    <button class="btn btn-secondary" style="flex:1;" onclick="resetTimerState()">Reset</button>
                </div>
            </section>

            <section class="panel-card">
                <h2><span><span class="bionic-prefix">4. Sou</span>nd Isolation Machine</span></h2>
                <p>Block distracting environmental noise with high-accuracy, custom-synthesized sound waves.</p>
                <div style="display: flex; flex-direction: column; gap: 8px;">
                    <div class="btn-row">
                        <button class="btn btn-secondary" id="audio-rain" style="width: 50%;" onclick="operateAudioTrack('rain')">🌧️ Spatial Rain</button>
                        <button class="btn btn-secondary" id="audio-brown" style="width: 50%;" onclick="operateAudioTrack('brown')">🟫 Deep Brown</button>
                    </div>
                    <div class="btn-row">
                        <button class="btn btn-secondary" id="audio-pink" style="width: 50%;" onclick="operateAudioTrack('pink')">🌸 Bright Pink</button>
                        <button class="btn btn-secondary" id="audio-binaural" style="width: 50%;" onclick="operateAudioTrack('binaural')">🧬 Flow Beats</button>
                    </div>
                </div>
            </section>

            <section class="panel-card">
                <h2><span><span class="bionic-prefix">5. Dop</span>amine Store</span></h2>
                <p>Convert earned streak points into intentional breaks to safely close the focus execution loop.</p>
                <div id="reward-store-container">
                    <div class="store-item"><span>☕ Coffee / Snack Break</span><button class="btn btn-secondary" style="padding:4px 10px; font-size:0.85rem;" onclick="redeemReward(3)">3 🔥</button></div>
                    <div class="store-item"><span>📱 5-Min Phone Scroll Break</span><button class="btn btn-secondary" style="padding:4px 10px; font-size:0.85rem;" onclick="redeemReward(5)">5 🔥</button></div>
                    <div class="store-item"><span>🎮 20-Min Screen Time Reward</span><button class="btn btn-secondary" style="padding:4px 10px; font-size:0.85rem;" onclick="redeemReward(10)">10 🔥</button></div>
                </div>
            </section>

            <section class="panel-card">
                <h2><span><span class="bionic-prefix">🧘 Fo</span>cus Pacing Fidget Ring</span></h2>
                <p>Sync your breathing with the expanding ring below to stabilize restlessness during transition periods.</p>
                <div class="fidget-container">
                    <div class="breathing-ring"></div>
                </div>
            </section>

            <section class="panel-card">
                <h2><span><span class="bionic-prefix">6. Dist</span>raction Scratchpad</span></h2>
                <p>Immediately unload impulsive ideas, tangents, or quick search queries here to keep your mental desktop clean.</p>
                <textarea id="scratchpad-field" oninput="cacheScratchpad()" placeholder="Write attention anomalies here to review safely later..."></textarea>
            </section>

        </aside>

    </div>

    <div id="focus-shutter-overlay">
        <div style="color: var(--text-muted); font-size: 0.9rem; font-weight:700; letter-spacing:1px; margin-bottom:8px;">ACTIVE UNIFIED MISSION</div>
        <div id="shutter-mission-box">No Target Assigned</div>
        <button class="btn" style="background: var(--accent-coral);" onclick="shutdownFocusShutter()">Minimize Focus Mode</button>
    </div>

    <script>
        // ARCHITECTURE LOCAL COGNITIVE DATA ENGINES
        let db = JSON.parse(localStorage.getItem('focus_os_ultra_db')) || {
            taskRegistry: [],
            scratchpadMemo: "",
            scoreStreak: 0,
            activeTheme: "default",
            scheduleData: {
                "09:00 AM": "", "10:00 AM": "", "11:00 AM": "", "12:00 PM": "",
                "01:00 PM": "", "02:00 PM": "", "03:00 PM": "", "04:00 PM": ""
            }
        };

        let activeInterval;
        let countdownBalance = 25 * 60;
        let isClockRunning = false;
        let justFiveActive = false;
        
        let audioContext;
        let soundNode = null;
        let secondaryOscNode = null; 
        let lfoNode = null; 
        let activeSoundType = null;

        window.addEventListener('DOMContentLoaded', () => {
            refreshInterfaceElements();
            buildSchedulerInterface();
            alterAppTheme(db.activeTheme);
            document.getElementById('theme-selector').value = db.activeTheme;
            document.getElementById('scratchpad-field').value = db.scratchpadMemo;
            updateStreakDisplay();
            
            const layoutOptions = { weekday: 'short', month: 'short', day: 'numeric' };
            document.getElementById('date-badge').innerText = new Date().toLocaleDateString('en-US', layoutOptions);

            window.addEventListener('scroll', adjustReadingLine);
        });

        function pushToLocalStorage() {
            localStorage.setItem('focus_os_ultra_db', JSON.stringify(db));
            recalculateMetricsGauge();
        }

        function updateStreakDisplay() {
            recalculateMetricsGauge();
        }

        function recalculateMetricsGauge() {
            const total = db.taskRegistry.filter(t => !t.stateDone).length;
            const low = db.taskRegistry.filter(t => t.energyTier === 'low' && !t.stateDone).length;
            const high = db.taskRegistry.filter(t => t.energyTier === 'high' && !t.stateDone).length;
            
            document.getElementById('metric-total').innerText = `${total} Active`;
            document.getElementById('metric-low').innerText = `${low} Wins`;
            document.getElementById('metric-high').innerText = `${high} Heavy`;
            document.getElementById('metric-score').innerText = `${db.scoreStreak} 🔥`;
        }

        function alterAppTheme(themeId) {
            db.activeTheme = themeId;
            pushToLocalStorage();
            if(themeId === "default") {
                document.documentElement.removeAttribute('data-theme');
            } else {
                document.documentElement.setAttribute('data-theme', themeId);
            }
        }

        function adjustReadingLine() {
            const documentHeight = document.documentElement.scrollHeight - window.innerHeight;
            const scrollRatio = (window.scrollY / documentHeight) * 100;
            document.getElementById('reading-indicator').style.width = `${scrollRatio}%`;
        }

        function addNewTaskNode() {
            const entryField = document.getElementById('task-entry');
            const levelSelect = document.getElementById('task-energy-level');
            if (!entryField.value.trim()) return;
            insertTaskDirect(entryField.value.trim(), levelSelect.value);
            entryField.value = "";
        }

        function insertTaskDirect(text, energy) {
            const structuredNode = {
                uid: Date.now() + Math.floor(Math.random()*1000),
                caption: text,
                energyTier: energy,
                stateDone: false
            };
            db.taskRegistry.push(structuredNode);
            pushToLocalStorage();
            refreshInterfaceElements();
        }

        function refreshInterfaceElements() {
            const highZone = document.getElementById('high-energy-container');
            const lowZone = document.getElementById('low-energy-container');
            highZone.innerHTML = ""; lowZone.innerHTML = "";

            db.taskRegistry.forEach(node => {
                const element = document.createElement('div');
                element.className = `task-node ${node.stateDone ? 'done' : ''}`;
                element.id = `node-item-${node.uid}`;
                element.innerHTML = `
                    <div class="node-left">
                        <input type="checkbox" ${node.stateDone ? 'checked' : ''} onchange="alterNodeCompletionStatus(${node.uid})">
                        <button class="node-txt-btn" onclick="engageFocusShutter('${node.caption.replace(/'/g, "\\'")}')">${node.caption}</button>
                    </div>
                    <button class="remove-node-btn" onclick="destroyTaskNode(${node.uid})">Remove</button>
                `;
                if (node.energyTier === 'high') { highZone.appendChild(element); } 
                else { lowZone.appendChild(element); }
            });
            recalculateMetricsGauge();
        }

        function alterNodeCompletionStatus(uid) {
            const focalNode = db.taskRegistry.find(item => item.uid === uid);
            if (focalNode) {
                focalNode.stateDone = !focalNode.stateDone;
                db.scoreStreak += focalNode.stateDone ? 1 : -1;
                if (db.scoreStreak < 0) db.scoreStreak = 0;
            }
            updateStreakDisplay(); pushToLocalStorage(); refreshInterfaceElements();
        }

        function destroyTaskNode(uid) {
            db.taskRegistry = db.taskRegistry.filter(item => item.uid !== uid);
            pushToLocalStorage(); refreshInterfaceElements();
        }

        function pickRandomTask() {
            document.querySelectorAll('.task-node').forEach(el => el.classList.remove('target-highlight'));
            const incompleteTasks = db.taskRegistry.filter(t => !t.stateDone);
            if(incompleteTasks.length === 0) {
                alert("Task queues clear! No entries available to select.");
                return;
            }
            const targetNode = incompleteTasks[Math.floor(Math.random() * incompleteTasks.length)];
            const element = document.getElementById(`node-item-${targetNode.uid}`);
            if(element) {
                element.classList.add('target-highlight');
                element.scrollIntoView({ behavior: 'smooth', block: 'center' });
            }
        }

        function triggerProjectSplinter() {
            const inputField = document.getElementById('complex-project-input');
            const inputVal = inputField.value.trim();
            if(!inputVal) return;

            const microSteps = [
                `Open materials & configure layout desk for 3m for: ${inputVal}`,
                `Complete one single draft item or baseline parameter for: ${inputVal}`,
                `Verify initial output progress details for: ${inputVal}`
            ];

            microSteps.forEach(step => insertTaskDirect(step, 'low'));
            inputField.value = "";
        }

        function buildSchedulerInterface() {
            const container = document.getElementById('schedule-container');
            container.innerHTML = "";
            Object.keys(db.scheduleData).forEach(timeSlot => {
                const row = document.createElement('div');
                row.className = 'schedule-row';
                row.innerHTML = `
                    <span class="time-label">${timeSlot}</span>
                    <input type="text" class="schedule-input" value="${db.scheduleData[timeSlot]}" 
                        placeholder="Write block target..." oninput="updateScheduleCache('${timeSlot}', this.value)">
                `;
                container.appendChild(row);
            });
        }

        function updateScheduleCache(slot, val) {
            db.scheduleData[slot] = val;
            pushToLocalStorage();
        }

        function redeemReward(cost) {
            if (db.scoreStreak >= cost) {
                db.scoreStreak -= cost;
                updateStreakDisplay(); pushToLocalStorage();
                alert("Redemption approved! Enjoy your structural break gap.");
            } else {
                alert("Insufficient Streak points! Complete micro-targets to balance your score.");
            }
        }

        function engageFocusShutter(textPhrase) {
            document.getElementById('shutter-mission-box').innerText = textPhrase;
            document.getElementById('focus-shutter-overlay').style.display = 'flex';
        }

        function shutdownFocusShutter() {
            document.getElementById('focus-shutter-overlay').style.display = 'none';
        }

        function conversionDigitalLayout(totalSeconds) {
            let minutes = Math.floor(totalSeconds / 60).toString().padStart(2, '0');
            let seconds = (totalSeconds % 60).toString().padStart(2, '0');
            return `${minutes}:${seconds}`;
        }

        function updateTimerScreenOutput() {
            document.getElementById('timer-readout').innerText = conversionDigitalLayout(countdownBalance);
        }

        function applyPreset(minutesVal, isJustFive = false) {
            clearInterval(activeInterval); isClockRunning = false; justFiveActive = isJustFive;
            document.getElementById('timer-toggle-action').innerText = "Start Engine";
            if(isJustFive) {
                document.getElementById('timer-readout').style.color = "var(--accent-coral)";
            } else {
                document.getElementById('timer-readout').style.color = "var(--accent-teal)";
            }
            countdownBalance = minutesVal * 60; updateTimerScreenOutput();
        }

        function toggleTimerState() {
            const handlingBtn = document.getElementById('timer-toggle-action');
            if (isClockRunning) {
                clearInterval(activeInterval); handlingBtn.innerText = "Resume Engine"; isClockRunning = false;
            } else {
                isClockRunning = true; handlingBtn.innerText = "Halt Engine";
                activeInterval = setInterval(() => {
                    if (countdownBalance > 0) { countdownBalance--; updateTimerScreenOutput(); } 
                    else {
                        clearInterval(activeInterval); isClockRunning = false;
                        handlingBtn.innerText = "Start Engine";
                        if(justFiveActive) {
                            justFiveActive = false;
                            document.getElementById('timer-readout').style.color = "var(--accent-teal)";
                            alert("Friction broken! 5 minutes complete. Keep the momentum going?");
                            applyPreset(20);
                        } else {
                            alert("Time Boundary Concluded! Safely refresh focus fields.");
                        }
                    }
                }, 1000);
            }
        }

        function resetTimerState() {
            clearInterval(activeInterval); isClockRunning = false; justFiveActive = false;
            document.getElementById('timer-readout').style.color = "var(--accent-teal)";
            document.getElementById('timer-toggle-action').innerText = "Start Engine";
            countdownBalance = 25 * 60; updateTimerScreenOutput();
        }

        /* --- ADVANCED FILTER ACOUSTIC SYNTHESIZERS --- */
        function clearAllAudioNodes() {
            if (soundNode) { try { soundNode.stop(); } catch(e){} soundNode = null; }
            if (secondaryOscNode) { try { secondaryOscNode.stop(); } catch(e){} secondaryOscNode = null; }
            if (lfoNode) { try { lfoNode.stop(); } catch(e){} lfoNode = null; }
            document.querySelectorAll('.audio-active').forEach(el => el.classList.remove('audio-active'));
        }

        function operateAudioTrack(noiseClass) {
            if (activeSoundType === noiseClass) {
                clearAllAudioNodes(); activeSoundType = null; return;
            }

            clearAllAudioNodes();
            activeSoundType = noiseClass;
            document.getElementById(`audio-${noiseClass}`).classList.add('audio-active');

            if (!audioContext) {
                audioContext = new (window.AudioContext || window.webkitAudioContext)();
            }

            if (audioContext.state === 'suspended') {
                audioContext.resume();
            }

            const sampleRate = audioContext.sampleRate;
            const bufferSize = 2 * sampleRate;
            const buffer = audioContext.createBuffer(1, bufferSize, sampleRate);
            const data = buffer.getChannelData(0);

            if (noiseClass === 'pink') {
                let b0=0, b1=0, b2=0, b3=0, b4=0, b5=0, b6=0;
                for (let i = 0; i < bufferSize; i++) {
                    let white = Math.random() * 2 - 1;
                    b0 = 0.99886 * b0 + white * 0.0555179; b1 = 0.99332 * b1 + white * 0.0750759;
                    b2 = 0.96900 * b2 + white * 0.1538520; b3 = 0.86650 * b3 + white * 0.3104856;
                    b4 = 0.55000 * b4 + white * 0.5329522; b5 = -0.7616 * b5 - white * 0.0168980;
                    data[i] = b0 + b1 + b2 + b3 + b4 + b5 + b6 + white * 0.5362;
                    data[i] *= 0.11; b6 = white * 0.115926;
                }
            } else if (noiseClass === 'brown' || noiseClass === 'rain') {
                let lastOut = 0.0;
                for (let i = 0; i < bufferSize; i++) {
                    let white = Math.random() * 2 - 1;
                    data[i] = (lastOut + (0.02 * white)) / 1.02; lastOut = data[i]; data[i] *= 3.5; 
                }
            } else if (noiseClass === 'binaural') {
                soundNode = audioContext.createOscillator();
                secondaryOscNode = audioContext.createOscillator();
                let merger = audioContext.createChannelMerger(2);

                soundNode.frequency.value = 140;      
                secondaryOscNode.frequency.value = 150; 

                let leftGain = audioContext.createGain(); 
                let rightGain = audioContext.createGain();
                leftGain.gain.value = 0.12; 
                rightGain.gain.value = 0.12;

                soundNode.connect(leftGain).connect(merger, 0, 0);
                secondaryOscNode.connect(rightGain).connect(merger, 0, 1);
                merger.connect(audioContext.destination);

                soundNode.start(); 
                secondaryOscNode.start(); 
                return;
            }

            const bufferSource = audioContext.createBufferSource();
            bufferSource.buffer = buffer; bufferSource.loop = true;

            if (noiseClass === 'rain') {
                const filter = audioContext.createBiquadFilter();
                filter.type = 'bandpass'; filter.frequency.value = 1100; filter.Q.value = 0.4;

                const lpf = audioContext.createBiquadFilter();
                lpf.type = 'lowpass'; lpf.frequency.value = 2200;

                const gainNode = audioContext.createGain();
                gainNode.gain.value = 0.35;

                const oscillator = audioContext.createOscillator();
                oscillator.type = 'sine'; oscillator.frequency.value = 0.15; 

                const lfoGain = audioContext.createGain();
                lfoGain.gain.value = 300; 

                oscillator.connect(lfoGain); lfoGain.connect(filter.frequency);
                bufferSource.connect(filter).connect(lpf).connect(gainNode).connect(audioContext.destination);
                
                oscillator.start(); soundNode = bufferSource; lfoNode = oscillator; 
            } else {
                const filter = audioContext.createBiquadFilter();
                filter.type = 'lowpass'; filter.frequency.value = noiseClass === 'brown' ? 350 : 1200;

                const gainNode = audioContext.createGain();
                gainNode.gain.value = noiseClass === 'brown' ? 0.6 : 0.3;

                bufferSource.connect(filter).connect(gainNode).connect(audioContext.destination);
                soundNode = bufferSource;
            }

            bufferSource.start();
        }

        function cacheScratchpad() {
            db.scratchpadMemo = document.getElementById('scratchpad-field').value;
            pushToLocalStorage();
        }

        document.getElementById('task-entry').addEventListener('keypress', (event) => {
            if (event.key === 'Enter') addNewTaskNode();
        });
    </script>
</body>
</html>
