<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Interactive Study Dashboard</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <!-- Chosen Palette: Calm Focus -->
    <!-- Application Structure Plan: The application is designed as an interactive dashboard. The core interaction is a toggle to switch between 'Gym Day' and 'Rest Day' views. This structure was chosen because the user's schedule has two distinct modes. A dashboard provides a quick, motivating overview with key stats (total study hours) and a visual breakdown of time allocation via a donut chart. This is more engaging and useful than a static table. The productivity strategies are placed in a collapsible section to keep them accessible without cluttering the main schedule view. The user flow is simple: select a day type and see all relevant information update instantly. -->
    <!-- Visualization & Content Choices: 
        - Schedule Data -> Goal: Organize/Inform -> Viz: A series of styled cards for each time block -> Interaction: Content dynamically updates on day-type toggle -> Justification: Cards are more visually appealing and scannable than a table -> Method: HTML/Tailwind with Vanilla JS.
        - Time Allocation -> Goal: Compare Proportions -> Viz: Donut Chart -> Interaction: Chart redraws with new data on toggle -> Justification: A donut chart is excellent for showing parts of a whole (Study vs. Personal vs. Sleep) at a glance -> Library: Chart.js.
        - Key Stats (Total Study Hours) -> Goal: Inform/Motivate -> Viz: Large text in a "stat card" -> Interaction: Text updates on toggle -> Justification: Highlights the primary goal for quick reinforcement -> Method: JS.
        - Productivity Strategies -> Goal: Inform/Advise -> Viz: Collapsible accordion list -> Interaction: User clicks to expand/collapse -> Justification: Keeps supplementary information tidy and user-controlled -> Method: JS.
    -->
    <!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #FDFBF8;
            color: #3F3731;
        }
        .toggle-btn {
            transition: all 0.3s ease;
        }
        .toggle-btn.active {
            background-color: #8D7B68;
            color: #FDFBF8;
        }
        .toggle-btn:not(.active) {
            background-color: #EAE3D9;
            color: #8D7B68;
        }
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 400px;
            margin-left: auto;
            margin-right: auto;
            height: 300px;
            max-height: 400px;
        }
        @media (min-width: 768px) {
            .chart-container {
                height: 350px;
            }
        }
    </style>
</head>
<body class="antialiased">
    <div class="container mx-auto p-4 md:p-8 max-w-7xl">
        
        <header class="text-center mb-8">
            <h1 class="text-4xl font-bold text-[#6B5E51]">Your Daily Study Dashboard</h1>
            <p class="text-lg text-[#8D7B68] mt-2">A personalized schedule to help you stay focused and achieve your goals.</p>
        </header>

        <main>
            <div class="flex justify-center mb-8">
                <div class="flex space-x-2 p-1 bg-[#EAE3D9] rounded-full">
                    <button id="gymDayBtn" class="toggle-btn px-6 py-2 rounded-full font-semibold">Gym Day</button>
                    <button id="restDayBtn" class="toggle-btn px-6 py-2 rounded-full font-semibold">Rest Day</button>
                </div>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
                
                <div id="schedule-container" class="lg:col-span-2 bg-white/50 p-6 rounded-2xl shadow-sm border border-gray-200/80">
                    <h2 id="schedule-title" class="text-2xl font-bold text-[#6B5E51] mb-6 text-center"></h2>
                    <div id="schedule-content" class="space-y-4">
                    </div>
                </div>

                <div class="lg:col-span-1 space-y-8">
                    <div class="bg-white/50 p-6 rounded-2xl shadow-sm border border-gray-200/80">
                        <h3 class="text-xl font-bold text-[#6B5E51] mb-4 text-center">Daily Summary</h3>
                        <div class="text-center mb-6">
                            <p class="text-lg text-[#8D7B68]">Total Study Hours:</p>
                            <p id="total-study-hours" class="text-5xl font-bold text-[#8D7B68]"></p>
                        </div>
                        <div class="chart-container">
                            <canvas id="timeAllocationChart"></canvas>
                        </div>
                         <p class="text-xs text-center text-gray-400 mt-4">Assumes ~6.5 hours of sleep.</p>
                    </div>

                    <div class="bg-white/50 rounded-2xl shadow-sm border border-gray-200/80">
                        <button id="strategies-toggle" class="w-full text-left p-6 font-bold text-xl text-[#6B5E51] flex justify-between items-center">
                            <span>Tackle Morning Laziness</span>
                            <span id="toggle-icon">▼</span>
                        </button>
                        <div id="strategies-content" class="hidden px-6 pb-6 space-y-4 text-[#3F3731]">
                            <div>
                                <h4 class="font-semibold">1. The 5-Minute Rule</h4>
                                <p class="text-sm">Commit to studying for just five minutes. Starting is the hardest part, and this small step makes it easier to continue.</p>
                            </div>
                            <div>
                                <h4 class="font-semibold">2. Start with Lighter Topics</h4>
                                <p class="text-sm">Use your morning session for reviewing notes or easier subjects. Save the most challenging work for your peak productivity hours in the evening.</p>
                            </div>
                            <div>
                                <h4 class="font-semibold">3. Use the Pomodoro Technique</h4>
                                <p class="text-sm">Work in focused 25-minute intervals with 5-minute breaks. This makes long study sessions feel less daunting and helps maintain focus.</p>
                            </div>
                             <div>
                                <h4 class="font-semibold">4. Prepare The Night Before</h4>
                                <p class="text-sm">Decide exactly what you'll work on the next morning to eliminate decision fatigue and the temptation to procrastinate.</p>
                            </div>
                             <div>
                                <h4 class="font-semibold">5. "Eat That Frog"</h4>
                                <p class="text-sm">On days you feel more motivated, tackle a small but annoying task first. The sense of accomplishment can boost your productivity for the rest of the day.</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </main>
    </div>

    <script>
        const data = {
            gymDay: {
                title: "Schedule: Gym Day",
                totalStudy: 12.25,
                chartData: [12.25, 5.25, 6.5], // Study, Personal, Sleep
                schedule: [
                    { time: "9:30 - 10:00 AM", activity: "Wake Up & Get Ready", icon: "☀️" },
                    { time: "10:00 - 10:30 AM", activity: "Plan Day & Light Review", icon: "📝" },
                    { time: "10:30 AM - 1:00 PM", activity: "Study Session 1 (Lighter Topics)", icon: "📚" },
                    { time: "1:00 - 1:30 PM", activity: "Pre-Lunch Break", icon: "🥪" },
                    { time: "1:30 - 2:15 PM", activity: "Lunch", icon: "🍽️" },
                    { time: "2:15 - 4:30 PM", activity: "Study Session 2", icon: "🧠" },
                    { time: "4:30 - 7:00 PM", activity: "Gym & Freshen Up", icon: "🏋️" },
                    { time: "7:00 - 10:30 PM", activity: "Study Session 3 (Difficult Topics)", icon: "💡" },
                    { time: "10:30 - 11:30 PM", activity: "Dinner & Unwind", icon: "🍲" },
                    { time: "11:30 PM - 3:00 AM", activity: "Study Session 4 (Deep Focus)", icon: "🌙" }
                ]
            },
            restDay: {
                title: "Schedule: Rest Day",
                totalStudy: 13.75,
                chartData: [13.75, 3.75, 6.5], // Study, Personal, Sleep
                schedule: [
                    { time: "9:30 - 10:00 AM", activity: "Wake Up & Get Ready", icon: "☀️" },
                    { time: "10:00 - 10:30 AM", activity: "Plan Day & Light Review", icon: "📝" },
                    { time: "10:30 AM - 1:00 PM", activity: "Study Session 1 (Lighter Topics)", icon: "📚" },
                    { time: "1:00 - 1:30 PM", activity: "Pre-Lunch Break", icon: "🥪" },
                    { time: "1:30 - 2:15 PM", activity: "Lunch", icon: "🍽️" },
                    { time: "2:15 - 4:30 PM", activity: "Study Session 2", icon: "🧠" },
                    { time: "4:30 - 5:30 PM", activity: "Active Break (Walk, Stretch)", icon: "🚶" },
                    { time: "5:30 - 7:00 PM", activity: "Study Session 3", icon: "📖" },
                    { time: "7:00 - 10:30 PM", activity: "Study Session 4 (Difficult Topics)", icon: "💡" },
                    { time: "10:30 - 11:30 PM", activity: "Dinner & Unwind", icon: "🍲" },
                    { time: "11:30 PM - 3:00 AM", activity: "Study Session 5 (Deep Focus)", icon: "🌙" }
                ]
            }
        };

        const gymDayBtn = document.getElementById('gymDayBtn');
        const restDayBtn = document.getElementById('restDayBtn');
        const scheduleTitle = document.getElementById('schedule-title');
        const scheduleContent = document.getElementById('schedule-content');
        const totalStudyHours = document.getElementById('total-study-hours');
        const strategiesToggle = document.getElementById('strategies-toggle');
        const strategiesContent = document.getElementById('strategies-content');
        const toggleIcon = document.getElementById('toggle-icon');

        let myChart;

        function createScheduleItem(item) {
            return `
                <div class="flex items-center bg-[#F8F5F1] p-3 rounded-lg border border-gray-200/60">
                    <div class="text-2xl mr-4">${item.icon}</div>
                    <div class="flex-grow">
                        <p class="font-semibold text-[#6B5E51]">${item.activity}</p>
                        <p class="text-sm text-[#8D7B68]">${item.time}</p>
                    </div>
                </div>
            `;
        }

        function updateDisplay(dayType) {
            const dayData = data[dayType];

            scheduleTitle.textContent = dayData.title;
            scheduleContent.innerHTML = dayData.schedule.map(createScheduleItem).join('');
            totalStudyHours.textContent = dayData.totalStudy.toFixed(2);

            updateChart(dayData.chartData);

            if (dayType === 'gymDay') {
                gymDayBtn.classList.add('active');
                restDayBtn.classList.remove('active');
            } else {
                restDayBtn.classList.add('active');
                gymDayBtn.classList.remove('active');
            }
        }

        function updateChart(chartData) {
            if (myChart) {
                myChart.data.datasets[0].data = chartData;
                myChart.update();
            }
        }

        function initializeChart() {
            const ctx = document.getElementById('timeAllocationChart').getContext('2d');
            myChart = new Chart(ctx, {
                type: 'doughnut',
                data: {
                    labels: ['Study', 'Personal & Breaks', 'Sleep'],
                    datasets: [{
                        data: [],
                        backgroundColor: ['#8D7B68', '#C8B6A6', '#EAE3D9'],
                        borderColor: '#FDFBF8',
                        borderWidth: 4,
                        hoverOffset: 4
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    cutout: '70%',
                    plugins: {
                        legend: {
                            position: 'bottom',
                            labels: {
                                color: '#3F3731',
                                font: {
                                    family: "'Inter', sans-serif"
                                }
                            }
                        },
                        tooltip: {
                             callbacks: {
                                label: function(context) {
                                    let label = context.label || '';
                                    if (label) {
                                        label += ': ';
                                    }
                                    if (context.parsed !== null) {
                                        label += context.parsed.toFixed(2) + ' hours';
                                    }
                                    return label;
                                }
                            }
                        }
                    }
                }
            });
        }
        
        strategiesToggle.addEventListener('click', () => {
            strategiesContent.classList.toggle('hidden');
            toggleIcon.textContent = strategiesContent.classList.contains('hidden') ? '▼' : '▲';
        });

        gymDayBtn.addEventListener('click', () => updateDisplay('gymDay'));
        restDayBtn.addEventListener('click', () => updateDisplay('restDay'));

        document.addEventListener('DOMContentLoaded', () => {
            initializeChart();
            const today = new Date().getDay();
            const isRestDay = (today === 3 || today === 0); // Wednesday or Sunday
            updateDisplay(isRestDay ? 'restDay' : 'gymDay');
        });
    </script>
</body>
</html>

hehe boie
