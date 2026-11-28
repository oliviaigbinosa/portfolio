<template>
    <div class="container">
        <div class="brownbg"></div>
        <div class="divImage">
            <img src="~/assets/myImage.jpeg" alt="Portfolio image" class="image">
        </div>
        <div class="creambg">
            <div class="content-wrapper">
                <p class="name"> Igbinosa Olivia </p>
                <p class="title"> Full Stack Developer </p>
                <p class="bio"> I am a full stack developer based in Lagos, Nigeria. I love to build and deploy web apps - design the frontend view and structure the database for the backend. When an idea clicks in my head or I see one online that captures my interest, I begin to think of how to build it! </p>
                <p class="section-title"> Career Entries </p>
                <p class="company-name"> Getpayed Technology Solutions Ltd </p>
                <p class="company-description"> I worked at Getpayed, a fintech company based in Lagos, Nigeria, as a Frontend Intern. I was commissioned to build a petty cash voucher system web app for the finance team of the company for seamless payment approvals.</p>
                <p class="section-title"> My Projects </p>
                <p class="project-name"> Petty Cash Voucher(PCV) system - <a href="https://voucher-system-client.netlify.app" target="_blank" class="contact-link">https://voucher-system-client.netlify.app</a></p>
                <p class="project-description"> This is a web application that provides a documented and trackable medium for managing petty cash payments. It serves as a communication tool between employees of an organization and the finance department. Vouchers are approved/declined by department managers and are processed/rejected by members of the finance department. </p>
                <p class="section-title"> Tech Stack </p>
                <p class="tech-stack"> Vue, TypeScript, JavaScript, Custom CSS, Node.js, Nuxt.js, MongoDB </p>
                <p class="section-title"> Contact </p>
                <ul class="contact-list">
                    <li> Email - <a href="mailto:igbinosaolivia6@gmail.com" class="contact-link">igbinosaolivia6@gmail.com</a></li>
                    <li> GitHub - <a href="https://github.com/oliviaigbinosa" target="_blank" class="contact-link">https://github.com/oliviaigbinosa</a></li>
                    <li> LinkedLn - <a href="https://www.linkedin.com/in/olivia-igbinosa-158a95347/" target="_blank" class="contact-link">https://www.linkedin.com/in/olivia-igbinosa-158a95347/</a></li>
                </ul>
            </div>
        </div>
    </div>
</template>
<style scoped>
.container {
    position: relative;
    min-height: 100vh;
}

.brownbg {
    background-color: coral;
    height: 20vh;
    margin: 0;
}

.creambg {
    background-color: khaki;
    min-height: auto;
    padding: 8rem 2rem 4rem;
    margin: 0;
}

.content-wrapper {
    max-width: 800px;
    margin: 0 auto;
}

.divImage {
    position: absolute;
    top: 20vh;
    left: 50%;
    transform: translateX(-50%) translateY(-50%);
    display: flex;
    justify-content: center;
    align-items: center;
}

.image {
    width: 150px;
    height: 150px;
    border-radius: 50%;
    object-fit: cover;
    border: 3px solid black;
}

.name {
    text-align: center;
    font-weight: 800;
    margin-top: 0.1rem;
    font-size: 2.2rem;
    letter-spacing: 0.3px;
}

.title {
    text-align: center;
    margin-top: 1.5rem;
    letter-spacing: 0.9px;
    font-size: 1.2rem;
    color: coral;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.bio {
    margin-top: 1.5rem;
    line-height: 2.0;
    letter-spacing: 0.5px;
    font-family: Arial, Helvetica, sans-serif;
    text-align: center;
    font-size: 1rem;
}

.section-title {
    text-align: center;
    font-weight: bolder;
    margin-top: 3rem;
    font-size: 1.5rem;
    font-family: Georgia, 'Times New Roman', Times, serif;
    letter-spacing: 0.4px;
    color: coral;
}

.company-name,
.project-name {
    margin-top: 2rem;
    font-size: 1.4rem;
    font-weight: 500;
    letter-spacing: 0.6px;
    font-family: Verdana, Geneva, Tahoma, sans-serif;
}

.company-description,
.project-description {
    text-align: center;
    margin-top: 1.5rem;
    font-family: Arial, Helvetica, sans-serif;
    letter-spacing: 0.6px;
    line-height: 2.0;
    font-size: 1rem;
}

.tech-stack {
    margin-top: 2rem;
    font-size: 1.4rem;
    font-weight: 500;
    letter-spacing: 0.6px;
    font-family: Verdana, Geneva, Tahoma, sans-serif;
    text-align: center;
}

.contact-list {
    list-style-type: square;
    list-style-position: inside;
    text-align: center;
    padding: 0;
}

.contact-list li {
    margin-top: 1.5rem;
    font-size: 1.1rem;
    font-weight: 300;
    letter-spacing: 0.6px;
    font-family: Verdana, Geneva, Tahoma, sans-serif;
}

.contact-link {
    color: #0066cc;
    text-decoration: underline;
    cursor: pointer;
    transition: color 0.2s ease;
}

.contact-link:hover {
    color: #004499;
}

/* Tablet styles */
@media (max-width: 768px) {
    .brownbg {
        height: 15vh;
    }

    .divImage {
        top: 15vh;
        transform: translateX(-50%) translateY(-50%);
    }

    .image {
        width: 120px;
        height: 120px;
    }

    .creambg {
        padding: 6rem 1.5rem 3rem;
    }

    .name {
        font-size: 1.9rem;
    }

    .title {
        font-size: 1.1rem;
    }

    .bio,
    .company-description,
    .project-description {
        font-size: 0.95rem;
    }

    .section-title {
        font-size: 1.3rem;
    }

    .company-name,
    .project-name,
    .tech-stack {
        font-size: 1.2rem;
    }

    .contact-list li {
        font-size: 1rem;
    }
}

/* Mobile styles */
@media (max-width: 480px) {
    .brownbg {
        height: 12vh;
    }

    .divImage {
        top: 12vh;
        transform: translateX(-50%) translateY(-50%);
    }

    .image {
        width: 100px;
        height: 100px;
        border-width: 2px;
    }

    .creambg {
        padding: 5rem 1rem 2rem;
    }

    .content-wrapper {
        padding: 0 0.5rem;
    }

    .name {
        font-size: 1.5rem;
    }

    .title {
        font-size: 0.95rem;
    }

    .bio,
    .company-description,
    .project-description {
        font-size: 0.9rem;
        line-height: 1.8;
    }

    .section-title {
        font-size: 1.1rem;
        margin-top: 2rem;
    }

    .company-name,
    .project-name,
    .tech-stack {
        font-size: 1.1rem;
    }

    .contact-list li {
        font-size: 0.95rem;
        margin-top: 1rem;
    }
}

/* Large desktop styles */
@media (min-width: 1200px) {
    .content-wrapper {
        max-width: 900px;
    }

    .name {
        font-size: 2.5rem;
    }

    .title {
        font-size: 1.4rem;
    }

    .bio,
    .company-description,
    .project-description {
        font-size: 1.1rem;
    }

    .section-title {
        font-size: 1.7rem;
    }

    .company-name,
    .project-name,
    .tech-stack {
        font-size: 1.5rem;
    }
}
</style>


