# tanjimkabir8.github.io
My Personal Portfolio Website
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Tanjim Sadik | Personal Portfolio</title>

<meta name="description" content="Official personal portfolio of Tanjim Sadik, a Humanities student at Notre Dame College Mymensingh.">

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">

<style>

/* ===== BASIC SETTINGS ===== */

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

:root {
    --bg: #080e1b;
    --card: #111c30;
    --blue: #38bdf8;
    --white: #f8fafc;
    --muted: #a4b2c7;
    --border: #263650;
}

body {
    font-family: 'Poppins', sans-serif;
    background: var(--bg);
    color: var(--white);
    line-height: 1.7;
}

a {
    text-decoration: none;
    color: inherit;
}

.container {
    width: 85%;
    max-width: 1150px;
    margin: auto;
}

section {
    padding: 85px 0;
}

.section-title {
    font-size: 32px;
    margin-bottom: 12px;
}

.section-title span {
    color: var(--blue);
}

.section-description {
    color: var(--muted);
    margin-bottom: 35px;
}

/* ===== NAVIGATION ===== */

header {
    position: sticky;
    top: 0;
    z-index: 1000;
    background: rgba(8,14,27,.96);
    border-bottom: 1px solid var(--border);
}

.navbar {
    min-height: 75px;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    color: var(--blue);
    font-size: 22px;
    font-weight: 800;
}

.nav-links {
    display: flex;
    gap: 24px;
    list-style: none;
}

.nav-links a {
    font-size: 13px;
    color: var(--muted);
    transition: .3s;
}

.nav-links a:hover {
    color: var(--blue);
}

.menu-btn {
    display: none;
    background: none;
    border: none;
    color: white;
    font-size: 26px;
    cursor: pointer;
}

/* ===== HERO SECTION ===== */

.hero {
    min-height: 620px;
    display: flex;
    align-items: center;
    background:
    radial-gradient(circle at 85% 25%, #123c65 0%, transparent 35%),
    radial-gradient(circle at 10% 90%, #10233e 0%, transparent 35%),
    var(--bg);
}

.hero-content {
    max-width: 750px;
}

.hero-label {
    color: var(--blue);
    letter-spacing: 3px;
    font-size: 13px;
    font-weight: 600;
}

.hero h1 {
    font-size: clamp(38px, 7vw, 68px);
    line-height: 1.2;
    margin: 20px 0;
}

.hero h1 span {
    color: var(--blue);
}

.hero h2 {
    font-size: 20px;
    font-weight: 500;
    margin-bottom: 15px;
}

.hero p {
    color: var(--muted);
    max-width: 650px;
    font-size: 15px;
}

.buttons {
    display: flex;
    gap: 15px;
    flex-wrap: wrap;
    margin-top: 30px;
}

.btn {
    padding: 12px 25px;
    border-radius: 7px;
    background: var(--blue);
    color: #07111e;
    font-weight: 600;
    font-size: 13px;
    transition: .3s;
}

.btn:hover {
    background: white;
    transform: translateY(-3px);
}

.btn-outline {
    background: transparent;
    color: var(--blue);
    border: 1px solid var(--blue);
}

/* ===== ABOUT SECTION ===== */

.about-box {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 15px;
    padding: 35px;
}

.about-box p {
    color: var(--muted);
    font-size: 14px;
    margin-bottom: 15px;
}

.about-box p:last-child {
    margin-bottom: 0;
}

/* ===== EDUCATION SECTION ===== */

.timeline {
    border-left: 2px solid var(--blue);
    padding-left: 30px;
    margin-left: 8px;
}

.timeline-item {
    margin-bottom: 35px;
    position: relative;
}

.timeline-item:last-child {
    margin-bottom: 0;
}

.timeline-item::before {
    content: "";
    position: absolute;
    left: -37px;
    top: 9px;
    width: 12px;
    height: 12px;
    border-radius: 50%;
    background: var(--blue);
    box-shadow: 0 0 12px var(--blue);
}

.timeline-item h3 {
    color: var(--blue);
    font-size: 19px;
}

.timeline-item p {
    color: var(--muted);
    font-size: 14px;
}

/* ===== INTERESTS AND SKILLS ===== */

.grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 20px;
}

.card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 13px;
    padding: 25px;
    transition: .3s;
}

.card:hover {
    transform: translateY(-6px);
    border-color: var(--blue);
}

.card .icon {
    font-size: 32px;
    margin-bottom: 12px;
}

.card h3 {
    font-size: 17px;
    color: var(--blue);
    margin-bottom: 10px;
}

.card p {
    color: var(--muted);
    font-size: 13px;
}

/* ===== ACHIEVEMENTS ===== */

.achievement {
    background: linear-gradient(120deg, #12375a, #111c30);
    border: 1px solid #28577b;
    border-radius: 15px;
    padding: 35px;
}

.achievement h3 {
    color: var(--blue);
    font-size: 21px;
    margin-bottom: 10px;
}

.achievement p {
    color: var(--muted);
    font-size: 14px;
}

/* ===== FUTURE GOALS ===== */

.goal-box {
    background: var(--card);
    border: 1px solid var(--border);
    padding: 35px;
    border-radius: 15px;
}

.goal-box h3 {
    color: var(--blue);
    margin-bottom: 15px;
}

.goal-box p {
    color: var(--muted);
    font-size: 14px;
}

/* ===== CONTACT ===== */

.contact-box {
    text-align: center;
    background: linear-gradient(120deg, #102b49, #111c30);
    padding: 45px 25px;
    border-radius: 15px;
    border: 1px solid var(--border);
}

.contact-box p {
    color: var(--muted);
    margin: 15px 0;
}

/* ===== FOOTER ===== */

footer {
    background: #050914;
    border-top: 1px solid var(--border);
    text-align: center;
    padding: 25px 15px;
}

footer p {
    color: var(--muted);
    font-size: 12px;
}

footer span {
    color: var(--blue);
}

/* ===== RESPONSIVE DESIGN ===== */

@media(max-width: 800px) {

    .container {
        width: 90%;
    }

    .menu-btn {
        display: block;
    }

    .navbar {
        position: relative;
    }

    .nav-links {
        display: none;
        position: absolute;
        top: 75px;
        left: 0;
        width: 100%;
        background: #111c30;
        padding: 20px;
        flex-direction: column;
        gap: 15px;
        border: 1px solid var(--border);
    }

    .nav-links.active {
        display: flex;
    }

    .hero {
        min-height: 570px;
    }

    section {
        padding: 65px 0;
    }

    .section-title {
        font-size: 27px;
    }

    .about-box,
    .goal-box {
        padding: 25px;
    }
}

</style>
</head>

<body>

<!-- ===== HEADER ===== -->

<header>
    <div class="container navbar">

        <a href="#home" class="logo">
            TANJIM.
        </a>

        <button class="menu-btn" onclick="toggleMenu()">
            ☰
        </button>

        <ul class="nav-links" id="navLinks">
            <li><a href="#home">Home</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#education">Education</a></li>
            <li><a href="#interests">Interests</a></li>
            <li><a href="#achievements">Achievements</a></li>
            <li><a href="#goals">Goals</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>

    </div>
</header>


<!-- ===== HOME ===== -->

<section class="hero" id="home">

    <div class="container hero-content">

        <div class="hero-label">
            WELCOME TO MY PERSONAL PORTFOLIO
        </div>

        <h1>
            Hello, I'm <span>Tanjim Sadik</span>
        </h1>

        <h2>
            Student | Learner | Future Achiever
        </h2>

        <p>
            A Humanities student at Notre Dame College
            Mymensingh, Bangladesh.

            Passionate about education, technology,
            communication, knowledge and personal development.

            Always learning, always growing.
        </p>

        <div class="buttons">

            <a href="#about" class="btn">
                Explore My Profile
            </a>

            <a href="#education" class="btn btn-outline">
                My Education
            </a>

        </div>

    </div>

</section>


<!-- ===== ABOUT ME ===== -->

<section id="about">

    <div class="container">

        <h2 class="section-title">
            About <span>Me</span>
        </h2>

        <p class="section-description">
            Get to know a little more about me.
        </p>

        <div class="about-box">

            <p>
                Hello! I am Tanjim Sadik, a college student
                from Bangladesh, currently studying in the
                Humanities group at Notre Dame College Mymensingh.
            </p>

            <p>
                I believe that education is not limited to
                textbooks and examinations. It is also about
                developing critical thinking, communication,
                creativity and understanding the world.
            </p>

            <p>
                I enjoy learning English, exploring technology,
                understanding economics, studying social sciences
                and expanding my general knowledge.
            </p>

            <p>
                I am continuously working on improving myself
                academically and personally. My philosophy is
                simple: learn something new every day and
                keep moving forward.
            </p>

        </div>

    </div>

</section>


<!-- ===== EDUCATION ===== -->

<section id="education">

    <div class="container">

        <h2 class="section-title">
            My <span>Education</span>
        </h2>

        <p class="section-description">
            My academic background and journey.
        </p>

        <div class="timeline">

            <div class="timeline-item">

                <h3>Notre Dame College Mymensingh</h3>

                <p>Higher Secondary Certificate (HSC)</p>

                <p>Class XI | Humanities Group</p>

                <p>Currently studying</p>

            </div>

            <div class="timeline-item">

                <h3>Bhuapur Govt. Pilot High School</h3>

                <p>SSC Examination 2026</p>

                <p>GPA: 4.39</p>

                <p>Dhaka Education Board</p>

            </div>

            <div class="timeline-item">

                <h3>Academic Scholarship</h3>

                <p>SSC 2026 General Grade Scholarship</p>

            </div>

        </div>

    </div>

</section>


<!-- ===== INTERESTS ===== -->

<section id="interests">

    <div class="container">

        <h2 class="section-title">
            My <span>Interests</span>
        </h2>

        <p class="section-description">
            Things I enjoy learning and exploring.
        </p>

        <div class="grid">

            <div class="card">
                <div class="icon">📚</div>
                <h3>General Knowledge</h3>
                <p>
                    Exploring history, world affairs,
                    Bangladesh and international knowledge.
                </p>
            </div>

            <div class="card">
                <div class="icon">💻</div>
                <h3>Technology & ICT</h3>
                <p>
                    Learning HTML, web development,
                    computer fundamentals and digital technology.
                </p>
            </div>

            <div class="card">
                <div class="icon">🌐</div>
                <h3>English Language</h3>
                <p>
                    Improving English grammar, vocabulary,
                    speaking and American pronunciation.
                </p>
            </div>

            <div class="card">
                <div class="icon">📊</div>
                <h3>Economics</h3>
                <p>
                    Understanding demand, supply,
                    economic concepts and analytical thinking.
                </p>
            </div>

            <div class="card">
                <div class="icon">⚖️</div>
                <h3>Civics & Society</h3>
                <p>
                    Exploring citizenship, government,
                    society and political institutions.
                </p>
            </div>

            <div class="card">
                <div class="icon">🧠</div>
                <h3>Critical Thinking</h3>
                <p>
                    Developing logical reasoning,
                    problem-solving and analytical skills.
                </p>
            </div>

        </div>

    </div>

</section>


<!-- ===== SKILLS ===== -->

<section id="skills">

    <div class="container">

        <h2 class="section-title">
            My <span>Learning Journey</span>
        </h2>

        <p class="section-description">
            Areas I am actively learning and developing.
        </p>

        <div class="grid">

            <div class="card">
                <div class="icon">🖥️</div>
                <h3>HTML & Web Design</h3>
                <p>
                    Exploring the fundamentals of HTML
                    and creating my first personal website.
                </p>
            </div>

            <div class="card">
                <div class="icon">🗣️</div>
                <h3>Communication</h3>
                <p>
                    Practising English speaking,
                    pronunciation and everyday conversation.
                </p>
            </div>

            <div class="card">
                <div class="icon">📖</div>
                <h3>Academic Learning</h3>
                <p>
                    Building knowledge in Humanities,
                    Economics, Civics and other subjects.
                </p>
            </div>

        </div>

    </div>

</section>


<!-- ===== ACHIEVEMENTS ===== -->

<section id="achievements">

    <div class="container">

        <h2 class="section-title">
            My <span>Achievements</span>
        </h2>

        <p class="section-description">
            A milestone in my academic journey.
        </p>

        <div class="achievement">

            <h3>SSC 2026 – General Grade Scholarship</h3>

            <p>
                Awarded a General Grade Scholarship
                in the Secondary School Certificate
                examination under the Dhaka Education Board.
            </p>

        </div>

    </div>

</section>


<!-- ===== FUTURE GOALS ===== -->

<section id="goals">

    <div class="container">

        <h2 class="section-title">
            My Future <span>Goals</span>
        </h2>

        <p class="section-description">
            My academic ambitions and future vision.
        </p>

        <div class="goal-box">

            <h3>University of Dhaka</h3>

            <p>
                One of my major academic ambitions is to
                pursue higher education at the University
                of Dhaka, particularly through the
                Arts, Law and Social Science Unit (B Unit).
            </p>

            <p style="margin-top:15px;">

                My current focus is on strengthening
                my English, improving general knowledge,
                developing analytical ability and building
                a strong foundation in Humanities subjects.
            </p>

            <p style="margin-top:15px;">

                I believe that consistency, dedication
                and continuous learning are essential
                for achieving long-term goals.
            </p>

        </div>

    </div>

</section>


<!-- ===== CONTACT ===== -->

<section id="contact">

    <div class="container">

        <h2 class="section-title">
            Get In <span>Touch</span>
        </h2>

        <div class="contact-box">

            <h3>Let's Connect!</h3>

            <p>
                Thank you for visiting my personal portfolio.
                I am always interested in learning,
                sharing ideas and connecting with people.
            </p>

            <a href="mailto:your-email@example.com"
               class="btn">
                Contact Me
            </a>

            <p style="font-size:12px; margin-top:20px;">
                Replace the example email with your own email address.
            </p>

        </div>

    </div>

</section>


<!-- ===== FOOTER ===== -->

<footer>

    <p>
        Designed & Developed by
        <span>Tanjim Sadik</span>
    </p>

    <p>
        © <span id="year"></span> Tanjim Sadik.
        All Rights Reserved.
    </p>

    <p>
        Always Learning. Always Growing.
    </p>

</footer>


<!-- ===== JAVASCRIPT ===== -->

<script>

function toggleMenu() {

    document.getElementById("navLinks")
    .classList.toggle("active");

}

// Close mobile menu after clicking a link

document.querySelectorAll(".nav-links a")
.forEach(function(link) {

    link.addEventListener("click", function() {

        document.getElementById("navLinks")
        .classList.remove("active");

    });

});

// Automatically update copyright year

document.getElementById("year").textContent =
new Date().getFullYear();

</script>

</body>
</html>