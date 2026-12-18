<img width="1822" height="907" alt="Screenshot 2026-12-18 220852" src="https://github.com/user-attachments/assets/311fc1d0-8a57-45dc-8f88-a66def373644" /># Ex.07 Restaurant Website
## Date:18-12-2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in the given URL.

## PROGRAM:

/* GENERAL SETTINGS */

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background-color: #F5E9D9;
    color: #30251F;
    font-family: Georgia, serif;
    padding: 20px 5%;
}

/* HEADER */

.site-header {
    text-align: center;
    padding: 30px 10px;
}

.logo {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 15px;
}

.logo-icon {
    font-size: 55px;
    color: #A6533C;
}

.logo h1 {
    color: #526B50;
    font-size: 42px;
    letter-spacing: 6px;
}

.logo p {
    font-size: 12px;
    letter-spacing: 4px;
    margin-top: 8px;
    color: #A6533C;
}

/* NAVIGATION */

.navbar {
    display: flex;
    justify-content: space-around;
    align-items: center;
    flex-wrap: wrap;
    gap: 15px;
    background-color: #526B50;
    padding: 20px;
    border-radius: 12px;
}

.navbar a {
    text-decoration: none;
    color: white;
    font-size: 17px;
    font-weight: bold;
    transition: 0.3s;
}

.navbar a:hover {
    color: #F3C88B;
}

/* HOME BANNER */

.hero {
    margin-top: 30px;
    min-height: 390px;
    border-radius: 18px;
    background:
        linear-gradient(
            90deg,
            rgba(40, 35, 25, 0.82),
            rgba(40, 35, 25, 0.12)
        ),
        url("images/banner.jpg") center/cover no-repeat;

    display: flex;
    align-items: center;
    padding: 45px;
    color: white;
}

.hero-content {
    max-width: 570px;
}

.small-heading {
    color: #F3C88B;
    letter-spacing: 3px;
    font-weight: bold;
}

.hero h2 {
    font-size: 48px;
    margin: 18px 0;
    line-height: 1.2;
}

.hero-content p {
    font-size: 17px;
    line-height: 1.8;
}

.main-button {
    display: inline-block;
    background-color: #A6533C;
    color: white;
    text-decoration: none;
    padding: 15px 25px;
    margin-top: 22px;
    border-radius: 6px;
    font-weight: bold;
}

.main-button:hover {
    background-color: #526B50;
}

/* WELCOME SECTION */

.welcome {
    text-align: center;
    padding: 45px 15px 25px;
}

.welcome h2 {
    font-size: 32px;
    color: #526B50;
    margin-bottom: 15px;
}

.welcome p {
    line-height: 1.8;
    max-width: 750px;
    margin: auto;
}

/* HOME CARDS */

.home-cards {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 22px;
    margin-top: 25px;
}

.info-card {
    background-color: #FFFFFF;
    padding: 20px;
    border-radius: 15px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.08);
}

.info-card img {
    width: 100%;
    height: 210px;
    object-fit: cover;
    border-radius: 10px;
}

.info-card h2 {
    margin: 20px 0 12px;
    color: #526B50;
}

.info-card p {
    line-height: 1.7;
    margin-bottom: 12px;
}

.info-card a {
    display: inline-block;
    margin-top: 10px;
    color: #A6533C;
    font-weight: bold;
}

/* QUOTE SECTION */

.quote-section {
    text-align: center;
    padding: 45px 15px;
    margin-top: 30px;
    background-color: #526B50;
    color: white;
    border-radius: 12px;
}

.quote-section h2 {
    margin-bottom: 12px;
}

/* PAGE HEADINGS */

.page-title {
    text-align: center;
    padding: 45px 10px 30px;
}

.page-title > p {
    color: #A6533C;
    letter-spacing: 3px;
    font-size: 13px;
    font-weight: bold;
}

.page-title h1 {
    font-size: 38px;
    color: #526B50;
    margin: 15px 0;
}

.page-title h3 {
    font-size: 17px;
    font-weight: normal;
}

/* MENU PAGE */

.food-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 25px;
    margin-bottom: 40px;
}

.food-card {
    background-color: white;
    border-radius: 15px;
    overflow: hidden;
    padding-bottom: 22px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.08);
    transition: 0.3s;
}

.food-card:hover {
    transform: translateY(-5px);
}

.food-card img {
    width: 100%;
    height: 205px;
    object-fit: cover;
}

.food-card h2 {
    font-size: 20px;
    color: #526B50;
    margin: 18px 15px 10px;
}

.food-card p {
    margin: 0 15px 12px;
    line-height: 1.5;
}

.food-card strong {
    margin-left: 15px;
    color: #A6533C;
    font-size: 20px;
}

/* ADMINISTRATION PAGE */

.team-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 25px;
    margin-bottom: 45px;
}

.team-card {
    background-color: white;
    text-align: center;
    padding: 20px;
    border-radius: 15px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.08);
}

.team-card img {
    width: 100%;
    height: 230px;
    object-fit: cover;
    border-radius: 10px;
}

.team-card h2 {
    margin-top: 18px;
    color: #526B50;
    font-size: 21px;
}

.team-card p {
    color: #A6533C;
    margin-top: 10px;
}

/* CONTACT PAGE */

.contact-container {
    max-width: 750px;
    margin: 10px auto 50px;
}

.contact-card {
    background-color: white;
    padding: 35px;
    border-radius: 15px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.08);
}

.contact-card h2 {
    text-align: center;
    color: #526B50;
    margin-bottom: 25px;
}

.contact-item {
    border-bottom: 1px solid #E5D8C7;
    padding: 18px 0;
    line-height: 1.7;
}

.contact-item h3 {
    color: #A6533C;
    margin-bottom: 8px;
}

/* FOOTER */

.footer {
    text-align: center;
    background-color: #526B50;
    color: white;
    padding: 30px 15px;
    margin-top: 45px;
    border-radius: 12px;
    line-height: 1.8;
}

.footer h2 {
    letter-spacing: 4px;
    margin-bottom: 10px;
}

/* RESPONSIVE DESIGN */

@media (max-width: 850px) {
    .home-cards,
    .food-grid,
    .team-grid {
        grid-template-columns: repeat(2, 1fr);
    }

    .hero h2 {
        font-size: 38px;
    }
}

@media (max-width: 550px) {
    body {
        padding: 12px;
    }

    .logo h1 {
        font-size: 28px;
        letter-spacing: 3px;
    }

    .navbar {
        flex-direction: column;
    }

    .home-cards,
    .food-grid,
    .team-grid {
        grid-template-columns: 1fr;
    }

    .hero {
        padding: 25px;
    }

    .hero h2 {
        font-size: 32px;
    }
}


## OUTPUT:

<img width="1798" height="982" alt="Screenshot 2026-12-18 220820" src="https://github.com/user-attachments/assets/0d68c3fe-d4e6-4c2d-99b0-45f3feafc236" />

<img width="1822" height="907" alt="Screenshot 2026-12-18 220852" src="https://github.com/user-attachments/assets/e5132c44-0c29-4ac6-ad8b-6b79769602f2" />

<img width="1823" height="871" alt="Screenshot 2026-12-18 220926" src="https://github.com/user-attachments/assets/73a87eb2-9a1f-476d-a75d-ccfd432d5056" />

<img width="1813" height="917" alt="Screenshot 2026-12-18 220957" src="https://github.com/user-attachments/assets/12064cf0-b319-4ee6-a312-f4c2a2883c06" />

<img width="1785" height="957" alt="Screenshot 2026-12-18 221029" src="https://github.com/user-attachments/assets/5117560a-cc7a-4320-9ca6-77e00cadb505" />


## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
