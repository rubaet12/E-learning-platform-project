# E-learning Platform  
#### Student: Rubaet Mohammed  
#### Date: 11/02/2024  
# Purpose of this document

The purpose of this document is to:  
•	list the Project's overarching aim and main objectives,   
•	provide a refined list of project requirements classified as functional/non-functional, as well as basic /essential / luxury (or must have, should have, could have, won't have),   
•	discuss the method for the elicitation of requirements,   
•	analyse and model requirements using appropriate diagrams  

All word counts in this document are approximate and are not intended to be prescriptive.  

---

<!-- TOC -->
* [E-learning Platform](#e-learning-platform-)
      * [Student: Rubaet Mohammed](#student-rubaet-mohammed-)
      * [Date: 11/02/2024](#date-11022024-)
* [Purpose of this document](#purpose-of-this-document)
* [1. Aim and Objectives](#1-aim-and-objectives)
* [2. Requirements](#2-requirements)
  * [2.1 Stakeholders](#21-stakeholders)
  * [2.2 Gathering requirements](#22-gathering-requirements-)
  * [2.3 List of project requirements](#23-list-of-project-requirements-)
    * [Functional Requirements:](#functional-requirements-)
    * [Non-Functional Requirements:](#non-functional-requirements-)
  * [2.4 Analysis and modelling of requirements](#24-analysis-and-modelling-of-requirements)
* [3. Prototype](#3-prototype)
* [4. References](#4-references)
* [5. Bibliography](#5-bibliography)
* [Surveys Results](#surveys-results-)
      * [Below you can access the screenshot of the results from the surveys.](#below-you-can-access-the-screenshot-of-the-results-from-the-surveys)
<!-- TOC -->

# 1. Aim and Objectives

My aim is to create an e-learning website platform, aiming to build an easily accessible learning environment that enables tutors to efficiently produce and distribute educational content. The platform attempts to give tutors and students an intuitive interface. I will use HTML, CSS, JavaScript an appropriate database to create the website on visual code studio. I'm going to make sure that the user data is protected and very secured.

The platform's main feature enables tutors to upload educational videos and additional resources like worksheets and homework assignments using the platform's content production capabilities. Safe storage of user profiles, comments, and video content is ensured via integration with the right database. I'm going to make sure students can easily access educational resources from all around the world from any location.

Key features include recorded video streaming, downloadable resources such as worksheets and an interactive commenting system. The commenting system will enable tutors to receive regular feedback from students, facilitating the enhancement of their teaching skills. Additionally, it serves as a platform for students to seek assistance with their homework, fostering seamless communication between teachers and students. As a result, students should be able to benefit significantly from this interactive system.

Essentially, the goal of My e-learning platform is to establish an interactive, collaborative environment where students may interact with instructional materials, pose questions, and get tailored tutor responses. The platform aims to foster a dynamic learning community for individuals worldwide. 

---

# 2. Requirements

Introduce the project stakeholders, the methods for the elicitation of the project requirements, how you model your requirements and relevant diagrams.

## 2.1 Stakeholders

The e-learning website involves different key players crucial for its success. Tutors will use it to create and share educational content, such as videos and worksheets. They'll communicate with students by answering questions and providing feedback. Students benefit by accessing materials, interacting with tutors through comments, and receiving personalized feedback. Tuition centres and schools are also important stakeholders. The platform is designed to attract tutors for teaching and income, meeting students' academic needs and helping them improve their grades while learning new things. This mix of tutors, students, and institutions lays the groundwork for a collaborative learning environment on the platform.

## 2.2 Gathering requirements 

I conducted extensive study and drew from my experiences as a tutor to create an e-learning platform that is user-friendly for both teachers and students. It's an educational platform made to address present issues in education while preparing for what lies ahead. My objective was to develop a user-friendly platform that enhances learning experiences and predicts the changing demands of education by combining my practical teaching experience with thorough research.  

My journey into creating an e-learning platform began with my experiences as a tutor, teaching students both face-to-face and online. I noticed that students really enjoyed learning through videos and interacting, especially by commenting on these videos. Practice tests also significantly improved their performance. This experience made me realise the need for a platform offering various learning and testing methods. Therefore, I decided to include features like video uploads for teachers to share lessons easily and worksheet uploads for students to practise. Students can watch these videos, complete worksheets, submit their homework, and comment to receive regular feedback from teachers.  

To deepen my understanding of user needs and preferences for the e-learning platform, I conducted a survey with 36 participants, including both students and teachers, using Google Forms as a straightforward and efficient data collection tool. The results revealed a significant engagement with e-learning platforms, with 75% of teachers and 91.2% of students reporting regular use, emphasizing their vital role in modern education. Diverse feature preferences emerged from the survey: 37.1% of participants appreciated the worksheet functionality for its utility in practice and revision, while 42.9% favoured video content for its engaging learning environment. Notably, a substantial 97.1% of respondents showed enthusiasm for the proposed features of our platform, which shows strong market demand for such innovations and providing a solid foundation to tailor the platform to meet the real needs of both students and teachers.  

Along with the survey, I talked in-depth with 20 tutors over the phone. These conversations gave me a clear view of teachers' needs, such as improved assignment management and the value of interactive video lessons. One key insight was that all the tutors preferred having the ability to upload videos and worksheets separately, along with a comment feature for interactive feedback. They emphasised the importance of getting regular feedback from students and the ability to mark student work through regular tests to enhance their teaching effectiveness. Based on this, I made sure to include a comment feature for each video on the platform, making it easier for teachers to interact with students and assess their progress effectively.  

During my research, I made sure to follow strict rules about keeping information private and getting permission from everyone involved. This careful approach meant that all the information I gathered and looked at was handled with great respect for everyone's privacy.  

The feedback from the survey and my discussions with tutors has been invaluable in developing my e-learning platform. I learned that users greatly enjoy video-based learning and desire a variety of methods for practicing and assessing their knowledge. This focus on user needs ensures my platform not only meets but also surpasses expectations. Moreover, I've introduced features like a quick-search bar for finding teachers by name, which streamlines the process for students to access their work and lessons, therefore encouraging regular use of the platform due to its ease of navigation.  

Furthermore, I made the decision to include this function because some teachers indicated in interviews that they were confused by the platform and that they would like to see video lessons explaining how to utilise the website. The necessity to improve the platform's accessibility and usability, particularly for non-techies, motivated this decision. My goal is to remove any uncertainty and make it easy for everyone to access and use the platform efficiently by offering teachers and students alike clear, detailed video tutorials. These improvements aim to elevate the overall user experience by creating a more welcoming platform and encouraging increased adoption rates among educators and learners.  

## 2.3 List of project requirements 

### Functional Requirements:  

**Essential:**  
- User Registration/Login: Establish a safe procedure so users may register and gain access to the site.  
- Video Upload and Access: It allows educators to submit educational videos and let learners watch them.  
- Worksheet Upload and Submission: Make it possible for educators to exchange worksheets and for learners to turn in their completed assignments as it would be ideal to have the ability to directly facilitate discussion and feedback on the worksheet and video pages.  

**Desirable:**  
- Comment Section: Enable discussion and feedback directly on video and worksheet pages.  

**Luxury:**  
- Teacher Navigation Bar: Include a navigation bar to make it simple to access instructor lessons and the videos that go with them.  

### Non-Functional Requirements:  

**Essential:**  
- Security: Use safe authentication techniques and encryption to preserve user privacy and data.  
- Scalability: Ensure the platform can efficiently handle an increase in users and workload.  

**Desirable:**  
- Usability: Design an intuitive interface for easy navigation by all users.  

**Luxury:**  
- Video Thumbnail Customization: To make video thumbnails more visually appealing and captivating for students, educators should be given the ability to customise them to make it look more appealing.  

## 2.4 Analysis and modelling of requirements

**Block Diagram:**  
Functional Requirements.

![img_3.png](Images/img_3.png)

Non Functional Requirements.

![img_4.png](Images/img_4.png)

![img_5.png](Images/img_5.png)

![img_8.png](Images/img_8.png)

![img_7.png](Images/img_7.png)

![img_9.png](Images/img_9.png)

![img_10.png](Images/img_10.png)

![img_11.png](Images/img_11.png)

![img_12.png](Images/img_12.png)

![img_13.png](Images/img_13.png)

![img_14.png](Images/img_14.png)

![img_15.png](Images/img_15.png)

![img_16.png](Images/img_16.png)

![img_17.png](Images/img_17.png)

![img_18.png](Images/img_18.png)

![img_19.png](Images/img_19.png)

![img_20.png](Images/img_20.png)

![img_21.png](Images/img_21.png)

![img_22.png](Images/img_22.png)

![img_23.png](Images/img_23.png)

![img_24.png](Images/img_24.png)

![img_25.png](Images/img_25.png)

![img_26.png](Images/img_26.png)

![img_27.png](Images/img_27.png)

![img_28.png](Images/img_28.png)

![img_29.png](Images/img_29.png)

![img_30.png](Images/img_30.png)

![img_31.png](Images/img_31.png)

![img_32.png](Images/img_32.png)

# 3. Prototype

Link to video demonstrating a prototype that should minimally show a sample user interface and example use of the intended final product. Discuss your engagement with creating the design and intended functionality. Here, you can reference your design documents as well as data preparation and planning.  

[Prototype Video Link](https://drive.google.com/file/d/1nkrZ0StZltL911u4iAYGadbkg7YzqEiz/view?usp=sharing)  

---

# 4. References

Include a list of cited in your text items (books, papers, websites, etc.). Use Harvard style for the purpose, or any other preferred standard referencing style.  

- W3Schools (2018). HTML Tutorial. [online] W3schools.com. Available at: https://www.w3schools.com/html/.  
- SourceCodester (2021). eLearning System using PHP/MySQLi DEMO. YouTube. Available at: https://www.youtube.com/watch?v=VwvNdPXOhqM [Accessed 15 Nov. 2021].  
- K, V. (2023). How do I make an horizontal navigation bar? [online] Stack Overflow. Available at: https://stackoverflow.com/questions/43591232/how-do-i-make-an-horizontal-navigation-bar [Accessed 15 Feb. 2024].  
- Web development module lecture recoding (first year, second semester module) [Video]. University of Westminster Blackboard.  
- Mr. Web Designer (2022). How To Make Login & Register Form With User & Admin Page Using HTML - CSS - PHP - MySQL Database. YouTube. Available at: https://www.youtube.com/watch?v=fC3j2U_UZrQ.  
- Hajji, A. (2015). File Upload in HTML. [online] www.youtube.com. Available at: https://www.youtube.com/watch?v=xhYnvAYjCmg [Accessed 15 Feb. 2024].  
- www.youtube.com. (n.d.). HTML Full Course - Build a Website Tutorial. [online] Available at: https://youtu.be/pQN-pnXPaVg?si=m-GubMyeT8gCLkOY [Accessed 15 Feb. 2024].  
- Andrew, M. (n.d.). 51: Upload Files and Images to Website in PHP | PHP Tutorial | Learn PHP Programming | Image Upload. [online] www.youtube.com. Available at: https://youtu.be/JaRq73y5MJk?si=xieOOmFsZjLo4evV [Accessed 15 Feb. 2024].  

---

# 5. Bibliography

Include here a list of general reading items. List the items in alphabetical order, using Harvard style to describe them.  

**Here's the bibliography in alphabetical order:**  

- Andrew, M. (n.d.). 51: Upload Files and Images to Website in PHP | PHP Tutorial | Learn PHP Programming | Image Upload. [online] www.youtube.com. Available at: https://youtu.be/JaRq73y5MJk?si=xieOOmFsZjLo4evV [Accessed 15 Feb. 2024].  
- Hajji, A. (2015). File Upload in HTML. [online] www.youtube.com. Available at: https://www.youtube.com/watch?v=xhYnvAYjCmg [Accessed 15 Feb. 2024].  
- K, V. (2023). How do I make an horizontal navigation bar? [online] Stack Overflow. Available at: https://stackoverflow.com/questions/43591232/how-do-i-make-an-horizontal-navigation-bar [Accessed 15 Feb. 2024].  
- Mr. Web Designer (2022). How To Make Login & Register Form With User & Admin Page Using HTML - CSS - PHP - MySQL Database. YouTube. Available at: https://www.youtube.com/watch?v=fC3j2U_UZrQ.  
- SourceCodester (2021). eLearning System using PHP/MySQLi DEMO. YouTube. Available at: https://www.youtube.com/watch?v=VwvNdPXOhqM [Accessed 15 Nov. 2021].  
- Web development module lecture recoding (first year, second semester module) [Video]. University of Westminster Blackboard.  
- W3Schools (2018). HTML Tutorial. [online] W3schools.com. Available at: https://www.w3schools.com/html/.  
- www.youtube.com. (n.d.). HTML Full Course - Build a Website Tutorial. [online] Available at: https://youtu.be/pQN-pnXPaVg?si=m-GubMyeT8gCLkOY [Accessed 15 Feb. 2024].  

# Surveys Results  

#### Below you can access the screenshot of the results from the surveys.

![img_33.png](Images/img_33.png)

![img_34.png](Images/img_34.png)

![img_35.png](Images/img_35.png)

![img_36.png](Images/img_36.png)

**Video to watch my prototype:**  
https://drive.google.com/file/d/1nkrZ0StZltL911u4iAYGadbkg7YzqEiz/view?usp=sharing  

