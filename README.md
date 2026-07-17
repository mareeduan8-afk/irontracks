# irontracks
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#090a0d">

<title>IronTrack</title>

<style>
:root {
    --bg: #08090c;
    --card: #11141a;
    --card2: #171b22;
    --border: #272c35;
    --text: #f5f5f5;
    --muted: #9da4b0;
    --red: #e3262e;
    --purple: #9b5cff;
    --orange: #ff9418;
    --green: #4bd85a;
}

* {
    box-sizing: border-box;
}

body {
    margin: 0;
    background:
        radial-gradient(circle at top right, #241334 0%, transparent 35%),
        linear-gradient(145deg, #08090c, #11141a);
    color: var(--text);
    font-family: Arial, Helvetica, sans-serif;
}

.app {
    max-width: 1150px;
    margin: auto;
    padding-bottom: 100px;
}

header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 22px;
    border-bottom: 1px solid var(--border);
}

.logo {
    font-size: 28px;
    font-weight: 900;
}

.logo span {
    color: var(--red);
}

header button {
    background: var(--card2);
    color: white;
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 10px 14px;
    font-size: 18px;
}

main {
    padding: 22px;
}

.view {
    display: none;
}

.view.active {
    display: block;
}

h1 {
    font-size: 32px;
    margin-bottom: 8px;
}

h2 {
    margin-top: 0;
}

.muted {
    color: var(--muted);
}

.grid {
    display: grid;
    grid-template-columns: 1.3fr 1fr;
    gap: 16px;
}

.card {
    background: linear-gradient(145deg, var(--card), #0d0f13);
    border: 1px solid var(--border);
    border-radius: 18px;
    padding: 20px;
    margin-bottom: 16px;
}

.label {
    text-transform: uppercase;
    letter-spacing: 1px;
    color: var(--muted);
    font-size: 12px;
}

.rank {
    color: var(--purple);
    font-size: 35px;
    font-weight: bold;
    margin: 12px 0;
}

.progress {
    height: 9px;
    background: #292d35;
    border-radius: 20px;
    overflow: hidden;
}

.progress-bar {
    height: 100%;
    width: 20%;
    background: linear-gradient(90deg, var(--purple), #df9aff);
}

.stat {
    font-size: 38px;
    color: var(--orange);
    font-weight: bold;
    margin: 8px 0;
}

.stats {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 10px;
    margin-top: 15px;
}

.mini {
    background: var(--card2);
    padding: 15px;
    border-radius: 12px;
}

.mini b {
    font-size: 22px;
}

.exercise {
    display: flex;
    justify-content: space-between;
    padding: 13px 0;
    border-bottom: 1px solid var(--border);
}

.primary {
    width: 100%;
    background: var(--red);
    color: white;
    border: none;
    border-radius: 12px;
    padding: 14px;
    font-weight: bold;
    cursor: pointer;
    margin-top: 15px;
}

.secondary {
    background: var(--card2);
    color: white;
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 10px 14px;
    cursor: pointer;
}

input,
select {
    width: 100%;
    background: var(--card2);
    color: white;
    border: 1px solid var(--border);
    padding: 13px;
    border-radius: 10px;
    margin-bottom: 10px;
}

.form {
    display: grid;
    gap: 5px;
}

.list {
    display: grid;
    gap: 10px;
}

.row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: var(--card2);
    padding: 15px;
    border-radius: 12px;
}

/* CALENDAR */

.calendar-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 15px;
}

.calendar-header button {
    background: var(--card2);
    border: 1px solid var(--border);
    color: white;
    border-radius: 8px;
    padding: 8px 12px;
    cursor: pointer;
}

.calendar-title {
    font-weight: bold;
    font-size: 20px;
}

.calendar {
    display: grid;
    grid-template-columns: repeat(7, 1fr);
    gap: 6px;
}

.calendar-day-name {
    text-align: center;
    color: var(--muted);
    font-size: 12px;
    padding: 7px 0;
}

.calendar-day {
    min-height: 65px;
    background: var(--card2);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 8px;
    cursor: pointer;
    position: relative;
}

.calendar-day:hover {
    border-color: var(--purple);
}

.calendar-day.today {
    border: 2px solid var(--red);
}

.calendar-day.workout {
    background: linear-gradient(145deg, #222039, #171525);
    border-color: var(--purple);
}

.calendar-day.workout::after {
    content: "✓";
    position: absolute;
    bottom: 6px;
    right: 8px;
    color: var(--green);
    font-weight: bold;
}

.calendar-day.selected {
    box-shadow: 0 0 0 2px var(--orange);
}

.empty-day {
    background: transparent;
    border: none;
}

.day-number {
    font-weight: bold;
}

/* NAVIGATION */

nav {
    position: fixed;
    bottom: 0;
    left: 0;
    right: 0;
    background: #111319ee;
    backdrop-filter: blur(15px);
    border-top: 1px solid var(--border);
    display: flex;
    justify-content: center;
    z-index: 10;
}

nav button {
    flex: 1;
    max-width: 180px;
    background: none;
    border: none;
    color: var(--muted);
    padding: 12px 4px;
    cursor: pointer;
}

nav button.active {
    color: var(--red);
}

/* MOBILE */

@media (max-width: 700px) {
    .grid {
        grid-template-columns: 1fr;
    }

    main {
        padding: 15px;
    }

    h1 {
        font-size: 28px;
    }

    .calendar-day {
        min-height: 52px;
        font-size: 12px;
    }
}
</style>
</head>

<body>

<div class="app">

<header>
    <div class="logo">IRON<span>TRACK</span></div>
    <button onclick="alert('Keep pushing. Your future self is watching. 💪')">🔔</button>
</header>

<main>

<!-- DASHBOARD -->

<section id="dashboard" class="view active">

<h1>Welcome back 💪</h1>
<p class="muted">Discipline today. Strength tomorrow.</p>

<div class="grid">

<div class="card">

<div class="label">Current Rank</div>

<div class="rank" id="rank">Beginner</div>

<p class="muted">
Your rank is based on your training consistency.
</p>

<div class="progress">
    <div class="progress-bar" id="rankProgress"></div>
</div>

<div class="stats">

<div class="mini">
<span class="muted">Workouts</span>
<br>
<b id="workoutCount">0</b>
</div>

<div class="mini">
<span class="muted">PRs</span>
<br>
<b id="prCount">0</b>
</div>

</div>

</div>

<div class="card">

<div class="label">Gym Streak 🔥</div>

<div class="stat" id="streak">0</div>

<div class="muted">days</div>

<p class="muted">
Keep showing up.
</p>

</div>

<div class="card">

<h2>Today's Workout</h2>

<div id="todayWorkout"></div>

<button class="primary" onclick="showPage('workouts')">
START WORKOUT →
</button>

</div>

<div class="card">

<h2>Progress Overview</h2>

<div class="stats">

<div class="mini">
<span class="muted">Body Weight</span>
<br>
<b id="bodyWeightDisplay">64 kg</b>
</div>

<div class="mini">
<span class="muted">Total Volume</span>
<br>
<b id="volumeDisplay">0 kg</b>
</div>

</div>

</div>

</div>

<div class="card">

<div class="label">Daily Motivation</div>

<h2 id="motivation">
The only bad workout is the one that didn't happen.
</h2>

<p class="muted">
Show up. Do the work. Repeat.
</p>

</div>

</section>


<!-- WORKOUTS -->

<section id="workouts" class="view">

<h1>Workouts</h1>

<div class="card">

<h2>Log Workout</h2>

<div class="form">

<select id="workoutType">

<option>Push Day</option>
<option>Pull Day</option>
<option>Leg Day</option>
<option>Upper Body</option>
<option>Custom Workout</option>

</select>

<input id="exerciseName" placeholder="Exercise name">

<input id="sets" type="number" placeholder="Sets">

<input id="reps" type="number" placeholder="Reps">

<input id="weight" type="number" placeholder="Weight in kg">

<button class="primary" onclick="logWorkout()">
LOG WORKOUT
</button>

</div>

</div>

<div class="card">

<h2>Workout History</h2>

<div id="workoutHistory" class="list"></div>

</div>

</section>


<!-- CALENDAR -->

<section id="calendarPage" class="view">

<h1>Workout Calendar 📅</h1>

<div class="card">

<div class="calendar-header">

<button onclick="changeMonth(-1)">←</button>

<div class="calendar-title" id="calendarTitle"></div>

<button onclick="changeMonth(1)">→</button>

</div>

<div class="calendar">

<div class="calendar-day-name">Sun</div>
<div class="calendar-day-name">Mon</div>
<div class="calendar-day-name">Tue</div>
<div class="calendar-day-name">Wed</div>
<div class="calendar-day-name">Thu</div>
<div class="calendar-day-name">Fri</div>
<div class="calendar-day-name">Sat</div>

</div>

<div class="calendar" id="calendarGrid"></div>

</div>

<div class="card">

<h2 id="selectedDateTitle">
Select a date
</h2>

<div id="selectedDateWorkouts" class="list">
<p class="muted">
Click a date to see workouts completed that day.
</p>
</div>

</div>

</section>


<!-- PROGRESS -->

<section id="progress" class="view">

<h1>Progress 📈</h1>

<div class="card">

<h2>Body Weight</h2>

<input
id="bodyWeightInput"
type="number"
step="0.1"
placeholder="Enter your weight in kg">

<button class="primary" onclick="saveWeight()">
SAVE WEIGHT
</button>

</div>

<div class="card">

<h2>Personal Records 🏆</h2>

<input
id="prExercise"
placeholder="Exercise name">

<input
id="prWeight"
type="number"
placeholder="Best weight in kg">

<button class="primary" onclick="savePR()">
SAVE PR
</button>

<div id="prList" class="list"></div>

</div>

</section>


<!-- PLANS -->

<section id="plans" class="view">

<h1>Plans 📋</h1>

<div class="card">

<h2>Weekly Workout Plan</h2>

<div class="list">

<div class="row">
<b>Monday</b>
<span>Push</span>
</div>

<div class="row">
<b>Tuesday</b>
<span>Pull</span>
</div>

<div class="row">
<b>Wednesday</b>
<span>Recovery</span>
</div>

<div class="row">
<b>Thursday</b>
<span>Legs</span>
</div>

<div class="row">
<b>Friday</b>
<span>Upper Body</span>
</div>

</div>

</div>

<div class="card">

<h2>Nutrition Plan</h2>

<p class="muted">
Your personalized nutrition plan will be based on your body weight, goals, activity level and food preferences.
</p>

</div>

</section>

</main>


<nav>

<button class="active" onclick="showPage('dashboard', this)">
🏠<br>Home
</button>

<button onclick="showPage('workouts', this)">
🏋️<br>Workout
</button>

<button onclick="showPage('calendarPage', this)">
📅<br>Calendar
</button>

<button onclick="showPage('progress', this)">
📈<br>Progress
</button>

<button onclick="showPage('plans', this)">
📋<br>Plans
</button>

</nav>

</div>


<script>

/* =========================
   DATA STORAGE
========================= */

let data = JSON.parse(
    localStorage.getItem("irontrackData")
) || {

    workouts: [],
    prs: [],
    weight: 64,
    streak: 0,
    lastWorkoutDate: null

};

let currentCalendarDate = new Date();


/* =========================
   PAGE NAVIGATION
========================= */

function showPage(pageId, button) {

    document.querySelectorAll(".view")
        .forEach(page => page.classList.remove("active"));

    document.getElementById(pageId)
        .classList.add("active");

    if (button) {

        document.querySelectorAll("nav button")
            .forEach(btn => btn.classList.remove("active"));

        button.classList.add("active");

    }

    renderEverything();

}


/* =========================
   SAVE DATA
========================= */

function saveData() {

    localStorage.setItem(
        "irontrackData",
        JSON.stringify(data)
    );

}


/* =========================
   LOG WORKOUT
========================= */

function logWorkout() {

    const type =
        document.getElementById("workoutType").value;

    const exercise =
        document.getElementById("exerciseName").value;

    const sets =
        Number(document.getElementById("sets").value) || 3;

    const reps =
        Number(document.getElementById("reps").value) || 10;

    const weight =
        Number(document.getElementById("weight").value) || 0;


    if (!exercise) {

        alert("Please enter an exercise.");

        return;

    }


    const today =
        new Date().toISOString().split("T")[0];


    data.workouts.push({

        date: today,
        type: type,
        exercise: exercise,
        sets: sets,
        reps: reps,
        weight: weight

    });


    updateStreak(today);

    saveData();

    document.getElementById("exerciseName").value = "";
    document.getElementById("sets").value = "";
    document.getElementById("reps").value = "";
    document.getElementById("weight").value = "";

    alert("Workout logged successfully! 💪");

    renderEverything();

}


/* =========================
   STREAK SYSTEM
========================= */

function updateStreak(today) {

    if (data.lastWorkoutDate === today) {

        return;

    }


    const yesterday = new Date();

    yesterday.setDate(
        yesterday.getDate() - 1
    );

    const yesterdayString =
        yesterday.toISOString().split("T")[0];


    if (data.lastWorkoutDate === yesterdayString) {

        data.streak++;

    } else {

        data.streak = 1;

    }


    data.lastWorkoutDate = today;

}


/* =========================
   CALENDAR
========================= */

function renderCalendar() {

    const year =
        currentCalendarDate.getFullYear();

    const month =
        currentCalendarDate.getMonth();


    const monthName =
        currentCalendarDate.toLocaleString(
            "default",
            {
                month: "long",
                year: "numeric"
            }
        );


    document.getElementById(
        "calendarTitle"
    ).textContent = monthName;


    const grid =
        document.getElementById(
            "calendarGrid"
        );

    grid.innerHTML = "";


    const firstDay =
        new Date(year, month, 1).getDay();


    const daysInMonth =
        new Date(year, month + 1, 0).getDate();


    for (
        let i = 0;
        i < firstDay;
        i++
    ) {

        const empty =
            document.createElement("div");

        empty.className =
            "calendar-day empty-day";

        grid.appendChild(empty);

    }


    const today =
        new Date().toISOString().split("T")[0];


    for (
        let day = 1;
        day <= daysInMonth;
        day++
    ) {

        const date =
            `${year}-${String(month + 1).padStart(2, "0")}-${String(day).padStart(2, "0")}`;


        const workouts =
            data.workouts.filter(
                workout => workout.date === date
            );


        const cell =
            document.createElement("div");


        cell.className =
            "calendar-day";


        if (date === today) {

            cell.classList.add("today");

        }


        if (workouts.length > 0) {

            cell.classList.add("workout");

        }


        cell.innerHTML =
            `<div class="day-number">${day}</div>`;


        cell.onclick =
            () => showDateWorkouts(date);


        grid.appendChild(cell);

    }

}


function changeMonth(amount) {

    currentCalendarDate.setMonth(
        currentCalendarDate.getMonth() + amount
    );

    renderCalendar();

}


function showDateWorkouts(date) {

    const workouts =
        data.workouts.filter(
            workout => workout.date === date
        );


    const dateObject =
        new Date(date + "T12:00:00");


    document.getElementById(
        "selectedDateTitle"
    ).textContent =
        dateObject.toLocaleDateString(
            "en-US",
            {
                weekday: "long",
                year: "numeric",
                month: "long",
                day: "numeric"
            }
        );


    const container =
        document.getElementById(
            "selectedDateWorkouts"
        );


    if (workouts.length === 0) {

        container.innerHTML =
            `<p class="muted">
            No workout logged for this day.
            </p>`;

        return;

    }


    container.innerHTML =
        workouts.map(workout => `

            <div class="row">

                <div>

                    <b>${workout.type}</b>

                    <br>

                    <span class="muted">
                    ${workout.exercise}
                    </span>

                </div>

                <div>
                    ${workout.sets} ×
                    ${workout.reps}
                    @ ${workout.weight}kg
                </div>

            </div>

        `).join("");

}


/* =========================
   PROGRESS
========================= */

function saveWeight() {

    const weight =
        Number(
            document.getElementById(
                "bodyWeightInput"
            ).value
        );


    if (weight <= 0) {

        alert("Enter a valid weight.");

        return;

    }


    data.weight = weight;

    saveData();

    alert("Body weight saved!");

    renderEverything();

}


function savePR() {

    const exercise =
        document.getElementById(
            "prExercise"
        ).value;


    const weight =
        Number(
            document.getElementById(
                "prWeight"
            ).value
        );


    if (!exercise || weight <= 0) {

        alert("Enter an exercise and weight.");

        return;

    }


    data.prs.push({

        exercise: exercise,
        weight: weight

    });


    saveData();

    document.getElementById(
        "prExercise"
    ).value = "";


    document.getElementById(
        "prWeight"
    ).value = "";


    renderEverything();

}


/* =========================
   RANK SYSTEM
========================= */

function calculateRank() {

    const workouts =
        data.workouts.length;


    const ranks = [

        "Beginner",
        "Novice",
        "Intermediate",
        "Advanced",
        "Pro",
        "Elite",
        "World Class"

    ];


    const rankIndex =
        Math.min(
            6,
            Math.floor(workouts / 10)
        );


    return {

        name: ranks[rankIndex],

        progress:
            Math.min(
                100,
                (workouts % 10) * 10
            )

    };

}


/* =========================
   RENDER EVERYTHING
========================= */

function renderEverything() {

    const rank =
        calculateRank();


    document.getElementById(
        "rank"
    ).textContent = rank.name;


    document.getElementById(
        "rankProgress"
    ).style.width =
        rank.progress + "%";


    document.getElementById(
        "workoutCount"
    ).textContent =
        data.workouts.length;


    document.getElementById(
        "prCount"
    ).textContent =
        data.prs.length;


    document.getElementById(
        "streak"
    ).textContent =
        data.streak;


    document.getElementById(
        "bodyWeightDisplay"
    ).textContent =
        data.weight + " kg";


    let volume = 0;


    data.workouts.forEach(workout => {

        volume +=
            workout.sets *
            workout.reps *
            workout.weight;

    });


    document.getElementById(
        "volumeDisplay"
    ).textContent =
        Math.round(volume) + " kg";


    renderHistory();

    renderPRs();

    renderCalendar();

}


/* =========================
   WORKOUT HISTORY
========================= */

function renderHistory() {

    const container =
        document.getElementById(
            "workoutHistory"
        );


    if (data.workouts.length === 0) {

        container.innerHTML =
            `<p class="muted">
            No workouts logged yet.
            </p>`;

        return;

    }


    container.innerHTML =
        data.workouts
        .slice()
        .reverse()
        .map(workout => `

            <div class="row">

                <div>

                    <b>${workout.type}</b>

                    <br>

                    <span class="muted">
                    ${workout.exercise}
                    </span>

                </div>

                <div>

                    ${workout.sets} ×
                    ${workout.reps}
                    @ ${workout.weight}kg

                </div>

            </div>

        `)
        .join("");

}


/* =========================
   PR LIST
========================= */

function renderPRs() {

    const container =
        document.getElementById(
            "prList"
        );


    if (data.prs.length === 0) {

        container.innerHTML =
            `<p class="muted">
            No PRs recorded yet.
            </p>`;

        return;

    }


    container.innerHTML =
        data.prs.map(pr => `

            <div class="row">

                <b>${pr.exercise}</b>

                <span>
                    🏆 ${pr.weight} kg
                </span>

            </div>

        `).join("");

}


/* =========================
   TODAY'S WORKOUT
========================= */

const workoutExercises = [

    "Bench Press",
    "Incline Dumbbell Press",
    "Shoulder Press",
    "Lateral Raises",
    "Tricep Pushdown"

];


document.getElementById(
    "todayWorkout"
).innerHTML =

    workoutExercises.map(
        exercise => `

        <div class="exercise">

            <span>${exercise}</span>

            <span class="muted">
                3 sets
            </span>

        </div>

        `
    ).join("");


/* =========================
   START APP
========================= */

renderEverything();

</script>

</body>
</html>