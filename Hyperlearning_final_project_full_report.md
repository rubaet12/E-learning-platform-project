# Final Project Report  

## E-learning Platform - Hyperlearning  

**Author:** Rubaet Mohammed  
**Date:** 09/05/2024  

# Document Scope

The purpose of this document is to describe and reflect on the processes that took place in developing the Final Project. Discuss any ethical issues associated with your project and describe the methodology that was adopted to develop its design, implementation and testing.  

All chapter word counts in this document are approximate and are not intended to be prescriptive.  

---

# Declaration

This report has been prepared based on my own work. Where other published and unpublished source materials have been used, these have been acknowledged in references.  

---

# Abstract
<!-- TOC -->
* [Final Project Report](#final-project-report-)
  * [E-learning Platform - Hyperlearning](#e-learning-platform---hyperlearning-)
* [Document Scope](#document-scope)
* [Declaration](#declaration)
* [Abstract](#abstract)
  * [Problem Statement and Project Aims:](#problem-statement-and-project-aims-)
  * [Methodology:](#methodology-)
  * [Main Results:](#main-results-)
  * [Conclusions and Observations:](#conclusions-and-observations-)
    * [Observations:](#observations-)
* [1. Introduction](#1-introduction)
  * [Problems and Statement - background problems I intend to solve](#problems-and-statement---background-problems-i-intend-to-solve)
    * [References:](#references-)
  * [1.2 Aims and Objectives](#12-aims-and-objectives)
    * [Goals](#goals-)
* [2. Background](#2-background)
  * [2.1 Literature survey](#21-literature-survey)
    * [Theme 1: The Impact of Gamification on Learner Engagement](#theme-1-the-impact-of-gamification-on-learner-engagement-)
    * [Theme 2: Technological Tools and Enhanced Participation](#theme-2-technological-tools-and-enhanced-participation-)
    * [Theme 3: Blended Learning and Its Contradictions](#theme-3-blended-learning-and-its-contradictions-)
  * [Conclusion](#conclusion-)
  * [References](#references--1)
  * [2.2 Review of projects / applications](#22-review-of-projects--applications-)
    * [Background Research on Existing E-Learning Projects](#background-research-on-existing-e-learning-projects-)
    * [Khan Academy: Detailed Evaluation](#khan-academy-detailed-evaluation-)
    * [Advantages:](#advantages)
    * [Disadvantages:](#disadvantages)
    * [Analytical Insight:](#analytical-insight)
  * [Coursera: Comprehensive Review](#coursera-comprehensive-review)
    * [Advantages:](#advantages-1)
    * [Disadvantages:](#disadvantages-1)
    * [Analytical Insight:](#analytical-insight-1)
  * [Moodle: In-Depth Evaluation](#moodle-in-depth-evaluation)
    * [Advantages:](#advantages-2)
    * [Disadvantages:](#disadvantages-2)
    * [Analytical Insight:](#analytical-insight-2)
  * [Technological Frameworks and Tools](#technological-frameworks-and-tools)
    * [Visual Aids & Diagrams:](#visual-aids--diagrams)
  * [Conclusion](#conclusion)
* [2.3 Review of tools, frameworks and techniques](#23-review-of-tools-frameworks-and-techniques)
    * [Comparison of Visual Studio Code vs. Notepad++](#comparison-of-visual-studio-code-vs-notepad)
    * [Features:](#features)
    * [Advantages:](#advantages-3)
    * [Disadvantages:](#disadvantages-3)
  * [Notepad++](#notepad)
    * [Features:](#features-1)
    * [Advantages:](#advantages-4)
    * [Disadvantages:](#disadvantages-4)
  * [Why Visual Studio Code was chosen for the e-learning platform](#why-visual-studio-code-was-chosen-for-the-e-learning-platform)
  * [Integration of Educational Insights and Research](#integration-of-educational-insights-and-research)
  * [Conclusion](#conclusion--1)
* [2. Legal, social and ethical issues](#2-legal-social-and-ethical-issues-)
    * [Concerns about legality and ethics](#concerns-about-legality-and-ethics-)
    * [Responsibility towards Society and Profession](#responsibility-towards-society-and-profession-)
    * [Security Measures](#security-measures-)
    * [Reflective Development](#reflective-development-)
* [4. Methodology](#4-methodology-)
    * [1. Analysis](#1-analysis-)
    * [2. Design](#2-design-)
    * [3. Implementation](#3-implementation-)
    * [4. Testing](#4-testing-)
    * [5. Deployment](#5-deployment-)
    * [6. Maintenance](#6-maintenance-)
  * [UX/UI Considerations](#uxui-considerations-)
  * [Testing Methodology](#testing-methodology-)
  * [Appropriateness of Waterfall Methodology](#appropriateness-of-waterfall-methodology-)
* [Project Timeline table](#project-timeline-table-)
      * [Gantt Chart](#gantt-chart-)
  * [5.Design](#5design)
    * [User Interface](#user-interface)
    * [Use case diagram](#use-case-diagram)
* [Use case Table explanation](#use-case-table-explanation)
  * [Interactions and Data Flows](#interactions-and-data-flows-)
    * [1. User](#1-user)
    * [2. Profile](#2-profile)
    * [3. Course](#3-course)
    * [4. Video](#4-video)
    * [5. Comment](#5-comment)
    * [6. Playlist](#6-playlist)
    * [7. Homework](#7-homework)
    * [8. ContactForm](#8-contactform)
* [Heuristic Table Explanation](#heuristic-table-explanation)
* [Finite State Machine Diagram](#finite-state-machine-diagram)
* [Overview of the Finite State Machine Diagram](#overview-of-the-finite-state-machine-diagram)
* [Algorithm Development for My E-Learning Platform](#algorithm-development-for-my-e-learning-platform)
* [6. Tools and Implementation](#6-tools-and-implementation-)
  * [6.1 Tools](#61-tools-)
  * [Skills Development](#skills-development-)
* [6.2 Implementation:](#62-implementation)
  * [6.2.1 Home Page:](#621-home-page)
  * [Main Code usage:](#main-code-usage)
    * [1. PHP Code:](#1-php-code)
* [Explanation](#explanation)
    * [2. HTML Code:](#2-html-code)
* [Explanation](#explanation-1)
* [Design References](#design-references)
  * [6.2.2 Login/Register Page:](#622-loginregister-page)
  * [Main Code usage:](#main-code-usage-1)
    * [1.PHP code(login):](#1php-codelogin)
      * [Explanation](#explanation-2)
  * [2.HTML code(login):](#2html-codelogin)
      * [Explanation](#explanation-3)
  * [3.PHP code(register):](#3php-coderegister)
    * [Explanation](#explanation-4)
  * [4. HTML code (register)](#4-html-code-register)
    * [Explanation](#explanation-5)
  * [6.2.3 Admin Dashboard Page:](#623-admin-dashboard-page)
    * [1.PHP code:](#1php-code)
    * [Explanation](#explanation-6)
  * [2. HTML code](#2-html-code-1)
    * [Explanation](#explanation-7)
  * [6.2.4 Courses Page](#624-courses-page)
  * [1.PHP code:](#1php-code-1)
    * [Explanation](#explanation-8)
  * [2.HTML code:](#2html-code)
    * [Explanation](#explanation-9)
  * [6.2.5 Videos Page:](#625-videos-page)
    * [PHP code:](#php-code)
    * [Explanation](#explanation-10)
  * [2. HTML code](#2-html-code-2)
    * [Explanation](#explanation-11)
  * [6.2.6 Comments Page:](#626-comments-page)
  * [1.PHP code:](#1php-code-2)
    * [Explanation:](#explanation-12)
  * [2.HTML code:](#2html-code-1)
    * [Explanation:](#explanation-13)
  * [6.2.7 Submission Page:](#627-submission-page)
  * [1 PHP Code:](#1-php-code-1)
    * [Explanation:](#explanation-14)
  * [2.HTML Code:](#2html-code-2)
    * [Explanation:](#explanation-15)
  * [6.2.8 Add Content Page:](#628-add-content-page)
    * [Explanation](#explanation-16)
    * [Video page code](#video-page-code)
  * [4. HTML Form](#4-html-form)
  * [5. Playlist Selection](#5-playlist-selection)
  * [6. JavaScript](#6-javascript)
  * [6.2.9 Add Playlist Page](#629-add-playlist-page)
    * [Explanation](#explanation-17)
* [5. HTML Form](#5-html-form)
  * [6. Display Feedback Messages](#6-display-feedback-messages)
  * [7. References](#7-references)
    * [Add playlist main code](#add-playlist-main-code)
    * [Update Content Code:](#update-content-code)
    * [Explanation](#explanation-18)
  * [Playlist main code:](#playlist-main-code)
  * [6.2.11 View Page:](#6211-view-page)
  * [View Page](#view-page)
  * [HTML and CSS for layout and styling.](#html-and-css-for-layout-and-styling)
  * [View Content Section](#view-content-section)
  * [User Comment selection](#user-comment-selection)
  * [6.2.12 Admin JS(Java Script):](#6212-admin-jsjava-script)
    * [Code Explanation:](#code-explanation)
  * [6.2.13 Admin CSS:](#6213-admin-css)
  * [Admin CSS](#admin-css)
  * [6.2.14 User Home Page:](#6214-user-home-page)
    * [Main Code Explanation:](#main-code-explanation)
  * [User Homepage](#user-homepage)
  * [Components](#components)
  * [User Login Status](#user-login-status)
  * [6.2.15 View Courses Page:](#6215-view-courses-page)
  * [View Courses selection](#view-courses-selection)
  * [View Courses selection Code.](#view-courses-selection-code)
  * [6.2.16 View Playlist Page:](#6216-view-playlist-page)
  * [Bookmark Database](#bookmark-database)
  * [Playlist Section](#playlist-section)
  * [Playlist Selection Code](#playlist-selection-code-)
  * [Select Thumbnail](#select-thumbnail-)
  * [Video container Section](#video-container-section)
  * [6.2.17 Watch Video Page:](#6217-watch-video-page)
  * [Editing Comment](#editing-comment-)
  * [Watch video function code](#watch-video-function-code-)
    * [References:](#references)
  * [6.2.18 Teacher’s Profiles Page:](#6218-teachers-profiles-page)
  * [Connect PHP](#connect-php)
  * [Video like](#video-like)
  * [Profile](#profile)
    * [References:](#references-1)
  * [6.2.19 Contact Page/Submission Page:](#6219-contact-pagesubmission-page)
  * [Database connect](#database-connect)
  * [Contact](#contact)
    * [References:](#references-2)
    * [6.2.20 Comments Code:](#6220-comments-code)
  * [Comments code](#comments-code)
  * [6.2.21 Search Teacher Code:](#6221-search-teacher-code)
  * [Search teacher name code](#search-teacher-name-code)
  * [6.2.22 User JS(Java Script);](#6222-user-jsjava-script)
  * [Video Active](#video-active)
    * [References:](#references-3)
  * [6.2.23 User CSS Code:](#6223-user-css-code)
  * [6.2.24 SQL Database File:](#6224-sql-database-file)
  * [7.Testing](#7testing-)
    * [Test Case](#test-case-)
  * [Black Box Testing](#black-box-testing)
  * [White Box Testing](#white-box-testing)
    * [Critical Assessment and Knowledge/Practice Contribution](#critical-assessment-and-knowledgepractice-contribution)
  * [7.2 Test methodology](#72-test-methodology)
    * [The Importance of Feedback Mechanisms](#the-importance-of-feedback-mechanisms)
    * [Prototyping and Iterative Testing](#prototyping-and-iterative-testing)
    * [Testing Result and Quality Assurance](#testing-result-and-quality-assurance)
    * [Knowledge Contribution and Practicality](#knowledge-contribution-and-practicality)
  * [8. Conclusions and reflections](#8-conclusions-and-reflections)
    * [Project Lifecycle and Methodology](#project-lifecycle-and-methodology)
    * [Application Functionality and User Experience](#application-functionality-and-user-experience)
    * [Technical Challenges and Solutions](#technical-challenges-and-solutions)
    * [Research Insights and Contributions](#research-insights-and-contributions)
    * [Strengths, Weaknesses, New Knowledge](#strengths-weaknesses-new-knowledge)
    * [Future Directions](#future-directions)
    * [Afterthoughts](#afterthoughts)
  * [9. References](#9-references)
<!-- TOC -->

## Problem Statement and Project Aims:  

All E-learning platforms that are adaptable, easily available in public and accessible everywhere are becoming more and more in demand as traditional face to face teaching approaches combine with digital tools and solutions. This enables them to meet a wide range of learning requirements in today's quickly changing educational environment as many youngsters have adapted the use of technology more and their reliance.  

Using a convenient way of teaching such as a web platform, my work targets the critical need to close the gap between instructors and students, enabling an easy, safe and friendly learning environment for both the teachers and the students. This is achieved by creating a comprehensive, safe, and easy navigable online learning environment through the creation of an e-learning website. I intend to provide students with worldwide resource access from home without the need for them to travel while enabling tutors to create and distribute educational content videos and study materials in an effective manner.  

I want to improve the entire educational experience by creating a collaborative and interactive learning environment where students can interact directly with the tutors, access video recordings, access revision materials; ask questions and receive individualised feedback from tutors. This will enable to create an efficient learning and teaching environment for both the teacher and the students.  

---

## Methodology:  

My project's methodology takes a broad approach, involving requirement gathering prototype creation, stakeholder analysis, and in-depth research. Using surveys and interviews I first identified the important stakeholders to consider such as teachers, students, and educational institutions. I have obtained their opinions and the feedback.  

To find out what they want from an e-learning platform, I have selected a total of 36 participants both the teachers and students that completed surveys using Google Forms. I have obtained crucial data displaying important characteristics required to understand and improve teaching and learning experiences. In order to gather more information, I have conducted in-depth phone interviews with 20 teachers.  

To make things simple to analyse, I have categorised project requirements into functional and non-functional aspects, prioritising them into essential, desirable, and luxury categories. In order to represent these criteria I have used a visual block diagram to easily view the functional requirement. Using this, I created the prototype.  

The main purpose of my prototype was to demonstrate important platform functions such as user registration and login, worksheet submission, video posting and access, and a commenting system for easy interactive feedback.  

---

## Main Results:  

I have used Canva web design template to create the prototype which displayed an easy to use interface, making it simple for users to navigate and interact with platform features.  

The Feedback that I've received from surveys and interviews highlighted the strong demand for video-based learning, interactive worksheets, and personalised feedback such as video commenting both for the teacher and the students to communicate. The feature allows tutors to upload content and students to access it and it is identified as crucial for achieving project goals.  

---

## Conclusions and Observations:  

My project shows that an e-learning platform satisfies the needs of both instructors and students. I discovered via research and development that there is a huge need for innovative teaching resources that facilitate interactive learning. The project's concept is backed by the prototype. I achieved all the required functionalities and I've received positive feedback from stakeholders.  

### Observations:  
My project demonstrates how making a learning website is easy to use and safe for the user. I've also made sure that it is very easy to use. I've implemented a search bar feature and recorded videos. This will help me to enable the creation of an outstanding educational system that helps students effectively both for students and the teachers.  

In conclusion, my project shows that online learning has the ability to change the education industry. My goal is to make learning better and bring together students and teachers from all around the world and create an excellent teaching environment for the teacher to teach.  

---

# 1. Introduction

My purpose for this project is to build an e-learning platform that supports the digital learning journey and fosters better experiences for teachers and students alike. I will do this by identifying the shortcomings of current systems in online education, rectifying them, then creating a fun-filled environment that is easy to use for both learners and instructors.  

In developing my platform, I am keen on using comment video features, which allow students to comment and like videos as well as homework upload features, where the teacher can upload supportive materials. This will ensure all users have a safe educational experience hence the need for robust safety measures coupled with a friendly design.  

Another objective is to make it easy for teachers to come up with teaching materials that can be shared across different channels. Therefore, what my platform primarily aims at is simplifying these processes so as to enhance effectiveness in online teaching while at the same time improving convenience for those who participate by making everything accessible anywhere anytime from home or any other location.  

---

## Problems and Statement - background problems I intend to solve

The rapid advancement in technology has led to the emergence of e-learning platforms worldwide following disruptions caused by COVID-19 among others. However, innovative student engagement still remains a challenge unlike traditional face-to-face classrooms.  

The multifaceted problem with student engagement in online learning environments includes low motivation levels, limited participation as well passive learning which arises due to impersonal nature of some conventional methods used within typical e-learning settings that disconnect learners from society around them. Hassan (2021) argues that this was even worsened during the pandemic when teachers globally had no choice but adapt quickly into full digital interactions with their pupils (Bhardwaj et al., 2021).  

Hyper Learning Platform seeks to address these challenges through deep integration algorithms capable of monitoring real-time emotions and interest level among learners towards specific subjects or topics being taught within any given period. Unlike other static video based systems it uses dynamic comments section interactive worksheets real-time quizzes etcetera which not only increases concentration but also provides instant feedback thus making learning more enjoyable.  

The problem is also compounded by lack of immediate feedback and adequate support in traditional e-learning environments. Student enquiry based response studies have indicated that rapid academic assistance significantly enhances educational outcomes (Shah & Barkas, 2018; Lee et al., 2019). Therefore modules directly incorporate ‘comments’ feature where students can post questions for prompt response from tutors thereby improving efficiency as well as emulating a supportive classroom atmosphere that exists between learners and teachers physically but missing out on digitally.  

The hard science and practicality of the Hyper Learning Platform is based on intense academic enquiry and works toward solving the known problems with current digital education tools. This system takes digital education closer to being more customised, interactive and adaptive by using sophisticated AI as well as machine learning techniques. In addition to tackling technical difficulties that come with developing an efficient e-learning environment; this project greatly impacts ongoing change in teaching methods.  

Significant advances in our understanding and application of digital education have been made possible by this project. Setting new standards for what is possible in e-learning, it shows how technology can be used to effectively replicate the interaction and engagement of in-person classes.  

### References:  

- Bhardwaj, P., Gupta, P.K., Panwar, H., Siddiqui, M.K., Morales-Menendez, R. and Bhaik, A. (2021). Application of Deep Learning on Student Engagement in e-learning environments. *Computers & Electrical Engineering*, 93, p.107277. doi:https://doi.org/10.1016/j.compeleceng.2021.107277.  
- K, H. (2023). *STUDENT ENGAGEMENT IN VIRTUAL CLASS ROOMS | Asian Journal of Allied Health Sciences*. journals.uol.edu.pk. [online] Available at: https://journals.uol.edu.pk/AJAHS/article/view/800 [Accessed 23 Apr. 2024].  
- Lee, J., Song, H.-D. and Hong, A. (2019). Exploring Factors, and Indicators for Measuring Students’ Sustainable Engagement in e-Learning. *Sustainability*, 11(4), p.985. doi:https://doi.org/10.3390/su11040985.  
- Shah, R.K. and Barkas, L.A. (2018). Analysing the impact of e-learning technology on students’ engagement, attendance and performance. *Research in Learning Technology*, 26(0). doi:https://doi.org/10.25304/rlt.v26.2070.  

---

## 1.2 Aims and Objectives

The primary focus of the Hyper Learning Platform is to change e-learning in a way that will better the relationship between students and teachers and improve accessibility to educational materials. As such, it seeks to solve common issues faced by learners including low engagement rates; lack of interaction between teachers and pupils as well as challenges with navigating through content. It also uses sophisticated digital tools together with user-based design so as to create an interesting, interactive online learning environment which can be accessed easily.  

### Goals  

My project has been divided into various objectives which are:  

1. **Interactive Content and Communication Tools:**  
   - *Aim:* Come up with strong interactive elements that will promote student participation while enabling effective communication between them and their instructors.  
   - *Steps:*  
     - Include a more advanced commenting system that allows for instant feedback, editing or deleting comments as well as discussions within course materials thus making it dynamic.  
     - Develop videos “like” feature among other educational contents so that teachers can get immediate response from learners.  

2. **Enhanced User Interface for Easy Navigation:**  
   - *Goal:* Design an interface that enables users to find courses quickly and access educational resources easily.  
   - *Steps:*  
     - Create a powerful search function which allows students to enter keywords or lecturers’ names when looking for different courses.  
     - Make sure the interface is user-friendly enough hence reducing barriers towards reaching learning materials.  

3. **Homework Management System:**  
   - *Objective:* Establish a smooth homework submission and review process supporting both students and teachers.  
   - *Steps:*  
     - Allow students to download, complete and upload homework directly on the platform.  
     - Allow students to understand the video, which will help them improve their ability to study.  

4. **Data Security and Privacy:**  
   - *Objective:* Protect all users’ security privacy using strict data protection methods.  
   - *Steps:*  
     - Use modern safety measures to ensure compliance with privacy standards while safeguarding personal information.  
     - Regularly update audit security features and maintain high level data protection.  

5. **Scalability and Flexibility:**  
   - *Objective:* Create a scalable flexible platform that can accommodate more users changing educational needs.  
   - *Steps:*  
     - Incorporate scalable cloud infrastructure ensure growth in number does not affect performance.  
     - Architectural design should be modular to allow for updates and integration of new features based on evolving education technologies.  

---

# 2. Background

Digital technologies have completely changed the education landscape, and e-learning platforms are now a major focus of both academic study and real-world innovation. This review of the literature survey looks at recent studies and applications pertaining to e-learning systems. Furthermore, it reviews frequently used technologies and tools for developing such systems and talks about current advances and issues in this field.  

## 2.1 Literature survey

### Theme 1: The Impact of Gamification on Learner Engagement  

Education has been transformed by the use of gamification as a technique, which makes use of game-like features to increase student motivation and involvement significantly. Studies conducted by Imed Bouchrika et al. (2019) shows that including points, badges or leaderboards within educational materials can greatly boost students’ interest in them. This study is consistent with another one done by M.A Alsubhi et al., 2020 who came up with a strong model for showing how various elements of games can be used strategically in order to enhance interaction among learners and deepen their learning experiences.  

However, on closely looking at these two investigations, we find that they both suffer from one main limitation; i.e., limited scope – only certain types of schools were considered during the research process hence it might not be applicable universally especially in other parts of the world having different contextual demands (Bouchrika et al., 2019; Alsubhi et al., 2020). Therefore although games may seem very effective there should still be some adjustments made while implementing them within different cultural settings so that no single approach becomes relevant to all individuals except those who live in specific regions where such methods have been tried before (Kurhila et al., 2004).  

In addition, there are debates among scholars about whether using game-based learning can always lead to improved academic results or not. For instance J. Silburn et.al (2012) argue that if clear pedagogical objectives are not integrated into gamified tasks then they will detract rather than add anything else to them thereby making education lose its integrity as an institution meant for passing knowledge from one generation unto another. Therefore teachers need to think deeply about what they want students to achieve through their lessons before introducing too much fun into classrooms lest it ends up being counterproductive towards attainment of desired educational goals (Silburn et.al., 2012).  

### Theme 2: Technological Tools and Enhanced Participation  

With the emergence of Information and Communication Technology (ICT) in e-learning, traditional teaching methods have significantly changed due to the increased interaction and participation it promotes. According to Noor Hida Natrah Aziz et al. (2020), there is strong evidence that specific ICT tools like interactive forums or real-time feedback systems greatly improve student engagement in e-learning. By doing so students become actively involved which creates a more collaborative educational setting thus enhancing knowledge acquisition.  

Nevertheless, the use of technology without considering its relevance within a particular context may not yield desired outcomes in terms of learning efficiency. In his study on virtual learning environments, Subhenur Latif (2016) argues that technological advancements should be aligned with instructional objectives failure to which they might serve as distractors even when they are meant to support learners’ attention. J. Silburn et.al (2012) further note that while gadgets can revolutionise instruction delivery methods their integration must be guided by sound pedagogical principles; otherwise this move will only lead to confusion among students by making learning process complex rather than simpler.  

### Theme 3: Blended Learning and Its Contradictions  

Integrated learning models combine digital and traditional educational methods and have been praised for being able to provide comprehensive learning experiences. In fact, Amanda P. Montgomery and Denyse V. Hayward (2015) provide a wealth of longitudinal evidence that supports the use of blended learning as a means of increasing student engagement while fostering deeper connections among learners themselves.  

According to their study, these systems allow for both in-person and online educational environments to seamlessly merge so as to improve flexibility in terms of where one can learn from as well as how it is accessed. Yet with all its promise for adaptability over longer periods of time, blended approaches do pose significant challenges in this regard too — which was found by Jaakko Kurhila et al., who noted that if not frequently updated with new content or teaching methods blended system could easily become outdated thereby reducing its effectiveness altogether (2004).  

This is especially problematic given rapidly changing educational technologies alongside students’ expectations about what learning should look like today. Moreover, there are some interesting points made by M. Nácher et al.; their research showed that although psychology has benefited greatly from blended learning – other disciplines have yet to explore its impacts on academic achievement.  

These studies indicate that although blended learning has potential, its implementation will not be successful unless discipline-specific needs are carefully taken into account and curriculum updates are made on a regular basis.  

---

## Conclusion  

According to the reviewed literature, gamification, technology integration, and blended learning strategies are important factors in creating e-learning environments that are effective and dynamic. Despite this, the combined effect of these investigations points out the requirement for customised methodologies that take into account diverse learner requirements and environments, thereby contesting the effectiveness of consistent educational frameworks.  

This study offers insights into current practices while also emphasising the need for adaptive learning platforms that can accommodate a student body that is becoming more diverse and international. Designing e-learning platforms that are both engaging and educationally sound is a complex task, as demonstrated by the contradictions and convergences observed in the literature.  

---

## References  

- Wills, G. (2021) (PDF) exploring the impact of gamification on student engagement and involvement with e-learning systems, gamification on student engagement within e-learning systems. Available at: https://www.researchgate.net/publication/334083351_Exploring_the_impact_of_gamification_on_student_engagement_and_involvement_with_e-learning_systems (Accessed: 01 April 2024).  
- Abdulaziz Alsubhi, M., Sahari, N. and Tengku Wook, T.S.M. (2020). A Conceptual Engagement Framework for Gamified E-Learning Platform Activities. *International Journal of Emerging Technologies in Learning (iJET)*, 15(22), p.4. doi:https://doi.org/10.3991/ijet.v15i22.15443.  
- Kwiatkowska, W. (2019). INTERACTIVITY OF E-LEARNING AND THE MOTIVATION OF LEARNERS. *E-learning: Unlocking the Gate to Education around the Globe*, BESEDA, J, ROHLÍKOVÁ, L., DUFFEK, V. (eds.). [online] Available at: https://www.academia.edu/43786127/INTERACTIVITY_OF_E_LEARNING_AND_THE_MOTIVATION_OF_LEARNERS [Accessed 21 Apr. 2024].  
- Montgomery, A.P., Hayward, D.V., Dunn, W., Carbonaro, M. and Amrhein, C.G. (2015). Blending for student engagement: Lessons learned for MOOCs and beyond. *Australasian Journal of Educational Technology*, 31(6). doi:https://doi.org/10.14742/ajet.1869.  
- Natrah Aziz, N.H., Haron, H. and Fathiyah Harun, A. (2020). ICT-supported for participatory engagement within E-learning community. *Indonesian Journal of Electrical Engineering and Computer Science*, 20(1), p.492. doi:https://doi.org/10.11591/ijeecs.v20.i1.pp492-499.  
- Silburn, J., Flack, M., Bridgeman, S. and Warwick, R. (2012). Embedded Academic Language and Learning support via an e-learning tool. *Journal of Academic Language and Learning*, [online] 6(3), pp.A36–A47. Available at: https://journal.aall.org.au/index.php/jall/article/view/191 [Accessed 21 Apr. 2024].  
- Latif, S. (2016). Learning Engagement in Virtual Environment. *International Journal of Computer Applications*, 148(11), pp.7–13. doi:https://doi.org/10.5120/ijca2016911289.  
- K. Sahu, P.D. (2016) Underlying factors of student engagement to ... - emerald insight, Underlying factors of student engagement to E-learning. Available at: https://www.emerald.com/insight/content/doi/10.1108/JRIT-09-2022-0058/full/pdf (Accessed: 21 April 2016).  
- Emerald.com. (2019). *Journal of Research in Innovative Teaching & Learning | Emerald Insight*. [online] Available at: https://www.emerald.com/insight/publication/issn/2397-7604.  
- Kurhila, J., Miettinen, M., Nokelainen, P. and Tirri, H. (n.d.). Enhancing the Sense of Other Learners in Student-Centred Web-Based Education. [online] Available at: https://citeseerx.ist.psu.edu/document?repid=rep1&type=pdf&doi=ef6284342879dc83d79d819aa0c453f2fee661da [Accessed 21 Apr. 2024].  
- Rivera-Mamani, G.F. (2024) (PDF) impact of modern technology in Education, *The Extent Implementation of Modern Technology and the Educational Imperatives for Teachers in Abu Dhabi*. Available at: https://www.researchgate.net/publication/325086709_Impact_of_modern_technology_in_education (Accessed: 21 April 2024).  

---

## 2.2 Review of projects / applications  

### Background Research on Existing E-Learning Projects  

This section is a detailed study of existing e-learning platforms. It describes their technological frameworks, functionalities, and educational methods. It also evaluates their pros and cons to draw lessons for designing a new generation advanced e-learning platform.  

### Khan Academy: Detailed Evaluation  

The Khan Academy: This site operates on a simple interface that is easy to use, particularly with its main mode of delivering knowledge being video tutorials. Apart from that, there are interactive exercises offered as additional materials for learners to work on after watching the videos so as to test their understanding of what was taught.  

![img_37.png](Images/img_37.png)

### Advantages:

1. **Vast amount of free content:** The website provides an extensive library covering many subjects across the curriculum at no charge – this is very important in ensuring inclusivity in education.  
2. **Self-paced learning:** Students have control over their own pace of learning which accommodates different speeds or styles adopted by various individuals especially those who may need more time than others or prefer faster ways of studying.  

### Disadvantages:

1. **Limited personalised learning features:** Although there are some adaptive exercises available on this platform, they may not be enough in order to achieve maximum individualised learning outcomes.  
2. **Scanty real-time interaction:** Lack of live teacher-student chats can affect engagement levels among students particularly those that thrive under close supervision with immediate response from instructors.  

### Analytical Insight:

While Khan Academy does democratise access to education, it may not be enough for all learners. It is too generalised and does not take into account those who need more interaction or personalization in their educational experience. In order to make the teaching more effective and foster deeper understanding among students, they must introduce advanced adaptive learning technologies and real-time interaction features that would allow for a more customised learning path thus making it possible for everyone to benefit from them.  

---

## Coursera: Comprehensive Review

**Technology Utilisation:**  
Coursera has partnered with universities across the globe to offer structured courses through its Learning Management System (LMS). These courses are delivered via video lectures which are of high quality as well as assignments that have been peer reviewed coupled with community discussion forums thereby creating an online classroom atmosphere. The integration ensures that there is smooth transition between different stages of education just like what happens in traditional university courses.  

![img_38.png](Images/img_38.png)

### Advantages:

- **Accreditation and Certification:** One thing that makes Coursera unique is that they provide certificates from prestigious universities worldwide whose courses have been accredited hence can be recognized by employers anywhere in the world.  
- **Wide Range of Disciplines:** They cover many subjects ranging from computer science up to art history so as to accommodate every individual’s interest towards learning besides helping them grow personally or professionally.  

### Disadvantages:

- **Cost Barriers:** Although some courses are offered free on this platform; most valuable content such as those which give certifications require one to pay thus making it expensive especially for people living under poverty line who cannot afford paying for such things because even if they could do so then still might not get much out of them due lack knowledge shown by low grades achieved during exams taken after completion.  

### Analytical Insight:

For the record Coursera is an online education platform where anyone can take courses from top universities but it should also be noted that their model lays emphasis on certification which improves resumes and helps learners advance in their careers. However, pricing strategy used by Coursera restricts accessibility and this might contradict with the idea of making education available for all over the world through internet. Also they should come up with other ways like inclusive pricing or scholarships so that many more people can benefit from these courses even if they do not have much money because good quality education must not be privilege for few but rather right everybody deserves.  

---

## Moodle: In-Depth Evaluation

**Technological Use:**  
Moodle is known for having a strong open-source Learning Management System (LMS) architecture. This means that it can be customised in many ways by teachers and schools using plugins or other community contributions. The program also has modularity built into its design so users can modify the interface or features to fit different educational needs.  

![img_39.png](Images/img_39.png)

### Advantages:

- **Flexibility:** Being an open-source software, Moodle allows for more customization than any other LMS on the market; this makes it possible to integrate unique teaching tools and resources that enhance learning.  
- **Variety of Uses in Education:** It supports a wide range of educational activities, from simple resource sharing and assignments to complex quizzes and collaborative projects — thus catering for various teaching methods and learners’ needs.  

### Disadvantages:

- **Steep Learning Curve:** Because of its many features, some users without technical expertise may find Moodle difficult to use at first glance; however, once they get used to it they love how much control they have over the system.  
- **Complex Backend & Maintenance Requirements:** Setting up and optimising such complex systems like Moodle requires constant upgrading which creates heavy workload especially in large organisations where there are hundreds or even thousands of courses running constantly throughout the year.  
- **Lack of official support channels:** Users often have to rely on forums or third-party support for troubleshooting issues, which may result in inconsistent user experiences based on quality/availability-of-service providers.  

### Analytical Insight:

While adaptability is a strength when designing personalised learning environments with Moodle, this can also create challenges due to its steepness along with backend requirements necessary all throughout an institution’s adoption process. Therefore, striking balance between both worlds is necessary so that high flexibility does not become too complicated for use. A simplified configuration would allow educational establishments to configure their settings easily while maintaining most functions within current versions thereby making them accessible even to those lacking IT personnel apart from streamlining administrative tasks.  

---

## Technological Frameworks and Tools

- **Adaptive Learning Algorithms** – This proposal will incorporate more advanced adaptive algorithms than what is currently offered in platforms such as Coursera so as to further enhance individualised learning based on performance.  
- **Gamification Techniques** – While Khan Academy uses basic gamification, the suggested system shall have more elaborate features which aim at significantly increasing engagement levels among learners while keeping them motivated throughout their learning process.  
- **Interactive Learning Tools** – Genuine real-time communication tools are not adequately used by existing systems; hence this platform will include live quizzes, interactive discussions and instant feedback among other features that foster active participation during lessons thereby creating an atmosphere where students feel part of a community.  

### Visual Aids & Diagrams:

- System Architecture diagrams and user flow charts can be used to demonstrate how various advanced technologies are integrated into the proposed platform.  
- Comparative feature charts may be employed to show improvements in interactivity, personalization and accessibility vis-à-vis current platforms.  

---

## Conclusion

The critical appraisal of e-learning platforms has exposed gaps in personalisation, interactivity and accessibility; thus by addressing these shortfalls the proponent seeks to transform online education into something more customised, engaging and inclusive. Through this evaluation we not only benchmark against what exists but also set new standards for digital educational provision that can cater for diverse global student populations effectively.  

---

# 2.3 Review of tools, frameworks and techniques

### Comparison of Visual Studio Code vs. Notepad++

**Visual Studio Code (VS Code):**  
An advanced code editor that offers an extensive set of features, making it almost as powerful as an Integrated Development Environment (IDE). Its primary strengths lie in its integrated Git control, IntelliSense for advanced code completion, debugging support, and a vast marketplace for extensions.  

![img_40.png](Images/img_40.png)

### Features:

1. **Integrated Git Control:** With its built-in Git support, developers can manage version control directly within the editor in VS Code.  

2. **IntelliSense:** There is an option called ‘IntelliSense’ in Visual Studio Code which helps complete your code faster by suggesting names of variables, properties and functions as you type.  

3. **Support for Debugging:** Debugging is a very crucial part of the development process and it becomes even more important when dealing with complex codes or large projects; that’s why debuggers are necessary. Therefore, Visual Studio Code offers powerful debugging capabilities which include – breakpoints, call stack navigation, etc.  

4. **Large Number of Extensions Available on Marketplace:** The Visual Studio Code Marketplace has thousands of free & paid plug-ins/extensions to choose from; covering almost every language and framework under the sun.  

---

### Advantages:

1. **Flexibility:** Supports many languages and frameworks hence suitable for creating all types of web applications.  

![img_41.png](Images/img_41.png)

2. **Immediate Response (Live Server):** This feature allows seeing changes instantly in a browser so you do not have to save then refresh your page all the time, which leads to fast feedback loops especially during development cycles.  

3. **Advanced Debugging Tools:** These integrated into Visual Studio Code assist greatly with troubleshooting thus saving time while boosting efficiency levels at the same moment.  

---

### Disadvantages:

1. **Resources:** VS Code might consume more system resources such as CPU usage or RAM utilisation if too many extensions are installed on lower-end machines.  

2. **Steeper Learning Curve:** Beginners may find it difficult getting used to navigating through multiple menus due to its vastness (Notepad++ vs Visual Studio Code).  

---

## Notepad++

On the other hand, Notepad++ is a lightweight text editor primarily designed for simple scripting tasks:  

![img_42.png](Images/img_42.png)

### Features:

1. **Syntax Highlighting:** Provides syntax highlighting for various programming languages making them easier to read and understand.  

2. **Code Folding:** Helps collapse sections of codes making it less bulky when scrolling up or down large files containing hundreds of lines of code.  

3. **Limited Plugins:** Although not as much as Visual Studio Code, there are a handful of plugins which can be used to extend Notepad++ functionality further than what it currently offers.  

---

### Advantages:

1. **Lightweight:** Notepad++ does not consume much system resources thus making it ideal for fast processing small scripts or plain text editing tasks.  

2. **Easy to Use:** The simplicity involved while working with this software makes beginners quickly understand coding basics hence increasing efficiency especially when doing simple tasks.  

---

### Disadvantages:

1. **Lack of Features for Web Development:** Missing advanced completion, real-time error checking and debugging support. (Notepad++ vs Visual Studio Code).  

2. **Poor Web Development Support:** For projects that involve extensive testing and frequent updates, it lacks live server integration and other modern features that developers often require.  

---

## Why Visual Studio Code was chosen for the e-learning platform

There were several reasons why I chose Visual Studio Code rather than Notepad++ during my e-learning platform creation process:  

- **Advanced Development Features:** Visual Studio Code has more comprehensive coding tools and debugging support which are necessary in order to develop interactive robust web applications such as an e-learning system. These capabilities enabled me to view errors easily so that I could debug quickly therefore reducing the time taken from writing codes through testing them up until managing changes.  

- **Extension Support:** Having various extensions in Visual Studio Code allowed me to make my development environment a lot more personalised. In particular, I made use of the Live Server extension which lets me see the changes on the website every time I run the application. This was really useful when frequently reviewing and tinkering with the CSS page designs for the front-end, such as borders or layout changes. For example, if I saw that the submission button function was too small and unreadable, Live Server helped me quickly detect these issues in real-time and fix them fast enough. So this instant feedback loop tremendously increased my productivity while ensuring that UI elements were functional and visually appealing at the same time.  

These qualities in Visual Studio Code gave me the tools I needed to build a flexible and functional e-learning platform while facing its complicated nature.  

---

## Integration of Educational Insights and Research

By leveraging my experience as a teacher, coupled with extensive study, I created an e-learning system that is easy for both students and teachers to use. This is an educational platform created to solve current education problems and prepare for future ones as well. My goal was to create a user-friendly software that will improve learning experiences while also anticipating changes in education through combining hands-on teaching practice with thorough investigation.  

My e-learning journey started when tutoring different students both on a face-to-face basis and online. What struck me most was how deeply they enjoyed learning through videos and interaction mostly by commenting on these videos. Practice tests were also very helpful in improving their performance. From here I knew we needed a variety of ways students can learn, hence decided to include features like video uploads for teachers to easily share lessons and worksheet uploads for students’ practice purposes. They can watch the videos, complete worksheets, then submit their homework besides commenting where necessary so that they receive regular feedback from teachers.  

![img_43.png](Images/img_43.png)

![img_44.png](Images/img_44.png)

![img_45.png](Images/img_45.png)

![img_46.png](Images/img_46.png)

To find out what users want in an e-learning platform, I conducted a survey using Google Forms which had 36 respondents including both students and teachers because it’s easy to use as well as efficient for collecting data. The results showed high involvement with such systems with 75% of the educators saying they use them frequently while 91.2% admitted that their application is widespread among learners thus underscoring their importance in contemporary education settings. Several preferences came out from different people: 37.1% liked worksheet functionality because it helps them practise more often while revising what has been covered whereas 42.9% preferred video content due to engagement created during learning sessions through such media materials. Interestingly enough, up to 97.1% expressed optimism about our proposed features showing there is high demand for these kinds of innovations and thereby giving a solid basis to customise the app according to real-life requirements of both students and educators.  

In addition to the survey, I had conversations with 20 tutors over the phone. These discussions shed light on what teachers need such as better ways of organising assignments and interactive video lessons that can be done at home or in class. One thing all of them said was important is being able to upload videos and worksheets separately as well as having a comment feature for interactive feedback which they want more often from their students. They also stressed how crucial it is for them (teachers) to get regular feedback from learners hence marking works through continuous tests would make teaching better. This made me include a comment feature per each video on our platform so that teachers can easily interact with students thereby assessing their progress effectively.  

During my research, I ensured that privacy rules were followed strictly by keeping information confidential where necessary and getting consent from everyone involved in any way. Therefore, every piece of data which I collected or looked into was treated with utmost regard for personal privacy rights.  

The information I have received from the survey and talking to tutors has been extremely useful in creating my e-learning platform. What I discovered was that people love learning through videos and want many different ways to practise what they have learned as well as test themselves on it. The reason why I am so committed to this approach is because if any system is designed with the end user in mind then not only will it work for them but also exceed their expectations of what should be possible. In addition, such features include a quick search bar which allows learners to find teachers’ profiles by name thus making it easier for them to access their assignments and classes; therefore students will be able to navigate more often around the site since they can easily look-up their teachers’ accounts.  

---

## Conclusion  

To create the Hyper Learning Platform, I utilised Visual Studio Code with a few extensions such as Live Server to make it more powerful and flexible. This decision made my workflow faster and helped me to make the platform more user-friendly and visually attractive. With the Live Server extension, I could see all changes immediately due to its ability to show real-time preview which enabled me to optimise the design process by quick iterations. In addition, VS Code allowed me to take advantage of rich capabilities for tooling or customising that are necessary when building any sophisticated functional e-learning solution for people at various levels of computer literacy.  

---

# 2. Legal, social and ethical issues  

### Concerns about legality and ethics  

In order to adhere with the General Data Protection Regulation (GDPR), I followed it strictly by dealing with user’s personal information fairly, legally, and transparently. Inclusive design is important for this ethical issue because it ensures that all users can access any content they want from a diverse selection of people; therefore, digital inclusion principles should be observed.  

### Responsibility towards Society and Profession  

To create an environment which is safe as well as conducive to learning, I adopted various strong measures that would discourage harassment while encouraging culturally sensitive materials development. Secondly, while ensuring accuracy in content creation at all times within professional standards this implies going beyond what may be expected so far as pedagogical effectiveness or quality assurance processes are concerned should not be compromised upon during educational material preparation for use in different learning contexts.  

### Security Measures  

What I did was addressing security through encryption among other things; thus there were protocols put in place like secure authentication mechanisms coupled with regular security audits being carried out so that data breaches can be prevented besides unauthorised access gaining into the system which could compromise its integrity alongside user privacy.  

### Reflective Development  

My approach has been reflexive throughout the development process. This means that my decisions on how best to handle information received from users or even interact with them were weighed against legal requirements as well as ethical considerations thereby aligning these two aspects where possible without losing sight of one another just in case anything went wrong. Such a reflective practice helped improve compliance levels besides further strengthening commitment towards setting high standards for teaching resources based on educational needs analysis.  

In summary, these aspects were integrated into each stage starting from reflecting on design up till deployment thereby meeting more than what is stipulated by law but advancing safety consciousness within digital education spaces too. Such a comprehensive method demonstrates my strong dedication towards maintaining professionalism while working on such programs hence showing deep respect for responsible online practices among educators at large.  

---

# 4. Methodology  

To address each phase of the project lifecycle from start to finish, a structured **Waterfall methodology** was employed in the development process of Hyper Learning Platform. This part explains what were the stages implemented, the methodologies that were taken and the techniques used in its development; it also includes some design and implementation considerations of this particular project as well as testing methods employed such as UX/UI considerations and testing methodologies applied.  

![img_47.png](Images/img_47.png)

For this project, a linear sequential approach based on clearly defined goals and requirements was provided by using **Waterfall methodology**, which made it ideal because it ensured systematic progress through each following stage by completing one phase before another begins thus reducing risks associated with scope creep. Here are those steps:  

---

### 1. Analysis  
The initial phase involved detailed analysis of user requirements together with educational context for which this system has been designed. This step laid the foundation through identification of core functionalities required as well as specific user needs targeted by such a platform.  

### 2. Design  
During this phase, system architecture and database schema were formulated in addition to initial UX/UI designs where technical framework creation was emphasised while at the same time making sure that an interface is intuitive enough so that people can easily interact with it hence making them feel friendly towards using it.  

### 3. Implementation  
In this stage, actual coding took place where both front-end and back-end components were developed concurrently while referring back to design specifications continuously for consistency across the entire system integration purposes.  

### 4. Testing  
At this level, rigorous testing procedures were done including unit tests for individual parts or units; white-box tests which checked internal operations against design specification, among other things like finding bugs before deployment.  

### 5. Deployment  
After being thoroughly tested out, the deployment phase began whereby live servers were set up then released initially to users so as they could start using it; here is when development turned into real-world application.  

### 6. Maintenance  
After deployment, the post-deployment maintenance phase focused more on support once live — such as upgrades based on feedback received from users plus new educational needs arising over time so as to keep it relevant.  

---

## UX/UI Considerations  

During the design phase, **User Experience (UX)** and **User Interface (UI)** were given priority. Apart from being aesthetically pleasing, the platform had to be designed in such a way that it worked efficiently too. Responsive design was applied to accommodate different devices as well as screen sizes; also navigational elements were taken into account with an aim of enabling easy access throughout without much complexity or confusion.  

---

## Testing Methodology  

The methodology used for testing was broad-based, encompassing both black-box and white-box testing approaches meant to cover all areas of functionality and performance:  

- **Unit Testing:** Conducted to test individual units of code for functionality, particularly focusing on backend components like database interactions and user authentication modules.  
- **White Box Testing:** Applied mostly on algorithmic functions within the system ensuring accuracy together with efficiency by testing through every possible logic path.  
- **User Acceptance Testing (UAT):** Conducted using real users to verify whether the system met their needs; this step played a key role in validating UI usability and overall user experience.  

---

## Appropriateness of Waterfall Methodology  

Its requirements were clearly defined and did not change, which is why this project was most appropriate for the Waterfall methodology. In every step, this linear method allowed for being scrupulous about details so that good results were achieved before going to the next phase. Moreover, it encouraged complete documentation, thus aiding in keeping things clear during all stages of a project’s life cycle of a project’s life cycle for this reason too.  

# Project Timeline table 
| Month  | Task                             | Start Date | End Date | Duration | Description                                                                 |
|--------|----------------------------------|------------|----------|----------|-----------------------------------------------------------------------------|
| Oct-23 | Project Start & Initial Meeting  | 1-Oct      | 1-Oct    | 1 day    | Discussion on project scope, objectives, and initial planning.              |
| Oct-23 | Requirement Gathering            | 2-Oct      | 22-Oct   | 3 weeks  | Collect detailed requirements from potential users and stakeholders.        |
| Nov-23 | System Design                    | 1-Nov      | 14-Nov   | 2 weeks  | Finalise overall system architecture, database schema, and user interface design. |
| Nov-23 | Front-end Development Starts     | 15-Nov     | 20-Dec   | 2 weeks  | Begin development of core UI elements such as the main homepage and user dashboards. |
| Dec-23 | Register / Log In Development    | 1-Dec      | 20-Dec   | 20 days  | Extended development and testing of user registration and login functionality. |
| Dec-23 | Google Form Survey and Interviews| 12-Dec     | 15-Dec   | 4 days   | Conducting a survey and interviews with tutors and students to gather additional insights. |
| Dec-23 | View / Edit Profile Development  | 21-Dec     | 10-Jan   | 21 days  | Extended implementing and integrating profile viewing and editing capabilities. |
| Jan-24 | Regular Reviews and Feedback     | 7-Jan      | 7-Jan    | 1 day    | Email communication for progress review and feedback incorporation.         |
| Jan-24 | Course Management Features       | 11-Jan     | 31-Jan   | 21 days  | Development of course creation, editing, deleting, material uploading, and submission system. |
| Feb-24 | View Courses Development         | 1-Feb      | 7-Feb    | 7 days   | Developing functionality to browse and view courses.                        |
| Feb-24 | Interactive Content Features     | 8-Feb      | 22-Feb   | 15 days  | Development of interactive content features like videos, comments, and managing comments. |
| Feb-24 | Save Playlist Development        | 23-Feb     | 28-Feb   | 6 days   | Implementation of functionality to save and manage playlists.               |
| Mar-24 | Additional User Features         | 1-Mar      | 15-Mar   | 15 days  | Implementation of additional user features such as Contact Us page, receiving homework, etc. |
| Mar-24 | Back-end Development Completes   | 16-Mar     | 10-Apr   | 26 days  | Completing the development of server-side logic, database interactions, and data integration. |
| Mar-24 | Project Integration & Initial Testing | 16-Mar | 5-Apr    | 21 days  | Integration of all components and start of thorough testing for initial integration and validation. |
| Mar-24 | Regular Reviews and Feedback     | 22-Mar     | 22-Mar   | 1 day    | Email communication for progress review and feedback incorporation.         |
| Apr-24 | Comprehensive Testing Phase      | 6-Apr      | 21-Apr   | 16 days  | Detailed testing phase including UI testing, functional testing, and security and performance tests. |

#### Gantt Chart 

![img_48.png](Images/img_48.png)

## 5.Design
### User Interface

![img_49.png](Images/img_49.png)

The user login and registration options are shown in this screenshot of the homepage user interface. These options are contained within two orange buttons, which allow students to either log in or register. Additionally, this option for students is placed at the center of the page to increase visibility. There is also a separate login option for teachers, which makes the interface more inclusive. This design strategy ensures that not only can people easily see what they need to do but also that it is accessible so they will engage more with it as well as have a better experience using the system.

![img_50.png](Images/img_50.png)

In order to get more teachers and students involved with Hyperlearning, the 'About Us' page has been designed for use in increasing website traffic and promoting greater staff and student participation. Furthermore, there is an orange button labelled "See Your Courses" that when clicked displays all offered courses. This shows a variety of different types of learning opportunities for learners which helps Teachers understand what kind of service we want and our standards too . Therefore this feature aims at attracting users while at the same time encouraging them to sign up, create accounts and interact with the platform.

![img_51.png](Images/img_51.png)

The screenshot depicts the ‘Explore’ page of the platform, which can be accessed by choosing ‘Courses’ from the main dashboard or visiting the ‘About’ page and clicking on ‘Explore Courses’. Course listings are displayed on this page, each featuring the name of the teacher who took it up, date it was created and an attractive thumbnail image. These elements make courses more visually appealing and accessible to students who may be interested in engaging with content provided by teachers.
For ease of navigation and comprehension, courses are organised by teachers in HyperLearning's Explore section. As seen below each teacher can offer multiple courses hence having one folder per course may cause confusion so instead there should be separate folders for each teacher's offerings . Each showcased course is conducted by one of two teachers; one specialises in teaching maths & chess while another excels in boxing. Therefore, it was necessary to split them up like this so that students can easily tell which course is for who. Additionally, an orange "View Courses" button has been included which lets users dig deeper into the courses and start learning.

![img_52.png](Images/img_52.png)

This screenshot displays the interface that appears when 'View Course' is selected from a teacher's folder. It shows the name of the teacher as well as the date on which the course was created prominently, along with a list of playlist videos. This layout provides users with key information about the course and makes its content easy to access.

![img_53.png](Images/img_53.png)

I have extensively tested both video and audio quality in this screenshot. I have also included a "View Homework" option. This allows people who haven't logged in or registered to see homework materials, but they cannot comment on videos unless they're logged in as a student . The idea behind having a "View Homework" feature is to let new potential users gauge the quality of our homeworks so that we can get more traffic growth . Note: unregistered users or those not logged in as students cannot like videos or leave comments.

![img_54.png](Images/img_54.png)

In this picture, we are looking at the teacher page of the platform. Here users can click an orange button that says “Get Started” to sign up as a tutor or log in if they already have an account. There is also a list of teachers shown on the page to increase visibility and accessibility. In case students know who they want to learn from, there is a search bar right up front for them to type in the name of their desired teacher for quick access. To help students gauge teachers’ qualifications and involvement on the platform, the page includes statistics such as “Total Courses”, “Total Videos”, “Total Likes”, and “Total Comments”. These numbers represent how active each teacher has been so far along with how well received they were by their students which should make it easier for learners to choose someone suitable while making the site more attractive and user friendly.

![img_55.png](Images/img_55.png)

This is the ‘Contact Us’ page where students have fields to input their name, email address, phone number etc., as well as select which teacher they would like their homework assigned to if applicable. They can also type messages explaining what kind of assistance they need with homework etc., before clicking an orange bar that will submit it all over to the chosen teacher for grading or review or whatever else might be necessary depending on context once again improving communication between student and teacher thus enhancing the educational process further.

![img_56.png](Images/img_56.png)
![img_57.png](Images/img_57.png)

This is login/register page where users must enter username/password combinations into boxes provided then press the orange button underneath either saying ‘Login’ or ‘Register’. If a student does not check the next confirming password field during the registration process, the system will not accept submission but instead return an error message stating “Passwords do not match.” For security reasons passwords are encrypted so that nobody including yourself can see them being entered; once again this feature was added with intention making site more secure but still usable even if person has no idea what their own password is at any given moment (such as when logging in from public computer) and also to prevent potential hacking attempts where someone gains access simply because they watched you type it in. If a wrong username/password is entered, a pop up appears saying “Incorrect username or password” as seen on screenshot 4 signifying that this indeed was an intentional decision meant to increase safety measures taken by the site towards user accounts security.

![img_58.png](Images/img_58.png)

The teacher registration page is shown in this screenshot, which looks quite similar to the student registration interface. The only thing that differentiates it from the rest of the page is its profession – selecting options for teachers. The other features are just like those of students’ pages hence ensuring a consistent experience across different types of users.

![img_59.png](Images/img_59.png)

This is the profile page for students where they can like videos, comment on them and save pages. These facilities enable learners to organise their courses in a way that makes it easy for them to learn through such an environment which is easy to navigate as well as exciting.

![img_60.png](Images/img_60.png)

This is a profile page for teachers where they can view stats such as total playlists, total videos, total likes and total comments. Teachers are also allowed to update their profiles which then makes the teaching environment easy, effective and efficient.. In updating profile when one presses on 'teachers can change password names profession update'. With this feature teachers can always keep themselves updated about their students in case there are career changes or changes in teaching style or if they would want to shift from one course to another course and same with students.

![img_61.png](Images/img_61.png)

![img_62.png](Images/img_62.png)

Here we have what is referred to as the ‘Course’ section in the navigation bar at the top left corner; it enables creation management courses by teachers who may be having many of them organised into folders usually. Each folder can either be active or inactive marked depending on when the teacher plans to use it next during his lesson planning thus saving time on unnecessary preparations beforehand while still enhancing teaching efficiency . A teacher activates visibility towards students when the right time reaches .

Every course folder provides an opportunity for uploading videos without any limits so long as the teacher keeps creating more courses . They can also manage contents within these folders flexibly by adding new ones , editing existing or deleting them altogether thus making materials dynamic enough so that they suit current needs objectives during teaching.

There’s also a ‘video thumbnail’ option that allows teachers to upload images for each video which enhances visual attraction hence making videos more attractive thus enhancing education engagement among students ultimately leading to increased viewership of such materials.

![img_63.png](Images/img_63.png)

Teachers have the ability to create a folder easily and within that folder upload videos as shown in this screenshot

![img_64.png](Images/img_64.png)

In this section, teachers are able to see what the students have said in their comments and the date on which they made them. Teachers also can remove any comment that they want to eliminate. There is an indication that states which video each comment belongs with. This feature of commenting is vital for teachers’ feedback gathering, because it helps them know how to make things more engaging or enjoyable not only for themselves but also for their pupils, who will thus be encouraged to participate actively by asking questions and leaving feedback on every video even as they watch new ones which their teachers continuously strive at improving delivery methods through. A teacher may delete any inappropriate student comments to maintain respectful and good order within the educational environment while preventing disturbances among learners.

![img_65.png](Images/img_65.png)

This part allows viewing all student messages along with comments. In addition, by pushing the orange “View Submission” button one can access student submissions too. Teachers can thus review messages sent by students which would enable them to offer better support and guidance in a more efficient manner. Better content can be created and educational experience enhanced based on responses from students thereby making learning environment conducive to growth through continuous improvement efforts by educators driven by the desire for personal excellence coupled with genuine care towards those entrusted under their charge; such measures should however not stifle creativity among learners nor discourage risk taking among teachers themselves

### Use case diagram

![img_66.png](Images/img_66.png)

# Use case Table explanation

| Interaction                | Description                                                                 | Actor            | Flow of Events                                                                 |
|----------------------------|-----------------------------------------------------------------------------|------------------|--------------------------------------------------------------------------------|
| Register / Log In          | Provides access for users to enter or register into the system.             | Student, Teacher | Choose Log In/Register. Enter details. Access platform.                        |
| View / Edit Profile        | Allows users to update or modify their personal and login information.      | Student, Teacher | Navigate to profile. Make changes. Save updates.                               |
| View Courses               | Users can browse through the list of available courses.                     | Student          | Go to course listing. Browse through courses.                                  |
| Like Videos                | Students can interact with video content by liking them.                    | Student          | View video. Like the video to interact.                                        |
| Comment on Videos          | Enables students to discuss and leave comments on videos.                   | Student          | Watch video. Leave comments.                                                   |
| View and Delete Comments   | Students and teachers can moderate their own comments.                       | Student, Teacher | View comments. Delete inappropriate or unwanted comments.                      |
| Save Playlist              | Students can save videos or courses in a personalised playlist for easy access. | Student       | Select videos/courses. Save to playlist.                                       |
| Contact Us Page            | A feature for students and teachers to make inquiries or requests through a dedicated contact form. | Student, Teacher | Navigate to Contact Us. Fill out and submit form.                              |
| Receive Homework           | Students receive assignments, while teachers collect submissions.           | Student, Teacher | Teachers send homework. Students access and receive homework.                  |
| Create / Edit / Delete Courses | Teachers manage course contents, creating new or updating/deleting existing courses. | Teacher    | Access course management. Add/Edit/Delete course content.                      |
| Upload Course Materials    | Teachers can add supplementary materials to courses, enhancing educational content. | Teacher       | Select course. Upload materials.                                               |
| Submission                 | Teachers handle the submission of assignments and feedback.                 | Teacher          | Review submissions. Provide feedback.                                          |
| Update Personal Information | Users can include updates to their personal information as part of their profile management. | Student, Teacher | Access profile update section. Edit personal info. Save changes.               |

![img_67.png](Images/img_67.png)

To compare students’ and teachers’ roles in an e-learning system, I used a Venn diagram. A Venn diagram is a visual representation that shows the similarities as well as differences between two sets or groups of things. It helps us see what is unique about each group and what they have in common with each other too. This kind of representation clarifies who can do what on the platform more than any other method could do. So by indicating these functions using the approach mentioned above, it brings out organisational relationships within this system since various educational needs are met through such structures thereby enhancing communication among different users.

![img_68.png](Images/img_68.png)

I used this context diagram in my project. This chart is important for organising visually the various features which constitute the structure of a system as well as indicating their interconnections. One way that I do this is by showing how students, tutors and general users relate with each other through such processes like viewing educational materials or managing them; submitting homework assignments for assessment purposes among others need comments to be communicated upon. It therefore ensures that all stakeholders share common knowledge on operational mechanics thereby fostering targeted enhancements while troubleshooting too. Furthermore, it communicates well about what the system does to developers who are new in it so that they can work together with educational administrators towards achieving their goals in education.  

## Interactions and Data Flows  

- **From Student to Hyperlearning:**  
  - Submit Homework: Students are able to upload their completed assignments for evaluation.  
  - Comment: Students can write comments,  
  - View Material: Students request to view homework.  
  - Display Material: The system shows homework material to the student for viewing.  
  - Accept Homework Submission: The system allows students to submit their homework.  

- **From Hyperlearning to Tutor:**  
  - Upload Materials: Teachers upload educational materials for students to access it.  
  - Accept Materials: The system confirms the successful upload.  
  - View Homework: Tutors can review submitted homework.  
  - Display Homework: The system displays all the submitted homework for the teacher to assess it.  

- **From Tutor to Hyperlearning:**  
  - Deletes/Edit Comment: Tutors have the capability to remove comments made by users.  
  - Accepts Comments: The system handles and stores comments made on course video.  

- **From User to Hyperlearning:**  
  - Homework: This line illustrates that users can interact with homework-related functionalities.  

![img_69.png](Images/img_69.png)

To maintain the clarity of the class diagram, I created this ERD graph using the Canva template, using red for private fields and green for public fields. Using '+' and '–' symbols would have complicated my diagram; instead, I chose colours to provide distinct areas.  

---

### 1. User
- **Cardinality:** One-to-One (1:1) with `Profile`  
- **Explanation:** Each `User` must have exactly one `Profile`, and each `Profile` is associated with exactly one `User`.  

**Attributes:**  
- `userId`: Primary key (PK), indicates a unique identifier for each user.  
- `username`: Publicly accessible, represents the user's login name.  
- `password`: Private, used for authentication purposes.  

**Relationships:**  
- One-to-Many (1:*) with `Comment`: A `User` can post zero or many `Comments`, but each `Comment` is linked to only one `User`.  
- One-to-Many (1:*) with `Playlist`: A `User` can create and manage zero or many `Playlists`, each owned by only one `User`.  
- One-to-Many (1:*) with `Homework`: A `User` can assign zero or many pieces of `Homework`, each piece associated with one `User` as the creator.  
- One-to-Many (1:*) with `ContactForm`: A `User` can submit zero or many `ContactForms`, with each form linked to one `User`.  

---

### 2. Profile
- **Cardinality:** Zero-or-One to Many (0..1:*) with `Comment`  
- **Explanation:** A `Profile` may optionally be associated with multiple `Comments`, reflecting that not all comments need to explicitly include profile-specific details.  

**Attributes:**  
- `profileId`: Primary key.  
- `userId`: Foreign key (FK), links to `User`.  
- `firstName`, `lastName`, `email`: Public attributes containing personal details.  

---

### 3. Course
- **Cardinality:** One-to-Many (1:*) with `Video` and `Homework`  
- **Explanation:** Each `Course` contains zero or many `Videos`, and can assign multiple pieces of `Homework`, ensuring that coursework can include various assignments.  

**Attributes:**  
- `courseId`: Primary key.  
- `courseName` and `description`: Public, describe the course.  

**Relationships:**  
- One-to-Many (1:*) with `Video`: Courses may contain multiple videos.  
- One-to-Many (1:*) with `Homework`: Each course can have various homework assignments assigned.  

---

### 4. Video
- **Cardinality:** One-to-Many (1:*) with `Comment`  
- **Explanation:** Each `Video` can have multiple `Comments`, supporting interactive discussions or feedback on individual videos.  

**Attributes:**  
- `videoId`: Primary key.  
- `courseId`: Foreign key, links to `Course`.  
- `videoTitle`, `url`: Public, describe the video content.  

---

### 5. Comment
- **Cardinality:** Many-to-One (*:1) with `User` and `Video`  
- **Explanation:** Each `Comment` is linked to one `User` and one `Video`, facilitating a structured discussion platform.  

**Attributes:**  
- `commentId`: Primary key.  
- `userId`, `videoId`: Foreign keys, link the comment to a user and a video.  
- `content`: Public, the text of the comment.  

---

### 6. Playlist
- **Cardinality:** One-to-Many (1:*) owned by `User`  
- **Explanation:** A `User` can create and manage multiple `Playlists`, personalising content management.  

**Attributes:**  
- `playlistId`: Primary key.  
- `userId`: Foreign key, links to `User`.  
- `playlistName`: Public name of the playlist.  

---

### 7. Homework
- **Cardinality:** Many-to-One (*:1) with `Course`  
- **Explanation:** Multiple pieces of `Homework` can belong to one `Course`, each designed under a single course framework.  

**Attributes:**  
- `homeworkId`: Primary key.  
- `courseId`, `teacherId`, `studentId`: Foreign keys, connect the homework to a course, a teacher, and a student.  
- `content`: Public, the actual homework assignment.  

---

### 8. ContactForm
- **Cardinality:** Many-to-One (*:1) with `User`  
- **Explanation:** Multiple `ContactForms` can be submitted by one `User`, ensuring each inquiry or submission is tracked back to the individual.  

**Attributes:**  
- `messageId`: Primary key.  
- `userId`: Foreign key, links to `User`.  
- `message`: Public, content of the contact form.  

---

# Heuristic Table Explanation

| Heuristic                | Source                           | Application                                                                                                                                                                                                 |
|---------------------------|----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Clear Learning Objectives | Nielsen, 1994; Norman, 2013      | Start each course with an introductory video that clearly outlines the learning objectives, expected outcomes, and how students can achieve them, providing a roadmap for success.                          |
| User Control and Autonomy | Nielsen, 1994; Shneiderman, 1998 | Allow students to control their learning pace by providing functionalities such as pause, rewind, and skip in video lectures, empowering them to learn in a way that suits their individual pace and style. |
| Multi-modal Learning Support | Nielsen, 1994; ISO 9241-110  | Accommodate different learning preferences by including visual (videos, diagrams), auditory (narrations, discussions), and textual (transcripts, summaries) elements in course materials.                   |
| Interactive Engagement    | Nielsen, 1994; Shneiderman, 1998 | Incorporate interactive elements like in-video quizzes and annotations that students can engage with directly during video playback to reinforce learning and maintain engagement.                           |
| Consistent User Interface | ISO 9241-110; Nielsen, 1994      | Maintain a consistent user interface across the platform to reduce cognitive load. Use uniform colour schemes, typography, and layout so once students learn to navigate one part, the rest becomes intuitive. |
| Accessibility and Inclusivity | WCAG 2.1; Section 508       | Ensure all videos come with closed captioning and audio descriptions, and the platform is navigable via keyboard shortcuts to support students with different abilities.                                     |
| Feedback and Interaction  | Nielsen, 1994; Shneiderman, 1998 | Enable students to leave comments directly on video content and receive replies from instructors or peers, fostering a collaborative learning environment. Also, provide timely feedback on any actions students take within the platform, such as submission confirmations. |
| Visual Clarity and Focus  | Tufte, 2001; Nielsen, 1994       | Design video content and platform interfaces to highlight key information, minimising distractions and focusing student’s  attention on essential learning points.                                           |
| First-Time User Support   | Nielsen, 1994; Norman, 2013      | Offer an onboarding tutorial for first-time users that guides them through the platform’s features and functionalities, ensuring they can make full use of the educational resources available.             |

This table offers a clear and strategic application of UX heuristics designed especially for an e-learning platform. Every heuristic has been selected to target important facets of the educational process, guaranteeing that the platform is not only user-friendly but also abundant with features that promote efficient learning and student contentment. These improvements are essential for developing a setting that fulfils the various needs of students and optimises their academic performance.

# Finite State Machine Diagram

![img_70.png](Images/img_70.png)

# Overview of the Finite State Machine Diagram

My e-learning platform’s finite state machine diagram is a complete representation of the user interactions starting with the initial login attempt and ending after successful authentication where various educational functionalities are accessed. The process begins at the start state which represents non-authenticated users.  

In the not logged in state, those who have not been authenticated can do so by selecting “Attempt Login” action. This will move them to the EnteringCredentials sub-state where they will be required to enter their username at Username Entry sub-state followed by their password at Password Entry sub-state. If both username and password are entered successfully they are taken to Credentials Validation state.  

At this point in time, it verifies whether given credentials are valid or not; if yes then changes into LoginSuccessful otherwise into LoginFailed giving users two options either try again by going back to NotLoggedIn or cancelling login attempt.  

When someone logs in successfully, he/she gains access to LoggedIn features from LoginSuccessful state itself. Various functions can be performed here such as:  
- Accessing Courses: Users can browse through courses and select any one among them which takes them into WatchingVideo substate where educational content is interacted with.  
- Using Playlist: This allows managing video playlists; adding/removing videos as needed.  
- User Communication: Includes interaction via “Contact Us” page & commenting on videos thus fostering communication during the learning process.  

It is possible for individuals to logout anytime when still within LoggedIn state hence returning back into NotLoggedIn thereby ending their session completely.  

---

# Algorithm Development for My E-Learning Platform

The algorithm that powers this finite state machine must be able to handle user states and transitions effectively so that it guarantees a smooth secure experience for all users. It does so by:  

- **State Management:** My algorithm keeps track of each user's current state which needs to be rendered along with appropriate interface & options typically managed via session variables or any other persistent mechanism for storing states.  
- **Transitional Logic:** Logic is incorporated into an algorithm which handles different states' transitions based on user actions and system responses; for example verifying user credentials against stored data & giving immediate feedback depending on whether login attempt was successful or not.  
- **Error Handling:** My system implements secure error handling during credential validation process like account lockout after several failed attempts or prompting password reset where necessary.  
- **Dynamic Content Delivery:** After authentication my system delivers content dynamically according to what users interact with such as selecting a video or managing playlist.  
- **Interaction Recording:** Logging is done on actions performed by users i.e. video selections, playlist adjustments, commenting on videos etc so that personalization can be achieved in future visits and across different sessions.  
- **Logout Mechanism:** Logout process should clear all session data securely returning back to NotLoggedIn state thus ensuring closure of session is well taken care of within my design.  

This systematic approach towards handling interactions between users within the e-learning platform created by me ensures increased participation rates among students while at the same time enhancing security levels throughout the entire learning process. The platform supports a wide range of educational activities aimed at creating an interactive environment for learners. Both efficacy and engagement of the learning environment are elevated through this means.  

---

# 6. Tools and Implementation  

## 6.1 Tools  

1. **HTML (Hypertext Markup Language):**  
   - Use Case/Requirement: HTML is essential for creating the structure of web pages, including headings, paragraphs, forms, and other content elements required for presenting course materials, descriptions, and user interfaces.  
   - Justification: Since Hyper Learning is an eLearning website, the presentation of course content and user interface elements is crucial. HTML provides the necessary structure to organise and display this content effectively.  

2. **CSS (Cascading Style Sheets):**  
   - Use Case/Requirement: CSS is necessary for styling and formatting the HTML content to enhance the visual appeal and usability of the website, ensuring a consistent and engaging user experience.  
   - Justification: Hyper Learning aims to provide an intuitive and visually appealing interface for users to navigate through courses and interact with learning materials. CSS allows for customisation of colours, fonts, layout, and other design aspects to achieve this goal.  

3. **JavaScript:**  
   - Use Case/Requirement: JavaScript enables the implementation of interactive features, such as quizzes, video players, dynamic content loading, and form validation, enhancing user engagement and interactivity.  
   - Justification: Hyper Learning aims to provide interactive learning experiences beyond static content presentation. JavaScript facilitates the development of  

4. **PHP (Hypertext Preprocessor):**  
   - Use Case/Requirement: PHP is used for server-side scripting to handle user authentication, database interactions, session management, and dynamic content generation, powering the core functionality of the eLearning platform.  
   - Justification: Hyper Learning requires server-side processing to manage user accounts, handle course enrollments, track progress, and deliver personalised content. PHP's server-side capabilities make it well-suited for implementing these essential functionalities.  

5. **MySQL:**  
   - Use Case/Requirement: MySQL is utilised for storing and managing user data, course materials, progress tracking information, and other relational data required for the eLearning platform.  
   - Justification: Hyper Learning relies on a database management system to store and retrieve structured data efficiently. MySQL provides a robust and scalable solution for managing relational data, supporting the platform's requirements for user management, content delivery, and analytics.  

---

## Skills Development  
- **Existing Skills Development:** Prior experience with HTML, CSS, and basic JavaScript was leveraged to create the website's frontend structure, design, and basic interactivity.  
- **New Skills Employed:** During the project, new skills were developed in PHP for server-side scripting, handling form submissions, database interactions, and user authentication. Additionally, skills were acquired in MySQL for database design, querying, and management, enabling the implementation of data storage and retrieval functionalities for the eLearning platform.  

# 6.2 Implementation:
## 6.2.1 Home Page:

![img_71.png](Images/img_71.png)

## Main Code usage:

### 1. PHP Code:

![img_72.png](Images/img_72.png)

# Explanation

This PHP script begins by importing the `connect.php` file to initiate a connection with the database. Following this, it verifies the existence of a cookie labelled 'user_id'. Should this cookie be present, the script assigns its value to the variable `$user_id`. If the cookie isn't found, `$user_id` is initialised as an empty string.

### 2. HTML Code:

![img_73.png](Images/img_73.png)

# Explanation

This HTML snippet defines the layout of a webpage, incorporating the user header from the `user_header.php` file, presumably featuring navigation links and personalised user details. Within the 'quick-select' section, it verifies the user's login status. If authenticated, it presents the dashboard section showcasing a video; otherwise, it prompts the user to log in or register. Additionally, it links a JavaScript file to enhance the page's interactivity and functionality.  

# Design References
- Bootstrap: a popular CSS framework that provides pre-built styles and components  
  “CSS Reference.” Www.w3schools.com, www.w3schools.com/cssref/index.php.  

- Material Design: a design language from Google with a focus on usability and visual appeal  
  Google. “Material Design.” Material Design, 2023, m3.material.io/.  

- W3Schools: a comprehensive reference for CSS properties and selectors  
  Otto, Mark. “Bootstrap.” Getbootstrap.com, 2022, getbootstrap.com/.  

## 6.2.2 Login/Register Page:

![img_74.png](Images/img_74.png)

![img_75.png](Images/img_75.png)

## Main Code usage:
### 1.PHP code(login):

![img_76.png](Images/img_76.png)

#### Explanation

This PHP script first establishes a database connection and checks for the existence of a user cookie. If found, it captures the user ID into a variable; otherwise, it initialises the variable as an empty string. Upon submission of the login form, it sanitises the email and password inputs to prevent potential code injection. Subsequently, the script hashes the password using SHA1 encryption for secure database storage. It then constructs and executes an SQL query to retrieve a user matching the provided email and hashed password. If a match is detected, it sets a cookie with the user's ID and redirects to the home page (home.php); otherwise, it displays an error message.

## 2.HTML code(login):

![img_77.png](Images/img_77.png)

#### Explanation

This HTML code establishes the layout of a webpage, encompassing meta tags and a title. It imports the user header from the user_header.php file, presumably containing navigation links and personalised user details. Within the form-container section, it presents a login form featuring fields for email and password input, accompanied by a link to register for users without an account. Additionally, it links a JavaScript file to enhance the page's functionality.

## 3.PHP code(register):

![img_78.png](Images/img_78.png)

### Explanation

This PHP code comprises a connection script to establish a connection to the database and verifies the existence of a user cookie. When the registration form is submitted (submit button clicked), it creates a unique ID for the user and sanitises the name, email, and password inputs. Subsequently, it checks whether the email already exists in the database; if so, it presents an error message. If the passwords match, it adds the new user to the database and sets a cookie with the user's ID to indicate successful registration.  



## 4. HTML code (register)

### Explanation

This HTML code establishes the structure of a webpage, including meta tags and a title. It incorporates the user header from the user_header.php file, which probably features navigation links and user-specific details. Within the form-container section, it presents a registration form with fields for name, email, password, and confirm password input. Additionally, it includes a JavaScript file for further functionality.

## 6.2.3 Admin Dashboard Page:

![img_80.png](Images/img_80.png)

### 1.PHP code:

![img_81.png](Images/img_81.png)

### Explanation

The script begins by including the database connection file and verifies whether the tutor/admin is logged in by checking for the presence of the 'tutor_id' cookie. If the user isn't logged in, it redirects them to the login page (login.php) and terminates the script. A function called getCount() is defined to fetch the count of records from various tables in the database for the logged-in tutor/admin. Subsequently, the counts of content, playlists, likes, and comments pertaining to the logged-in tutor are obtained using the getCount() function.  

---

## 2. HTML code

![img_82.png](Images/img_82.png)

### Explanation

The HTML markup encompasses meta tags, a title, and links to stylesheets. It integrates the admin header from the admin_header.php file, likely containing navigation links and user-specific details. Within the dashboard section, it presents a video tutorial on website usage fetched from the ../videos/how-teacher.mp4 file. Additionally, it includes admin scripts to enhance functionality.  

---

## 6.2.4 Courses Page

![img_83.png](Images/img_83.png)

## 1.PHP code:

![img_84.png](Images/img_84.png)

### Explanation

The script starts by including the database connection file and checks if the tutor/admin is logged in by verifying the existence of the 'tutor_id' cookie. If the user is not logged in, it redirects them to the login page (login.php) and exits the script. It manages course deletion when the form is submitted. It sanitises the playlist ID from the form, ensures that the playlist belongs to the logged-in tutor, deletes the playlist thumbnail from the server, and subsequently removes the playlist and its associated bookmarks from the database.

## 2.HTML code:

![img_85.png](Images/img_85.png)

### Explanation

The HTML markup comprises meta tags, a title, and references to stylesheets. It incorporates the admin header from the admin_header.php file. Within the playlists section, it presents a heading for added courses and a container for displaying playlists. It includes admin scripts to extend functionality. Moreover, JavaScript is included to restrict the description length of playlists.

## 6.2.5 Videos Page:

![img_86.png](Images/img_86.png)

### PHP code:

![img_87.png](Images/img_87.png)

### Explanation

The script begins by including the database connection file and verifies whether the tutor/admin is logged in by checking for the existence of the 'tutor_id' cookie. If the user isn't logged in, it redirects them to the login page (login.php) and terminates the script. It manages video deletion when the form is submitted. It sanitises the video ID from the form, retrieves the corresponding video data from the database, deletes the video file and thumbnail from the server, removes associated likes and comments from the database, and ultimately deletes the video record from the 'content' table.

## 2. HTML code

![img_88.png](Images/img_88.png)

### Explanation

The HTML markup consists of meta tags, a title, and references to stylesheets. It includes the admin header from the admin_header.php file. Within the contents section, it presents a container for videos. Additionally, it includes admin scripts to enhance functionality.

## 6.2.6 Comments Page:

![img_89.png](Images/img_89.png)

## 1.PHP code:

![img_90.png](Images/img_90.png)

### Explanation:

The script begins by including the database connection file and verifies whether the tutor/admin is logged in by checking for the existence of the 'tutor_id' cookie. If the user isn't logged in, it redirects them to the login page (login.php) and terminates the script. It manages comment deletion when the form is submitted. It sanitises  the comment ID from the form, confirms if the comment exists in the database, and deletes it if it's found.

## 2.HTML code:

### Explanation:

The HTML markup incorporates meta tags, a title, and references to stylesheets. It includes the admin header from the admin_header.php file. Within the comments section, it presents a container for user comments. The PHP code fetches and displays comments associated with the tutor/admin, showcasing details such as comment date, associated content title, commenter name, and the comment itself. It also offers a form for each comment to enable deletion, accompanied by a confirmation dialog before execution.

![img_91.png](Images/img_91.png)

## 6.2.7 Submission Page:

![img_92.png](Images/img_92.png)

## 1 PHP Code:

![img_93.png](Images/img_93.png)

### Explanation:

The script begins by including the database connection file. It checks if the 'tutor_id' cookie exists. If it does, it retrieves the tutor's ID from the cookie. If not, it redirects the user to the login page and exits the script. It then prepares and executes a query to fetch student submissions associated with the tutor using the 'tutors_id' column in the 'contact' table. It fetches data such as name, email, number, message, and homework file for each submission and stores them in the $all_submissions variable.

## 2.HTML Code:

![img_94.png](Images/img_94.png)

### Explanation:

The HTML markup comprises meta tags, a title, and references to stylesheets. It integrates the admin header from the admin_header.php file. Within the submission section, it presents a heading for student submissions and includes a container to display submissions fetched from the database using PHP. The PHP code iterates through each submission stored in the $all_submissions variable, displaying details such as name, email, number, message, and a link to view the submission file. If no submissions are found, it displays a message indicating that no submissions were found.

## 6.2.8 Add Content Page:

![img_95.png](Images/img_95.png)

![img_96.png](Images/img_96.png)

### Explanation

This PHP code handles the process of uploading a new video to the Hyper Learning website. Here's a breakdown of how it works in simpler terms:

1. **Include Database Connection:** This line includes the file that establishes a connection to the database where information about the videos will be stored.  

2. **Check Tutor Login:** It checks if the tutor is logged in by verifying the presence of a 'tutor_id' cookie. If the cookie exists, it retrieves the tutor's ID. If not, it redirects the user to the login page.  

3. **Handle Form Submission:** When the video upload form is submitted (`$_POST['submit']` is set), it performs the following steps:  
   - Generates a unique ID for the video.  
   - Retrieves and sanitises the input values such as video status, title, description, and playlist ID from the form.  
   - Handles the upload of the thumbnail, video file, and homework file:  
     - It retrieves the file name, sanitises it, and appends a unique ID to avoid naming conflicts.  
     - Checks the file size limits for the thumbnail and homework files.  
     - Moves the uploaded files to their respective folders on the server.  
   - Inserts the video details into the database, including the tutor ID, playlist ID, title, description, file names, and status.  
   - Displays a success message if the upload is successful, or an error message if the file sizes exceed the limits.  

### Video page code

![img_97.png](Images/img_97.png)

## 4. HTML Form

It includes an HTML form where tutors can input the video details and upload the necessary files.  

**Video Upload Form:**  
The form includes inputs for:  
- Video status: Active or inactive.  
- Video title and description.  
- Selection of the playlist to which the video belongs.  
- File inputs for uploading the thumbnail, video file, and homework file.  
- A submit button to initiate the upload process.  

---

## 5. Playlist Selection

This section dynamically fetches and displays the playlists associated with the tutor from the database. If no playlists exist, it displays a message indicating that no playlists have been created yet.  

---

## 6. JavaScript

Although not explicitly defined in this code snippet, it's mentioned that the script includes a JavaScript file for any client-side scripting functionalities.  

---

## 6.2.9 Add Playlist Page

![img_98.png](Images/img_98.png)

### Explanation

This PHP code handles the creation of new courses on the Hyper Learning website. Let's break it down in simple terms for the project report:  

1. **Include Database Connection:** This line includes a file that establishes a connection to the website's database, allowing the code to interact with the stored data.  

2. **Check Tutor Login:** It checks if a tutor is logged in by verifying the presence of a 'tutor_id' cookie. If the cookie exists, it retrieves the tutor's ID. If not, it redirects the user to the login page.  

3. **Create Course Function:** This function is responsible for creating a new course. It takes the database connection and tutor ID as parameters. Within the function:  
   - It generates a unique ID for the new course.  
   - Sanitises and validates the course title, description, and status obtained from the form.  
   - Checks the file type and size for the course thumbnail image.  
   - Inserts the course data into the database and moves the uploaded image to the server.  
   - Returns a message indicating whether the course creation was successful or if there were any errors.  

4. **Handle Form Submission:** When the form for creating a course is submitted (`$_POST['submit']` is set), it calls the `createCourse` function and stores any returned messages in the `$message` array.  

![img_99.png](Images/img_99.png)

# 5. HTML Form

It includes an HTML form where tutors can input the course details:  
- Course status: Active or Inactive.  
- Course title and description.  
- File input for uploading the course thumbnail image.  
- Submit button to initiate the course creation process.  

---

## 6. Display Feedback Messages

After form submission, it checks if there are any messages in the `$message` array and displays them to provide feedback to the user.  

---

## 7. References

- The code follows best practices for PHP web development, including input validation, database interaction, and error handling.  
- It utilises functions for modularity and reusability, improving code readability and maintainability.  
- The code incorporates HTML form elements and file uploads to enable users to input course details and upload images.  
- It ensures user authentication by checking for the presence of a valid tutor ID cookie before allowing course creation.  

This code snippet contributes to the functionality of the Hyper Learning website by allowing tutors to easily add new courses to the platform, enhancing its educational content and resources.  

**References:**  
● Php.net. (2019). PHP: Documentation. [online] Available at: https://www.php.net/docs.php.  
● w3schools (2019). PHP 5 Tutorial. [online] W3schools.com. Available at: https://www.w3schools.com/php/.  
● MDN Web Docs. (n.d.). PHP. [online] Available at: https://developer.mozilla.org/en-US/docs/Glossary/PHP.  

### Add playlist main code

![img_100.png](Images/img_100.png)

### Update Content Code:

![img_101.png](Images/img_101.png)

### Explanation

1. **Form Submission Handling (Update Section):**  
   - When the form is submitted (`if (isset($_POST['update'])) { ... }`), the code retrieves and sanitises form inputs such as `video_id`, `status`, `title`, `description`, and `playlist`.  
   - It also handles file uploads for the thumbnail, video, and homework.  
   - The database is then updated with the new information using prepared statements to prevent SQL injection (`$update_content->execute([$title, $description, $homework, $status, $video_id]);`).  
   - If a new playlist is selected, it updates the playlist information for the video content in the database.  
   - Thumbnail, video, and homework files are handled separately:  
     - New thumbnails and video files are uploaded to the server, and their paths are updated in the database.  
     - If a new homework file is uploaded, it updates the homework information in the database and moves the file to the appropriate folder.  

2. **Video Deletion:**  
   - When the "delete content" button is clicked (`if (isset($_POST['delete_video'])) { ... }`), the code retrieves and sanitises the `video_id` to be deleted.  
   - It then proceeds to delete associated files (thumbnail, video, homework) from the server and related likes and comments from the database.  
   - Finally, it deletes the video content from the database and redirects the user to the contents page.  

These parts of the code illustrate the core functionalities of updating and deleting video content within the web application. They involve handling form submissions, sanitising inputs, interacting with the database using prepared statements for security, and managing files on the server. This ensures data integrity and provides users with a seamless experience for managing video content on the platform.

## Playlist main code:

![img_102.png](Images/img_102.png)

## 6.2.11 View Page:
 
## View Page

![img_103.png](Images/img_103.png)

Code:
1.Video Deletion:
   - When the "Delete" button is clicked (`if (isset($_POST['delete_video'])) { ... }`), the code retrieves the ID of the video to be deleted.
   - It then fetches the video thumbnail and video file paths from the database based on the provided ID.
   - The thumbnail and video files are deleted from the server using the `unlink()` function.
   - Additionally, it deletes likes and comments related to the video from their respective tables in the database.
   - Finally, it deletes the video record from the `content` table and redirects the user back to the contents page.
2.Comment Deletion:
   - When the "Delete Comment" button is clicked (`if (isset($_POST['delete_comment'])) { ... }`), the code retrieves the ID of the comment to be deleted.
   - It checks if the comment exists in the database by querying the `comments` table.
   - If the comment exists, it is deleted from the `comments` table.
   - Otherwise, a message is displayed indicating that the comment has already been deleted.
3.Displaying Content Information:
   - The code retrieves the content details based on the provided `get_id` parameter and `tutor_id` from the database.
   - If content is found, it displays each content's information such as video player, upload date, title, total likes and comments, description, and a download link for homework.
   - It also provides options to update or delete the content using appropriate buttons.
   - If no content is found, a message is displayed prompting the user to add videos.

4.Displaying User Comments:
   - The code retrieves comments associated with the current content from the `comments` table in the database.
   - For each comment, it retrieves the commenter's details from the `users` table.
   - It then displays each comment along with the commenter's name, date, and the comment text.
   - The code also provides a "Delete Comment" button for each comment, allowing the content owner to delete inappropriate comments.
References:
Php.net. (2019b). PHP: PDO - Manual. [online] Available at: https://www.php.net/manual/en/book.pdo.php.
www.php.net. (n.d.). PHP: unlink - Manual. [online] Available at: https://www.php.net/manual/en/function.unlink.php [Accessed 24 Apr. 2024].
`filter_var()` function for input sanitization: [PHP filter_var()] reference: www.php.net. (n.d.). PHP: filter_var - Manual. [online] Available at: https://www.php.net/manual/en/function.filter-var.php.

## HTML and CSS for layout and styling.

![img_104.png](Images/img_104.png)

PHP Code
## View Content Section

![img_105.png](Images/img_105.png)

## User Comment selection

![img_106.png](Images/img_106.png)

## 6.2.12 Admin JS(Java Script):

![img_107.png](Images/img_107.png)

### Code Explanation:

1.Variable Definition:
   - `body`: This variable holds a reference to the `<body>` element of the HTML document. It allows manipulation of the body element's properties or classes.
   - `profile`: It targets the profile section within the header. This allows interaction with the profile section, such as toggling its visibility.
   - `searchForm`: This variable targets the search form within the header. It enables interaction with the search form, such as showing or hiding it.
   - `sideBar`: It targets the sidebar element. This allows manipulation of the sidebar, such as toggling its visibility.
2. Profile Toggle Functionality:
   - When the user clicks on the user button (`#user-btn`), an event listener is triggered, executing a function.
   - Inside the function, it toggles the visibility of the profile section by adding or removing the class `active` from the `profile` element. This class likely contains CSS rules to control the display or positioning of the profile section, toggling its visibility on and off.
3.Window Scroll Event:
   - An event listener is added to the window for the `onscroll` event, meaning the function is executed whenever the user scrolls the page.
   - Inside the event handler function:
     - It removes the `active` class from both the `profile` and `searchForm` elements. This ensures that both elements are hidden when the user scrolls the page.
     - If the window width is less than 1200 pixels (`window.innerWidth < 1200`), it also removes the `active` class from both the `sideBar` and `body` elements. This ensures that the sidebar is hidden when the window width is small, likely to optimise the layout for smaller screens.
Overall, this JavaScript code enhances user interaction by allowing them to toggle the visibility of the profile section and ensuring that certain elements remain hidden when scrolling, especially on smaller screens.
References:
developer.mozilla.org. (n.d.). Element.classList - Web APIs | MDN. [online] Available at: https://developer.mozilla.org/en-US/docs/Web/API/Element/classList.
developer.mozilla.org. (2023). Window: innerWidth property - Web APIs | MDN. [online] Available at: https://developer.mozilla.org/en-US/docs/Web/API/Window/innerWidth [Accessed 24 Apr. 2024].

## 6.2.13 Admin CSS:
 
## Admin CSS

![img_108.png](Images/img_108.png)

This CSS code defines the styling for a web page, including fonts, colours, layout, and responsiveness. Here's a breakdown of the main parts:
1.Font Import:
   - The `@import` rule imports the Nunito font family from Google Fonts with various weights (200, 300, 400, 500, 600), making it available for use in the document.
2.Root Variables:
   - Custom properties are defined using the `:root` pseudo-class. These variables set the main colour scheme for the website, including shades of orange, red, white, black, and light colours. They are used throughout the stylesheet to maintain consistency.
3.Global Styles:
   - Universal selector (*) is used to reset default styles and set the `box-sizing` property to `border-box` for all elements.
   - The `::selection` pseudo-element selects the portion of text that is selected by the user, styling it with a background colour of the main colour and white text.
   - Custom scrollbar styles are applied using `::-webkit-scrollbar`, `::-webkit-scrollbar-track`, and `::-webkit-scrollbar-thumb`.
4. Typography and Layout:
   - `html` element sets the base font size to 62.5% for easier conversion of px to rem units and prevents horizontal overflow.
   - `body` element defines the background colour and padding, with additional styles to remove the left padding when the body is set to active.
   - `section` elements are styled with padding, maximum width, and centred margin to create a consistent layout for content sections.
5.Button and Form Styles:
   - Various button styles (`btn`, `option-btn`, `delete-btn`, etc.) are defined with consistent padding, border-radius, font size, and colour schemes for a cohesive UI.
   - Form elements are styled to remove default borders and outlines, with custom box styling (`box`) for input fields.
6.Header and Sidebar:
   - Header (`header`) styles include background colour, border, and positioning for fixed display at the top of the page. Profile dropdown styles (`profile`) are defined with absolute positioning and transitions for smooth animation.
   - Sidebar (`side-bar`) styles set fixed positioning, width, background colour, and border for a collapsible sidebar menu. The active state (`active`) is toggled to show or hide the sidebar with a transition effect.
7.Media Queries:
   - Media queries are used to make the layout responsive to different screen sizes. Styles are adjusted for maximum width, font size, and layout changes to ensure a consistent user experience across devices.


References:
developer.mozilla.org. (n.d.). Using CSS custom properties (variables) - CSS: Cascading Style Sheets | MDN. [online] Available at: https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties.
Google (2019). Google Fonts. [online] Google Fonts. Available at: https://fonts.google.com/.
MDN Web Docs. (2019). CSS selectors. [online] Available at: https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Selectors.
developer.mozilla.org. (n.d.). CSS Box Model - CSS: Cascading Style Sheets | MDN. [online] Available at: https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Box_Model.

## 6.2.14 User Home Page:
 
### Main Code Explanation:

## User Homepage

![img_109.png](Images/img_109.png)

1.PHP Section:
   - The `include 'components/connect.php';` line includes a PHP script that connects to the database. This assumes that there's a file named `connect.php` in a folder named `components`, which handles the database connection.
   - The script checks if a user is logged in by looking for a cookie named `'user_id'`. If the cookie exists, the user's ID is assigned to the `$user_id` variable. Otherwise, `$user_id` is set to an empty string.
 
## Components

![img_110.png](Images/img_110.png)

2.HTML Section:
   - The HTML structure includes standard elements like `<!DOCTYPE html>`, `<html>`, `<head>`, and `<body>`.
   - Inside the `<head>` section, metadata such as character set, viewport settings, and the page title is defined.
   - External CSS stylesheets are linked using the `<link>` tag. The Font Awesome library and a custom stylesheet named `style.css` are imported.
   - Within the `<body>` section, a PHP include statement `<?php include 'components/user_header.php'; ?>` is used to include a header component. This assumes there's a file named `user_header.php` in the `components` folder, which contains HTML for the user header.
   - Inside the `<section class="quick-select">`, there's a `<div class="box-container">` wrapping the main content of the page.
   - A PHP conditional statement is used to display different content based on whether the user is logged in or not. If `$user_id` is not empty (indicating a logged-in user), a section with class `dashboard` is displayed, showing a video and a heading. Otherwise, a message prompting the user to login or register is displayed.
   - The video source (`<source>`) is set to `./videos/how.mp4`, assuming there's a video file named `how.mp4` in a `videos` folder at the root level.
   - If the user is not logged in, two buttons are displayed for user and teacher login, linking to `login.php` and `admin/login.php` respectively.

## User Login Status

![img_111.png](Images/img_111.png)

This code dynamically generates content based on the user's login status, providing a personalised experience for logged-in users while prompting non-logged-in users to take action. The use of PHP enables the server-side logic for user authentication and content rendering.
References:
Php.net. (2019b). PHP: Documentation. [online] Available at: https://www.php.net/docs.php.
MDN Web Docs (2018). HTML: HyperText Markup Language. [online] MDN Web Docs. Available at: https://developer.mozilla.org/en-US/docs/Web/HTML.

## 6.2.15 View Courses Page:
 
## View Courses selection

![img_112.png](Images/img_112.png)

Main Code:
1.PHP Section:
   - The `include 'components/connect.php';` line includes a PHP script that connects to the database. This assumes that there's a file named `connect.php` in a folder named `components`, which handles the database connection.
   - The script checks if a user cookie exists containing the user ID. If the cookie exists, the user's ID is assigned to the `$user_id` variable. Otherwise, `$user_id` is set to an empty string.
   - The code then prepares and executes a SQL query to retrieve active courses from the database table `playlist`, sorted by the newest first. It uses prepared statements to prevent SQL injection.
   - Inside the loop, it fetches each course's details and the corresponding tutor's information from the `tutors` table based on the tutor ID associated with each course.
   - For each course, it dynamically generates HTML markup to display the tutor's name, course date, thumbnail image, title, and a link to view the course details.
 
## View Courses selection Code.

![img_113.png](Images/img_113.png)

![img_114.png](Images/img_114.png)

2.HTML Section:
●	   - The HTML structure includes standard elements like `<!DOCTYPE html>`, `<html>`, `<head>`, and `<body>`.
●	   - Inside the `<head>` section, metadata such as character set, viewport settings, and the page title is defined.
●	   - External CSS stylesheets are linked using the `<link>` tag. The Font Awesome library and a custom stylesheet named `style.css` are imported.
●	   - Within the `<body>` section, a PHP include statement `<?php include 'components/user_header.php'; ?>` is used to include a header component. This assumes there's a file named `user_header.php` in the `components` folder, which contains HTML for the user header.
●	   - The main content is wrapped in a `<section class="courses">`, which contains a heading "Explore Our Courses" and a `<div class="box-container">` for displaying course cards.
●	   - Inside the course container, PHP generates dynamic content based on the database query result. If there are no courses available, it displays a message "No courses added yet!". Otherwise, it loops through the fetched courses and displays each course's details.

This code dynamically generates content based on the courses available in the database, providing users with an overview of available courses. The use of PHP enables interaction with the database and dynamic content generation.

References:
Php.net. (2019c). PHP: Documentation. [online] Available at: https://www.php.net/docs.php.
MDN Web Docs (2018b). HTML: HyperText Markup Language. [online] MDN Web Docs. Available at: https://developer.mozilla.org/en-US/docs/Web/HTML.

## 6.2.16 View Playlist Page:
 
![img_115.png](Images/img_115.png)

Main Code:
1.PHP Section:
   - The code includes `components/connect.php`, assuming it handles the database connection.
   - It checks if a user cookie exists containing the user ID. If it exists, the user ID is assigned to `$user_id`; otherwise, it's set to an empty string.
   - It checks if a playlist ID is provided in the URL (`$_GET['get_id']`). If provided, it sanitises  the input for security and assigns it to `$get_id`. If not provided, it redirects the user to `home.php` and stops further processing.
   - If the user submits a form (`$_POST['save_list']`), it checks for the existence of the user ID, sanitises  the playlist ID, and then checks if the playlist is already bookmarked by the user. Depending on the existence of the bookmark, it either adds or removes the bookmark from the database.
 
## Bookmark Database

![img_116.png](Images/img_116.png)

2. HTML Section:
   - The HTML structure includes standard elements like `<!DOCTYPE html>`, `<html>`, `<head>`, and `<body>`.
   - External CSS stylesheets are linked using the `<link>` tag, including Font Awesome and a custom stylesheet named `style.css`.
   - A header component is included using PHP include statement `<?php include 'components/user_header.php'; ?>`.
   - The main content is divided into sections:
     - Playlist Details: It displays details of the playlist, including the playlist thumbnail, tutor information, title, description, and date. It also includes an option to save or remove the playlist based on the user's interaction.
     - Videos Container: It lists all the videos associated with the playlist, displaying each video's thumbnail, title, and a link to watch the video.
   - Dynamic PHP code is used within HTML markup to retrieve and display playlist details, tutor information, and playlist videos based on the provided playlist ID (`$get_id`).

## Playlist Section
 
## Playlist Selection Code 

![img_117.png](Images/img_117.png)
 
## Select Thumbnail 

![img_118.png](Images/img_118.png)

## Video container Section

![img_119.png](Images/img_119.png)

This code dynamically displays details of a playlist and its associated videos based on the provided playlist ID. It also allows users to save or remove the playlist from their bookmarks.
References:
1.PDO (PHP Data Objects):
Php.net. (2019e). PHP: PDO - Manual. [online] Available at: https://www.php.net/manual/en/book.pdo.php.
2.Font Awesome:
Font Awesome 5 (2017). Font Awesome 5. [online] Fontawesome.com. Available at: https://fontawesome.com/.
3.Sanitization and Validation:
Owasp (2019b). Input Validation · OWASP Cheat Sheet Series. [online] Owasp.org. Available at: https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html.
Proper input sanitization and validation are crucial for preventing security vulnerabilities such as SQL injection and XSS attacks.
4. Responsive Web Design:
Mozilla (2019). Responsive design. [online] MDN Web Docs. Available at: https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Responsive_Design.
 Creating responsive designs ensures that web content looks good and functions properly across various devices and screen sizes.
5. Redirects in PHP:
Php.net. (2010). PHP: header - Manual. [online] Available at: https://www.php.net/manual/en/function.header.php.
   - Redirecting users to another page can be done using the `header()` function in PHP.
6. PHP Include Statement:
   Php.net. (2019d). PHP: include - Manual. [online] Available at: https://www.php.net/manual/en/function.include.php.
- The `include` statement is used to include and evaluate the specified file during the execution of the script.

## 6.2.17 Watch Video Page:
 
![img_120.png](Images/img_120.png)

PHP Section:
1.Connection and Cookie Handling:
   - The code includes the connection script and checks if a user ID is available in cookies.
   - It also retrieves the video ID from the URL (GET parameter) and sanitises  it for security.
   - If the user ID or video ID is not available, it redirects the user to the home page.
2. Like/Dislike Functionality:
   - It handles the like/dislike functionality for the video content.
   - When the user likes the content, it adds a record to the database. If the user has already liked the content, it removes the like.
   - It also checks if the user is logged in before allowing them to like/dislike.
3. Comment Handling:
   - It handles adding, editing, and deleting comments for the video content.
   - When adding a comment, it ensures the user is logged in, sanitises  the comment text, and adds it to the database.
   - Editing and deleting comments are also handled securely, verifying the existence of the comment before making changes.
 
## Editing Comment 

![img_121.png](Images/img_121.png)

HTML Section:
1.Video Display:
   - It retrieves video details from the database based on the video ID and displays them, including the video player, title, description, tutor information, likes count, and a download link for homework (if available).
2.Comment Section:
   - Users can add comments through a form, which is submitted via POST method.
   - Comments are displayed below the video, showing the commenter's name, timestamp, and the comment text.
   - Users can edit or delete their own comments, with appropriate buttons provided for each comment.
 
## Watch video function code 

![img_122.png](Images/img_122.png)

### References:
Php.net. (2019g). PHP: PDO - Manual. [online] Available at: https://www.php.net/manual/en/book.pdo.php.
www.php.net. (n.d.). PHP: Filter - Manual. [online] Available at: https://www.php.net/manual/en/book.filter.php.
Font Awesome 5 (2017b). Font Awesome 5. [online] Fontawesome.com. Available at: https://fontawesome.com/.
OWASP (2021). OWASP Top Ten. [online] Owasp.org. Available at: https://owasp.org/www-project-top-ten/.
MDN Web Docs. (n.d.). MDN Web Docs. [online] Available at: https://developer.mozilla.org/.
W3Schools (2019). PHP Form Handling. [online] W3schools.com. Available at: https://www.w3schools.com/php/php_forms.asp.

## 6.2.18 Teacher’s Profiles Page:

![img_123.png](Images/img_123.png)

PHP Section:
1.Connection and Cookie Handling:
   - It includes the connection script to establish a connection to the database.
   - Checks if a user ID cookie exists and sets the `$user_id` variable accordingly.
2.Fetching Tutors:
   - Retrieves a list of all tutors from the database using a SELECT query.
   - For each tutor, it fetches additional information such as the number of playlists, contents, likes, and comments associated with that tutor.
 
## Connect PHP

![img_124.png](Images/img_124.png)

HTML Section:
1.Teacher Section:
   - Displays a heading indicating "Expert Tutors".
   - Includes a form for searching tutors, which submits to a page named `search_tutor.php`.
   - Contains a box-container to display information about each tutor.
2. Teacher Boxes:
   - For each tutor fetched from the database, it displays a box containing:
     - Tutor name and profession.
     - Total number of courses (playlists) created by the tutor.
     - Total number of videos (contents) created by the tutor.
     - Total number of likes received by the tutor's content.
     - Total number of comments received by the tutor's content.
     - A button to view the tutor's profile, which submits a form to `tutor_profile.php` with the tutor's email as a hidden input.
3. Handling Empty Result:
   - If no tutors are found in the database, it displays a message indicating "no tutors found!".
 
## Video like

![img_125.png](Images/img_125.png)
 
## Profile

![img_126.png](Images/img_126.png)

### References:
Php.net. (2019h). PHP: PDO - Manual. [online] Available at: https://www.php.net/manual/en/book.pdo.php.
Font Awesome 5 (2017c). Font Awesome 5. [online] Fontawesome.com. Available at: https://fontawesome.com/.
OWASP (2021b). OWASP Top Ten. [online] Owasp.org. Available at: https://owasp.org/www-project-top-ten/.
W3Schools (2019b). PHP Form Handling. [online] W3schools.com. Available at: https://www.w3schools.com/php/php_forms.asp.

## 6.2.19 Contact Page/Submission Page:

![img_127.png](Images/img_127.png)

PHP Section:
1.Connection and Cookie Handling:
   - It includes the connection script to establish a connection to the database.
   - Checks if a user ID cookie exists and sets the `$user_id` variable accordingly.
2.Form Submission Handling:
   - Processes form submission when the submit button is clicked.
   - Sanitises  user input (name, email, number, message, tutors_id) to prevent potential security vulnerabilities.
   - Handles file upload for homework submission, if provided.
   - Checks if a duplicate message already exists in the database based on name, email, number, message, tutors_id, and homework_file.
   - Inserts a new message into the database if no duplicate is found.
   - Displays appropriate messages to the user indicating the success or failure of the message submission.
 
## Database connect

![img_128.png](Images/img_128.png)

HTML Section:
1.Contact Form:
   - Displays a form with input fields for the user to enter their name, email, number, message, and upload homework file.
   - Provides a dropdown list to select a teacher (`tutors_id`) from the list fetched from the database.
   - Upon form submission, it sends the data to the same page for processing.

 
## Contact

![img_129.png](Images/img_129.png)

### References:
Php.net. (2019i). PHP: PDO - Manual. [online] Available at: https://www.php.net/manual/en/book.pdo.php.
Php.net. (2022). PHP: Handling file uploads - Manual. [online] Available at: https://www.php.net/manual/en/features.file-upload.php.
W3Schools (2019c). PHP Form Handling. [online] W3schools.com. Available at: https://www.w3schools.com/php/php_forms.asp.

### 6.2.20 Comments Code:
 
![img_130.png](Images/img_130.png)

PHP Section:
1. Database Connection and Cookie Handling:
   - Includes the connection script to establish a connection to the database.
   - Checks if a user ID cookie exists, indicating whether the user is logged in or not.
2. Comment Deletion:
   - Handles comment deletion if the `delete_comment` form is submitted.
   - Sanitises  the comment ID from the form input.
   - Checks if the comment exists in the database.
   - Deletes the comment if it exists, otherwise, displays a message indicating that the comment is already deleted.
3. Comment Update:
   - Handles comment updates if the `update_now` form is submitted.
   - Sanitises  the comment ID and updated comment text from the form input.
   - Checks if the updated comment already exists in the database.
   - Updates the comment if it doesn't already exist, otherwise, displays a message indicating that the comment is already added.
 
## Comments code

![img_131.png](Images/img_131.png)

HTML Section:
1. Edit Comment Section:
   - If the `edit_comment` form is submitted, it retrieves the comment ID and fetches the comment details from the database.
   - Displays a form to edit the comment with the current comment text pre-filled.
2. Comments Section:
   - Retrieves comments associated with the logged-in user.
   - Displays each comment along with the associated content title and date.
   - Provides options to edit or delete the comment if the user is the author of the comment.

References:
Php.net. (2019j). PHP: PDO - Manual. [online] Available at: https://www.php.net/manual/en/book.pdo.php.
W3Schools (2019d). PHP Form Handling. [online] W3schools.com. Available at: https://www.w3schools.com/php/php_forms.asp.

## 6.2.21 Search Teacher Code:
 
![img_132.png](Images/img_132.png)

PHP Section:
1. User Authentication:
   - Checks if a user ID is available in cookies to determine if the user is logged in.
   - If the user is not logged in, typically there should be a redirect to the login page or some other appropriate handling.

2. Search and Display Tutors:
   - Handles form submission for searching tutors (`search_tutor_btn`).
   - Sanitises  the search term (`search_tutor`) to prevent SQL injection.
   - Executes a database query to search for tutors whose names contain the search term using the `LIKE` operator.
   - Retrieves relevant information about each tutor such as their name, profession, and counts of playlists, videos, likes, and comments.
   - Displays the results in HTML format, including the tutor's name, profession, and various counts, with an option to view the tutor's profile.
 
## Search teacher name code

![img_133.png](Images/img_133.png)

HTML Section:
1. Search Form:
   - Provides a form (`search-tutor`) for users to input their search query to find tutors.

2. Tutor Display Section:
   - Displays the search results if the user has submitted a search query.
   - If there are results, it loops through each tutor found and displays their information, including name, profession, counts of playlists, videos, likes, and comments.
   - If no results are found, it displays a message indicating that no results were found.
   - If no search query has been submitted, it displays a message prompting the user to search for something.

References:
Php.net. (2019k). PHP: PDO - Manual. [online] Available at: https://www.php.net/manual/en/book.pdo.php.
W3Schools (2019e). PHP Form Handling. [online] W3schools.com. Available at: https://www.w3schools.com/php/php_forms.asp.

## 6.2.22 User JS(Java Script);
 
## Video Active

![img_135.png](Images/img_135.png)

1. Getting References to DOM Elements:
   - `document.body`: Retrieves a reference to the `<body>` element.
   - `document.querySelector('.header .flex .profile')`: Retrieves a reference to the profile section within the header.
2. User Button Click Event Handler:
   - Attaches an event handler to the element with the ID `user-btn`, typically a button.
   - When the button is clicked, it toggles the presence of the `active` class on the profile section. This likely triggers a visual effect like showing or hiding the profile section.
3. Input Number Handling:
   - Finds all input elements with the type `number`.
   - For each input element found, it attaches an event handler to the `oninput` event.
   - When the user inputs a value, it checks if the length of the value exceeds the `maxLength` attribute of the input element.
   - If it does, it slices the value to fit the maximum length, preventing the user from entering more characters than allowed.
4. Window Scroll Event Handler:
   - Attaches an event handler to the `onscroll` event of the window.
   - When the user scrolls the window, it removes the `active` class from the profile section and potentially from other elements such as a search form.
   - If the window width is less than 1200 pixels, it also removes the `active` class from a sidebar and the body element.

### References:
MDN Web Docs. (n.d.). Document Object Model (DOM). [online] Available at: https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model.
MDN Web Docs. (n.d.). Introduction to events. [online] Available at: https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Building_blocks/Events.
MDN Web Docs. (n.d.). Document.querySelector(). [online] Available at: https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelector.
developer.mozilla.org. (n.d.). Element.classList - Web APIs | MDN. [online] Available at: https://developer.mozilla.org/en-US/docs/Web/API/Element/classList.

## 6.2.23 User CSS Code:

![img_136.png](Images/img_136.png)

Main Code:
1. Font Import: 
   - The `@import` rule is used to import the Nunito font from Google Fonts.
   - The specified font weights (`200`, `300`, `400`, `500`, `600`) are imported for later use in the stylesheet.
2. CSS Variables:
   - Custom properties (CSS variables) are declared using the `:root` pseudo-class. These variables define various colours and styles used throughout the stylesheet.
   - For example, `--main-colour`, `--red`, `--black`, etc., are defined with corresponding colour values.
3. Global Reset:
   - The `*` selector with various properties is used to reset default styles for all elements. This helps ensure consistent styling across different browsers.
4. Scrollbar Styling:
   - Scrollbar styles are customised using vendor-specific pseudo-elements like `::-webkit-scrollbar`.
5. Responsive Design:
   - Media queries (`@media`) are used to apply styles based on the viewport width.
   - For example, certain styles are adjusted for smaller screens using media queries with max-width conditions.
6. Layout Styling:
   - The layout is defined using various CSS properties like `display`, `position`, `padding`, `margin`, and `background-colour`.
   - Sections, headers, footers, sidebars, and other layout components are styled accordingly.
7. Typography:
   - Font family (`font-family`) and text styles (`font-size`, `colour`, `text-align`, `text-transform`, etc.) are specified for different elements to ensure consistent typography throughout the website.
8. Component Styling:
   - Different components like buttons, forms, messages, thumbnails, etc., are styled with appropriate padding, margin, border-radius, colours, and hover effects.
9. Transition Effects:
   - Transition effects (`transition`) are applied to certain elements to create smooth transitions between different states, such as hover or active states.
10. Pseudo-classes and Elements:
    - Pseudo-classes like `:hover` are used to define styles for elements in specific states.
    - Pseudo-elements like `::selection` are used to style certain parts of elements, like text selection.

## 6.2.24 SQL Database File:
 
![img_137.png](Images/img_137.png)

This SQL dump script creates and populates several tables for a hypothetical online course management system. Let's break down the main parts of the code and provide explanations:

1. Table Creation:
   - The script begins with the creation of several tables, including `bookmark`, `comments`, `contact`, `content`, `likes`, `playlist`, `tutors`, and `users`.
   - Each table has its own set of columns with specified data types and constraints.
2. Table Population:
   - After creating the tables, the script populates some of them with initial data.
   - The `content` table is populated with a single record, representing a piece of course content. It includes information such as title, description, video link, thumbnail link, homework file link, date, and status.
   - The `playlist` table is populated with a single record, representing a playlist associated with the course content.
   - The `tutors` table is populated with a single record, representing a tutor who created the course content. It includes information such as name, profession, email, and password.
   - The `users` table is populated with a single record, representing a user who has registered for the course. It includes information such as name, email, and password.
3. SQL Syntax:
   - SQL statements are used to define the database schema, insert data into tables, and set configurations.
   - Each SQL statement ends with a semicolon (`;`).
4. Comments:
   - The script includes comments at the beginning indicating the version of phpMyAdmin used, server details, and generation time.
   - Each table creation statement is preceded by comments indicating the table name and structure.

References:
- The script uses SQL statements compatible with MariaDB (Server version: 10.4.32-MariaDB) and PHPMyAdmin (version 5.2.1).
MySQL (2019). MySQL :: MySQL Documentation. [online] Mysql.com. Available at: https://dev.mysql.com/doc/.
MariaDB KnowledgeBase. (n.d.). MariaDB Knowledge Base. [online] Available at: https://mariadb.com/kb/en/.
docs.phpmyadmin.net. (n.d.). Welcome to phpMyAdmin’s documentation! — phpMyAdmin 5.2.0-dev documentation. [online] Available at: https://docs.phpmyadmin.net/en/latest/.

## 7.Testing 
### Test Case 

| Test case number | Description                       | Preconditions                               | Test Steps                                                                    | Expected Results                                               | Actual Results |
|------------------|-----------------------------------|---------------------------------------------|--------------------------------------------------------------------------------|----------------------------------------------------------------|----------------|
| 1                | User Login                        | User is registered with valid credentials   | Navigate to login page, input username and password, click 'Login'            | User is logged into their dashboard                            | Passed         |
| 2                | User Registration                 | User is not registered                      | Navigate to registration page, fill out registration form, submit form        | User is registered and redirected to login page                | Passed         |
| 3                | Teacher Login                     | Teacher account is set up                   | Navigate to teacher login page, enter credentials, submit                     | Teacher is logged into their dashboard                         | Passed         |
| 4                | Teacher Registration              | Teacher account is not registered           | Navigate to teacher registration page, fill out registration form, submit     | Teacher is registered and can log in                           | Passed         |
| 5                | Video Upload by Tutor             | Tutor is logged in                          | Navigate to upload interface, select video file to upload, upload video       | Video is uploaded and listed in tutor's content area           | Passed         |
| 6                | Homework Submission by Student    | Student is logged in and homework task exists | Navigate to course page, upload homework file, submit homework                | Homework is uploaded and confirmation message is displayed     | Passed         |
| 7                | Download Homework                 | Homework files are available                 | Go to course content, click on 'Download Homework' link                        | Homework file downloads to user's system                       | Passed         |
| 8                | Commenting on Video               | User is logged in and video is available     | Play video, enter comment in comment box, post comment                         | Comment appears under the video                                | Passed         |
| 9                | Video Like Feature                | User is logged in and video is available     | Play video, click 'Like' button                                                | Like count updates accordingly                                 | Passed         |
| 10               | User Profile Update               | User is logged in                            | Navigate to profile settings, update profile details, save changes             | Profile is updated with new information                        | Passed         |
| 11               | Teacher Dashboard Accessibility   | User is logged in as a teacher               | Navigate to teacher dashboard, access various dashboard features               | Dashboard features are accessible and functional               | Passed         |
| 12               | Course Creation by Tutor          | Tutor is logged in                           | Navigate to course creation page, enter course details, submit course creation form | Course is created and appears in course listings               | Passed         |
| 13               | User Logout                       | User is logged in                            | Click on 'Logout' button                                                       | User is logged out and redirected to the homepage              | Passed         |
| 14               | Teacher Search by Students        | Students are logged in                       | Use search feature to find teachers by name, submit search                     | Search returns teacher profiles matching the query             | Passed         |
| 15               | Delete Comment                    | User (teacher or student) has posted a comment | Navigate to the comment section, select a comment to delete, confirm deletion | Comment is deleted and no longer appears in the section        | Passed         |
| 16               | Edit Comment                      | User (teacher or student) has posted a comment | Navigate to the comment section, select a comment to edit, submit edited content | Comment is updated with new text                               | Passed         |
| 17               | Edit Dashboard Features by Teacher| Teacher is logged in                         | Access dashboard, modify layout or content, save changes                       | Dashboard updates and reflects new changes                     | Passed         |
| 18               | Incorrect Password Entered        | User is attempting to log in                 | Enter incorrect password, submit login form                                    | Error message about incorrect credentials is displayed         | Passed         |
| 19               | Website Accessibility Across All Browsers | User has a computer with internet access | Access the website from different web browsers on the computer                 | The website functions correctly and is accessible in all browsers | Passed       |
| 20               | Contact Teacher Feature           | Student is logged in and has feedback for the teacher | Navigate to the teacher's profile, use the contact form to send feedback including name and homework | Teacher receives feedback with student's name and homework details | Passed    |

The Hyper Learning Platform was created through a detailed testing strategy using both black box and white box testing methods to validate that the software met all required technical and functional specifications. I designed a comprehensive test case table on Canva to ensure an organised and clear approach of conducting tests. This study is meant to show how these techniques were combined to meet the rigorous academic as well as practical standards set for this project.

## Black Box Testing

This evaluation looked at the functionality of the platform from an end-user’s perspective by concentrating on what the software does rather than how it does so. It was important in validating those parts of the application that face users:

1. **Functional Testing:**
   I tested each feature for correct operation through execution of test cases simulating end user actions i.e., login, registration, video upload, content engagement etc. For example; Registration process (Test Case #2) has been tested under different scenarios to verify its acceptance only for valid registrations and provision of appropriate feedback on wrong entries.

2. **Usability Testing:**
   During this period, I evaluated all aspects of user interface (UI) design and navigation in order to examine whether they are easily understandable or not. Such tests involved among others checking accessibility of courses through critical UI components like interactive functions such as video likes and comments as well as teacher dashboard robustness in managing upload visibility controls over contents. Each functionality ranging from user authentication & dashboard navigation down to content interaction & profile management has been extensively verified. Course creation, file management, teacher search capacity across various browsers were also considered while carrying out comment moderation so as to ensure smooth running throughout. Additionally, 'Contact Teacher' feature was also verified having students communicate with their teachers effectively through it. All these tests were systematically recorded with successful outcomes being labelled "Passed" hence signifying readiness for use plus user centredness in design.

3. **Acceptance Testing:**
   At this stage under black-box method, I involved real potential users who performed acceptance tests to verify whether all their requirements were met by the software or not, besides this also indicated its fitness for purpose in education.

## White Box Testing

This technique allowed me to examine internal structures and workings of the application thus ensuring code strength and correctness alongside black box approach:

1. **Unit Testing:**
   In unit testing, I checked each unit of code on an individual basis so as to ensure they work correctly; for example, server side logics like user authentication could be tested here as well data processing algorithms among others. By doing this, any part within the codebase would easily be identified, isolated, diagnosed and fixed leading to stability and reliability of the whole system.

2. **Integration Testing:**
   Once units have been tested then focus shifts towards how different modules interact with one another after being integrated; mainly used when there is interaction between modules that cross-communicate through database access or share the same functionalities.

3. **Code Coverage Analysis:**
   To identify areas which were not tested enough or at all, code coverage tools were employed; this helped in ensuring thoroughness during testing by showing where more effort should be directed

### Critical Assessment and Knowledge/Practice Contribution

The choice to adopt black box and white box testing methodologies during the development process was strategic rather than just procedural. These approaches ensured that a full evaluation of the user experience as well as the underlying architectural integrity of the system was done. My input to educational technology is significant because I made sure all parts of this platform were functional and strong thereby showing how comprehensive testing protocols can be integrated effectively.

The testing phase was very detailed; it covered everything from backend logic validation up to user interface assessments. This means that not only did the platform meet immediate functional requirements but also became scalable and maintainable too. It is clear that when quality becomes more important in software development such projects act as useful templates for future ventures within educational technology.

I matched these methods with what the project demanded, hence reflecting my adherence to the original brief’s high standards while at the same time adding much into general knowledge which will improve on practices relating with development in educational technology. What this project shows is that if you carefully plan your tests and execute them well, you will end up creating a strong educational system that can withstand any amount of use without compromising its effectiveness; thus proving once again that combining black box with white box approaches to testing have never been futile in any given scenario.

---

## 7.2 Test methodology

One of the key factors in creating a successful platform is taking the feedback constructively. The same applies to the creation of the Hyper Learning Platform. Its developers were able to adopt different methods for testing and consider various sources of feedback so as to enhance it. These experts did not only use their skills but also incorporated those of non-experts who played a significant role in this process.

### The Importance of Feedback Mechanisms

The involvement of expert and non-expert users was critical during the testing phase. Additionally, I used my understanding as a tutor and prior work experience with Learninco while developing an educational platform where websites were created by me before acting as web developer where I have built websites previously which came in handy. Google Forms surveys were then used throughout all stages of development systematically collecting user responses for analysis later on; these surveys were designed in such a way that they could capture both qualitative and quantitative data related to user satisfaction, functional effectiveness as well as usability.

My parents being non-experts served as invaluable testers at early stages giving important input that helped identify features which are friendly to users without strong technical background areas they may find difficult to navigate through initially. It was therefore necessary at this point to keep modifying the user interface until we reached one which proved intuitive enough based on their input.

### Prototyping and Iterative Testing

From day one there had been an understanding that prototyping would be essential if success was anything near guaranteed; thus prototyping became a very crucial part in the development process because it allowed us see whether or not our ideas could work practically especially concerning video uploading ,commenting among others related to the homework submission process . In order for any feature within an application like this one should undergo several rounds of test so as to ensure that everything works perfectly without causing any problem along way while using them thereby making sure more than expected functionality has been achieved.\`

Various important changes were made to the platform as a result of feedback from many experts’ reviews and user surveys. With this in mind, what I did was make the navigation flow simpler and added more support features so that users can learn better. Also, the system was modified for improved accessibility in compliance with web standards for making content accessible, which makes it possible for people with various disabilities to use it too. These were necessary adjustments that needed to be made if we wanted an educational environment that is not only easy for everyone to use but also encompasses all types of learners.

### Testing Result and Quality Assurance

A difficult and comprehensive process of testing was implemented in every part of the Hyper Learning Platform so that it could operate smoothly in different devices and browsers. This wide-ranging system not only ensured uniformity for users but also included investigations on security strength to protect unauthorised access into user data which is an important aspect of trustworthiness in any educational platform.

### Knowledge Contribution and Practicality

The methodical approach used to test the Hyper Learning Platform has contributed greatly towards theoretical knowledge as well as practical applications within the field of educational technology. Through blending rigorous testing processes with elaborate feedback from real world users and professionals, this project demonstrated how theoretical knowledge can be translated into innovative educational solutions that work on the ground. In addition to meeting strict academic requirements, it also established a precedent for other projects in this area by showing why they must involve thorough tests together with active involvement of users during development stages if they are to become effective tools for learning. Thus, it can be said that through following all steps required during its design phase up to final implementation; such a project acts as a yardstick upon which many others should be judged, especially those touching various aspects surrounding teaching methods supported by different technological devices.

---

## 8. Conclusions and reflections

This comprehensive reflection on the Hyper Learning Platform project evaluates my whole project lifecycle from inception to deployment, reviewing the accomplishments against the initial objectives as well as recognizing areas for growth and wider implications for future developments.

### Project Lifecycle and Methodology

The project went through systematic planning, designing, implementing and testing stages using an agile methodology that allowed for flexibility in response to unforeseen challenges and incorporation of new insights throughout. Such a dynamic development environment was necessary for the project to remain relevant and keep its momentum; however this adaptability sometimes caused scope creep whereby certain features were revised more than once leading to increase in timeline and allocation of more resources. In hindsight it may have helped if we had defined our scopes strictly at the beginning while sticking to original timelines.

### Application Functionality and User Experience

The platform was designed for both teachers and students, who were kept on board with most functional requirements met including strong e-learning capabilities like course management, video interaction or user security among others. These features were improved through continuous testing to ensure they meet users’ needs while being easy to use. Nevertheless early versions indicated that people with less tech-savviness found it hard to navigate through different sections of our site easily thus emphasising the necessity for inclusive design so that everyone can comfortably use it regardless of their level of technological literacy. As such I plan on adding instructional videos for teacher login as well as student login where every time they sign in there will be a tutorial video tailored specifically towards their role thus ensuring personalised guidance on how best to utilise navigate this platform basing on various functionalities useful teachers vis-à-vis students.

### Technical Challenges and Solutions

During development of an e-learning platform several user experience issues were encountered such as intermittent failure in comment registration; saved videos not displaying on dashboard; unreliable teacher registration process; deleted comments reappearing upon re-login or having press “Contact Us” button twice etcetera which required AJAX calls together with server-side scripts handling comments adjusted reliability wise; optimization database queries for video display among other things. Also we had to overhaul registration form handling with strong error checking as well use transactional database operations so that deleted comments can be made permanent besides debugging JavaScript event handlers for contact form to ensure submit button works on first click. These interventions greatly improved stability as well as user satisfaction with the system.

### Research Insights and Contributions

Initial research phase provided key knowledge about effective e-learning practices highlighting interactive content and responsive design needs which influenced user-centred design approach taken in this platform development process thus ensuring its alignment with current educational requirements. Besides being a worthwhile example of future educational software development, the project has made significant contributions towards the educational technology field by showcasing integration of multimedia content alongside interactive tools.

### Strengths, Weaknesses, New Knowledge

**Strengths**
The Hyper Learning Platform was shown to have a lot of strengths, mainly through their thorough testing process which made sure that all user interactions were working properly. Its dependability can be seen in the lack of bugs and the ease with which things like homework upload, video management and form submission can be carried out on the platform. One thing that should be mentioned is that user experience was greatly improved by making single click submissions possible from any page under ‘Contact Us’. Another improvement worth noting is how they integrated video thumbnails into their courses so as not only make them look better but also increase student involvement by making the content visually appealing.

**Weaknesses**
The undertaking had its weaknesses too; most of which were related to teacher-student communication. Commenting back and forth wasn’t the best method when it came to dynamic interactions in a learning context. Without an instant messaging feature, the whole level of urgency and efficiency between educators and learners was brought down by several notches. Such a thing could be improved upon by introducing a chat dedicated to this purpose where feedback is given in real time as well as discussions held thus making education more lively.

**New Skills and Knowledge**
I learned many new skills during my time working on the Hyper Learning Platform, as well as gaining a deeper understanding of some technologies. Some notable technical competencies that I gained include:

* **Video Management:** This involved creating functionalities for uploading videos and being able to switch them from active or inactive so that only certain people could see them. This gave teachers more control over what content was visible at any given time.
* **PHP & Database Integration:** Through using PHP in managing server side logic coupled with database interaction, I got better at backend development hence enabling dynamic content management capabilities for the platform.
* **Responsive Design\*\*:** To ensure accessibility across different devices with varying screen sizes, CSS Flexbox was employed when crafting responsive layouts throughout the entire system. This knowledge area was self taught through sites like W3Schools along with youtube tutorials.

All these additional skills not only served their purpose in improving how well the Hyper Learning Platform ran but also helped me grow personally since I now have a broader range of skills that can apply towards other projects within the educational technology sphere .

### Future Directions

**What I would like to improve on:**

* Adding private direct chat between teacher and student on “Contact Us” page – The current setup limits communication options thus failing to keep pace with ever changing web technologies thereby decreasing overall effectiveness. Therefore it should adapt by including advanced communication features.
* Live chat should be introduced because it could completely change everything we know about teaching online; students could get to interact with their teachers in real time which is good for feedback and also creates a more collaborative environment where everyone learns from each other. And since students need to talk among themselves as well as ask questions, I believe that addition of group chat functionalities will foster this hence promoting community based learning.

### Afterthoughts

Developing the Hyper Learning Platform was challenging but at the same time very rewarding because it taught me a lot about technical skills within the education sector and project management too. Therefore, not only did it meet all practical academic requirements but also served as excellent groundwork for future educational technology driven projects.
This part of my reflection shows how far we have come with our project while highlighting what needs improvement or further attention if similar systems are to be introduced into other institutions or settings beyond this one school alone.

---

## 9. References

Include a list of cited in your text items (books, papers, websites, etc.). Use Harvard style for the purpose, or any other preferred standard referencing style.

* **Bhardwaj, P., Gupta, P.K., Panwar, H., Siddiqui, M.K., Morales-Menendez, R. and Bhaik, A. (2021).** Application of Deep Learning on Student Engagement in e-learning environments. Computers & Electrical Engineering, 93, p.107277. doi:[https://doi.org/10.1016/j.compeleceng.2021.107277](https://doi.org/10.1016/j.compeleceng.2021.107277).
* **K, H. (2023).** STUDENT ENGAGEMENT IN VIRTUAL CLASS ROOMS | Asian Journal of Allied Health Sciences. journals.uol.edu.pk. \[online] Available at: [https://journals.uol.edu.pk/AJAHS/article/view/800](https://journals.uol.edu.pk/AJAHS/article/view/800) \[Accessed 23 Apr. 2024].
* **Lee, J., Song, H.-D. and Hong, A. (2019).** Exploring Factors, and Indicators for Measuring Students’ Sustainable Engagement in e-Learning. Sustainability, 11(4), p.985. doi:[https://doi.org/10.3390/su11040985](https://doi.org/10.3390/su11040985).
* **Shah, R.K. and Barkas, L.A. (2018).** Analysing the impact of e-learning technology on students’ engagement, attendance and performance. Research in Learning Technology, 26(0). doi:[https://doi.org/10.25304/rlt.v26.2070](https://doi.org/10.25304/rlt.v26.2070)
* **Wills, G. (2021)** (PDF) exploring the impact of gamification on student engagement and involvement with e-learning systems, gamification on student engagement within e-learning systems. Available at: [https://www.researchgate.net/publication/334083351\_Exploring\_the\_impact\_of\_gamification\_on\_student\_engagement\_and\_involvement\_with\_e-learning\_systems](https://www.researchgate.net/publication/334083351_Exploring_the_impact_of_gamification_on_student_engagement_and_involvement_with_e-learning_systems)  (Accessed: 01 April 2024).
* **Abdulaziz Alsubhi, M., Sahari, N. and Tengku Wook, T.S.M. (2020).** A Conceptual Engagement Framework for Gamified E-Learning Platform Activities. International Journal of Emerging Technologies in Learning (iJET), 15(22), p.4. doi:[https://doi.org/10.3991/ijet.v15i22.15443](https://doi.org/10.3991/ijet.v15i22.15443).
* **Kwiatkowska, W. (2019).** INTERACTIVITY OF E-LEARNING AND THE MOTIVATION OF LEARNERS. E-learning: Unlocking the Gate to Education around the Globe, BESEDA, J, ROHLÍKOVÁ, L., DUFFEK, V. (eds.). \[online] Available at: [https://www.academia.edu/43786127/INTERACTIVITY\_OF\_E\_LEARNING\_AND\_THE\_MOTIVATION\_OF\_LEARNERS](https://www.academia.edu/43786127/INTERACTIVITY_OF_E_LEARNING_AND_THE_MOTIVATION_OF_LEARNERS) \[Accessed 21 Apr. 2024].
* **Montgomery, A.P., Hayward, D.V., Dunn, W., Carbonaro, M. and Amrhein, C.G. (2015).** Blending for student engagement: Lessons learned for MOOCs and beyond. Australasian Journal of Educational Technology, 31(6). doi:[https://doi.org/10.14742/ajet.1869](https://doi.org/10.14742/ajet.1869).
* **Natrah Aziz, N.H., Haron, H. and Fathiyah Harun, A. (2020).** ICT-supported for participatory engagement within E-learning community. Indonesian Journal of Electrical Engineering and Computer Science, 20(1), p.492. doi:[https://doi.org/10.11591/ijeecs.v20.i1.pp492-499](https://doi.org/10.11591/ijeecs.v20.i1.pp492-499).
* **Silburn, J., Flack, M., Bridgeman, S. and Warwick, R. (2012).** Embedded Academic Language and Learning support via an e-learning tool. Journal of Academic Language and Learning, \[online] 6(3), pp.A36–A47. Available at: [https://journal.aall.org.au/index.php/jall/article/view/191](https://journal.aall.org.au/index.php/jall/article/view/191) \[Accessed 21 Apr. 2024].
* **Latif, S. (2016).** Learning Engagement in Virtual Environment. International Journal of Computer Applications, 148(11), pp.7–13. doi:[https://doi.org/10.5120/ijca2016911289](https://doi.org/10.5120/ijca2016911289).
* **K. Sahu, P.D. (2016)** Underlying factors of student engagement to ... - emerald insight, Underlying factors of student engagement to E-learning. Available at: [https://www.emerald.com/insight/content/doi/10.1108/JRIT-09-2022-0058/full/pdf](https://www.emerald.com/insight/content/doi/10.1108/JRIT-09-2022-0058/full/pdf) (Accessed: 21 April 2016).
* **Emerald.com. (2019).** Journal of Research in Innovative Teaching & Learning | Emerald Insight. \[online] Available at: [https://www.emerald.com/insight/publication/issn/2397-7604](https://www.emerald.com/insight/publication/issn/2397-7604).
* **Kurhila, J., Miettinen, M., Nokelainen, P. and Tirri, H. (n.d.).** Enhancing the Sense of Other Learners in Student-Centred Web-Based Education. \[online] Available at: [https://citeseerx.ist.psu.edu/document?repid=rep1\&type=pdf\&doi=ef6284342879dc83d79d819aa0c453f2fee661da](https://citeseerx.ist.psu.edu/document?repid=rep1&type=pdf&doi=ef6284342879dc83d79d819aa0c453f2fee661da) \[Accessed 21 Apr. 2024].
* **Rivera-Mamani, G.F. (2024)** (PDF) impact of modern technology in Education, The Extent Implementation of Modern Technology and the Educational Imperatives for Teachers in Abu Dhabi. Available at: [https://www.researchgate.net/publication/325086709\_Impact\_of\_modern\_technology\_in\_education](https://www.researchgate.net/publication/325086709_Impact_of_modern_technology_in_education) (Accessed: 21 April 2024).
