
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Tokyo Ghoul | My Portfolio</title>

<style>

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    background: #080808;
    color: white;
    font-family: Arial, sans-serif;
    overflow-x: hidden;
}

body::before {
    content: "";
    position: fixed;
    width: 500px;
    height: 500px;
    background: #8b0000;
    filter: blur(180px);
    opacity: 0.2;
    top: 10%;
    left: -150px;
    z-index: -1;
}

/* NAVIGATION */

nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 25px 8%;
    background: #050505;
    border-bottom: 1px solid #650000;
}

.logo {
    color: #c90000;
    font-size: 25px;
    font-weight: bold;
    letter-spacing: 3px;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 25px;
    transition: 0.3s;
}

nav a:hover {
    color: red;
}

/* HOME */

.home {
    min-height: 90vh;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 60px 10%;
    gap: 40px;
}

.home-text {
    max-width: 600px;
    animation: appear 1.5s ease;
}

.home-text h1 {
    font-size: 55px;
    margin-bottom: 15px;
}

.home-text h1 span {
    color: #d00000;
}

.home-text p {
    color: #aaa;
    line-height: 1.8;
    margin-bottom: 10px;
}

.home-text button {
    margin-top: 25px;
    padding: 13px 30px;
    background: #a00000;
    border: none;
    color: white;
    cursor: pointer;
    transition: 0.3s;
}

.home-text button:hover {
    background: red;
    transform: scale(1.08);
}

/* PROFILE IMAGE FIX */

.profile {
    width: 350px;
    height: 430px;
    min-width: 350px;
    border: 3px solid #a00000;
    box-shadow: 0 0 25px #650000;
    overflow: hidden;
    transition: 0.4s;
    background: #151515;
    position: relative;
    flex-shrink: 0;
}

.profile:hover {
    transform: scale(1.04);
    box-shadow: 0 0 40px red;
}

.profile img {
    display: block;
    width: 100%;
    height: 100%;
    object-fit: cover;
    position: absolute;
    inset: 0;
}

.image-placeholder {
    width: 100%;
    height: 100%;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    color: #b00000;
    text-align: center;
    gap: 15px;
    padding: 20px;
}

.image-placeholder h3 {
    font-size: 25px;
}

.image-placeholder p {
    color: #888;
    font-size: 13px;
}

/* SECTIONS */

section {
    padding: 80px 10%;
    text-align: center;
}

section h2 {
    font-size: 35px;
    margin-bottom: 30px;
    color: #d00000;
    letter-spacing: 3px;
}

section p {
    color: #aaa;
    line-height: 1.8;
}

/* ABOUT */

.about {
    background: #101010;
}

/* SKILLS */

.skills-container {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 20px;
}

.skill {
    background: #171717;
    border: 1px solid #700000;
    padding: 25px;
    width: 200px;
    transition: 0.3s;
}

.skill:hover {
    background: #650000;
    transform: translateY(-10px);
}

/* TASKS */

.tasks {
    background: #101010;
}

.task-container {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 25px;
}

.task {
    background: #181818;
    border: 1px solid #800000;
    padding: 30px;
    width: 260px;
    transition: 0.3s;
}

.task:hover {
    transform: translateY(-10px);
    box-shadow: 0 0 20px #700000;
}

.task h3 {
    color: #e00000;
    margin-bottom: 15px;
}

.task a {
    display: inline-block;
    margin-top: 15px;
    color: white;
    background: #900000;
    padding: 10px 20px;
    text-decoration: none;
    transition: 0.3s;
}

.task a:hover {
    background: red;
}

/* FILE UPLOAD */

.upload-box {
    display: block;
    padding: 35px 15px;
    margin-top: 20px;
    border: 2px dashed #b00000;
    color: white;
    cursor: pointer;
    transition: 0.3s;
}

.upload-box:hover {
    background: #650000;
    box-shadow: 0 0 20px red;
}

/* FOOTER */

footer {
    background: #050505;
    text-align: center;
    padding: 25px;
    color: #777;
    border-top: 1px solid #650000;
}

/* ANIMATION */

@keyframes appear {
    from {
        opacity: 0;
        transform: translateY(30px);
    }

    to {
        opacity: 1;
        transform: translateY(0);
    }
}

/* MOBILE */

@media (max-width: 768px) {

    nav {
        flex-direction: column;
        gap: 20px;
    }

    nav a {
        margin: 8px;
    }

    .home {
        flex-direction: column;
        text-align: center;
        padding: 50px 20px;
    }

    .home-text h1 {
        font-size: 38px;
    }

    .profile {
        width: 280px;
        min-width: 280px;
        height: 350px;
    }

}

</style>
</head>

<body>

<!-- NAVIGATION -->

<nav>
    <div class="logo">東京喰種</div>

    <div>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#skills">Skills</a>
        <a href="#midterm">Tasks</a>
        <a href="#files">Files</a>
    </div>
</nav>

<!-- HOME -->

<div class="home" id="home">

    <div class="home-text">

        <h1>WELCOME TO MY <span>WORLD</span></h1>

        <p>
            "The world is not wrong. What is wrong is the world as we see it."
        </p>

        <p>
            Welcome to my personal portfolio.
            Explore my journey, skills, and laboratory activities.
        </p>

        <button onclick="location.href='#about'">
            EXPLORE
        </button>

    </div>

    <!-- PROFILE IMAGE -->

    <div class="profile">

        <img
            src="./profile.jpg"
            alt="My Profile Picture"
            onerror="this.style.display='none'; document.getElementById('placeholder').style.display='flex';"
        >

        <div class="image-placeholder" id="placeholder" style="display:none;">
            <h3>PROFILE IMAGE</h3>
            <p>Upload your picture as profile.jpg</p>
        </div>

    </div>

</div>

<!-- ABOUT -->

<section class="about" id="about">

    <h2>ABOUT ME</h2>

    <p>
        Hello! I am a student passionate about learning,
        technology, and creativity. This portfolio
        showcases my activities, experiences, and
        achievements throughout my academic journey.
    </p>

</section>

<!-- SKILLS -->

<section id="skills">

    <h2>MY SKILLS</h2>

    <div class="skills-container">

        <div class="skill">
            <h3>HTML</h3>
            <p>Web Development</p>
        </div>

        <div class="skill">
            <h3>CSS</h3>
            <p>Web Design</p>
        </div>

        <div class="skill">
            <h3>Creativity</h3>
            <p>Creative Thinking</p>
        </div>

    </div>

</section>

<!-- MIDTERM TASKS -->

<section class="tasks" id="midterm">

    <h2>MIDTERM LABORATORY TASKS</h2>

    <div class="task-container">

        <div class="task">
            <h3>Laboratory Task 1</h3>
            <p>My first laboratory activity.</p>
            <a href="#">View Task</a>
        </div>

        <div class="task">
            <h3>Laboratory Task 2</h3>
            <p>My second laboratory activity.</p>
            <a href="#">View Task</a>
        </div>

        <div class="task">
            <h3>Laboratory Task 3</h3>
            <p>My third laboratory activity.</p>
            <a href="#">View Task</a>
        </div>

        <div class="task">
            <h3>Laboratory Task 4</h3>
            <p>My fourth laboratory activity.</p>
            <a href="#">View Task</a>
        </div>

    </div>

</section>

<!-- FINAL TASKS -->

<section id="final">

    <h2>FINAL LABORATORY TASKS</h2>

    <div class="task-container">

        <div class="task">
            <h3>Coming Soon</h3>
            <p>More activities will appear here.</p>
        </div>

    </div>

</section>

<!-- FILE UPLOAD SECTION -->

<section id="files" class="tasks">

    <h2>MY FILES</h2>

    <p>Upload and showcase your documents and activities.</p>

    <div class="task-container">

        <div class="task" style="width: 100%; max-width: 500px;">

            <h3>UPLOAD YOUR FILE</h3>

            <input
                type="file"
                id="myFile"
                style="display: none;"
                onchange="showFileName()"
            >

            <label for="myFile" class="upload-box">
                + SELECT YOUR FILE
            </label>

            <p id="fileName" style="margin-top: 20px;">
                No file selected
            </p>

        </div>

    </div>

</section>

<!-- JAVASCRIPT -->

<script>

function showFileName() {

    let file = document.getElementById("myFile").files[0];

    if (file) {
        document.getElementById("fileName").textContent =
            "Selected File: " + file.name;
    }

}

</script>

<!-- FOOTER -->

<footer>
    <p>© 2026 My Portfolio | Tokyo Ghoul Theme</p>
</footer>

</body>
</html>
