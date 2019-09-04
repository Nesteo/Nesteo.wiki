# Project Prospectus - Nesteo

## Team Description

### Technical Strengths

**Marcus Wichelmann**: Marcus is a passionate software developer and student of informatics at Hochschule Hannover. He started learning about software development nine years ago and has since then gained experience in a broad range of programming languages. He was part of an international team that develops one of the most used Linux distributions for a few years and was deeply involved in a robotics project with which he attended at Jugend Forscht and exhibited at Maker Faire Hannover. This and his practice in administering multiple root servers brought him very good knowledge of the Linux operating system.
Currently he and his friend are founding a company that’s developing and selling an innovative management software for schools and he changed his main focus to C# backend development, web development and Linux administration a few years ago. At the same time he continues to be an active open source contributor and releases as much of his work as possible on GitHub.
Marcus has experience with web technologies like ASP.Net Core and the JavaScript framework Vue.js as well as web standards like HTTP, REST, HTML5 and CSS3. He is very familiar with tools like Docker, git, continuous integration and database systems like MariaDB (MySQL), MongoDB and Redis. Marcus also has practice in building network infrastructure and distributed systems.

**Simon Oyen**: Simon is studying applied computer sciences at Hochschule Hannover. He first came in contact with programming in school where he decided to apply for an apprenticeship as computer systems integrator to learn more about the hardware-aspects. Afterwards he decided to go even further into it and started to study in Hannover.
Simon’s main interest is programming in general, where he has a good understanding of object-oriented programming-principles and patterns and how to apply them in different languages like Java, Dart, C# and C++. Other topics he learned about in school are Linux-basics, web development and relational databases.
Through some personal projects he also learned to use git for version control and how to solve different problems or automate recurring tasks with Python or shell-scripts. When the international team project was announced, he decided to look into mobile app-development and learned about the basics of the Flutter framework.
Working in a software testing team for several years now helped him understand the testing  and release process of big software products.

**Randy Nguyen**: Randy is a computer science major at Grand Valley State University. He has working experience with concepts of object-oriented programming and primarily uses Java, R, and Python. Randy first started his academic career as an engineering student, where he found a passion for programming and changed to studying computer science Through a combination of school projects and personal projects, Randy has experience with version control with git. Since January of 2019, Randy has interned at Gentex Corporation in the IT Business Intelligence team. There, Randy gained experience in data visualization with Microsoft Power BI and SAS Viya, and machine learning techniques in R. After graduation, Randy plans on pursuing a graduate degree in data science and analytics. 

**Simon Schwierzeck**: Simon is a computer science student at Hochschule Hannover. His interest in computers started when he was a teenager and got his first own computer. After school, he completed a 3 year apprenticeship as computer systems integrator at Siemens, then worked for 3 years in the field at the same company. Interest in the field and acquiring deeper knowledge in a wide variety of information technology sectors is what motivated him to quit his job and become a student again. He has experience in programming in Java as well as HTML, CSS, and JavaScript. He recently learned Flutter/Dart.

**Alex Woods**: Alex has strong experience in programming Java and C as well as some experience in JavaScript and Python. He has a basic understanding of relational databases and is familiar with version control tools like Git.

**Ashley Hendrickson**: Ashley is skilled in programming in Java, C, C++, SQL, and Python. He has extensive web development experience and is skilled in Bootstrap, Rest, Jpa, RestAPI, Angular, Css, JavaScript, ad Typescript.

### Growth Areas

**Marcus Wichelmann**: I look forward to learning more about the practical appliance of SCRUM in a medium-sized team and building a multilingual application.

**Simon Oyen**: For me it is the first time working with people spread across the globe, so it’s going to be a challenge communication and organization wise. The process of software localization is also new to me. I’m also not an expert in app development, so getting more experienced with Dart as a language and Flutter as a framework is a personal goal I hope to achieve with this project. Applying scrum will be another new experience for me.

**Randy Nguyen**: I have no experience in mobile app and web development so having the opportunity to work on either perspective will help me become familiar with the skill. Applying the scrum development method will be a new experience for me because my previous projects did not strongly incorporate the structure of sprints. This will also be my first time collaborating virtually for most of the project with an international team. 

**Simon Schwierzeck**: Simon in interested in learning about other web technologies (setting up a backend for applications), app development, scrum development, and working in an international team.

**Alex Woods**: I am hoping to grow my skills in app development, scrum, and working in an international team.

**Ashley Hendrickson**: I hope to get more experience with web development (mostly front end) and get some exposure with machine learning, mobile development, and using embedded devices.

## Project Description

### Background

This product is designed for bird ringing/bird banding associations, which are collecting a lot of scientific data about birds and their nesting boxes. Nevertheless it can easily be altered to fit other purposes, i.E. for beekeepers to keep track of their beehives.
Even though the resulting product is intended to be universally usable by any ringing association and potentially released as open source software, we are in contact with a ringing association in Vechta (Lower Saxony, Germany) which requested such a platform and plans to make use of it in the future. They already have a large database (excel-sheets) with over 5 years of ringing data and many nesting boxes. Building an import tool for this (unfortunately very inconsistent) data could be made part of this project.

### Intended Features
* **Authentication** at app installation to ensure data safety and allow the software to automatically keep track of which user has hung up a nesting box or done an inspection
* Guiding the user through the process of **installing a new nesting box**
  * Including **ID-assigning** and **collecting information** about the box
  * Saving a picture of the box-location
  * Automatically assigning the current GPS-position to the new box
* Visualize nesting boxes on a **map**
  * Including a color-coded yearly inspection interval
* Guiding the user through the process of **inspecting an existing nesting box**
* An offline mode should enable the collection of data in areas without an internet connection
* The app should support localization

### Platform and Tooling

* Client: Mobile App
  * Flutter framework with dart
  * Focus on Android (building for iOS is intended but only possible with MacOS)
* Server:
  * C#-based using the ASP.Net Core framework
    * Web API
    * Database access using the object-relational mapper Entity Framework Core
  * Deployment onto a Docker host
* Database:
  * Relational SQL database: MariaDB

## Relevant ACM Principles
* 1.1 - Contribute to society and to human well-being, acknowledging that all people are stakeholders in computing.
* 1.3 - Be honest and trustworthy
* 1.4 - Be fair and take action not to discriminate
* 2.1 - Strive to achieve high quality in both the processes and products of professional work
* 2.4 - Accept and provide appropriate professional review
* 3.1 - Ensure that the public good is the central concern during all professional computing work
* 3.3 - Manage personnel and resources to enhance the quality of working life
* 3.5 - Create opportunities for members of the organization or group to grow as professionals

