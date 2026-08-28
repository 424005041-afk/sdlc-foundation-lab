STUDENT WORKSHEET: SDLC, AGILE, DEVOPS & GIT FOUNDATIONS

Course Code / Subject: ____________________________________
Student Name: ___________________________________________
Date: ___________________ Section: _____________________

GitHub Repository URL: [https://github.com/424005041-afk/sdlc-foundation-lab

PART 1: GITHUB ONBOARDING & SETUP VERIFICATION 

Part 1: GitHub Account Creation & Onboarding 
Objective: Set up a centralized remote repository environment for future CI/CD and GitFlow collaboration.
Account Registration 
Go to github.com and click Sign Up.
Enter your academic email address, create a strong password, and select a professional username (e.g., j-perminola).
Complete the verification puzzle and enter the launch code sent to your email.
Profile & Security Setup 
Set your display name to your full name and upload a profile picture.
Go to Settings > Password and authentication and enable Two-Factor Authentication (2FA) using an authenticator app or SMS.
Verification Task 
Click the + icon in the top right and select New repository.
Name the repository sdlc-foundations-lab, set visibility to Public, check Add a README file, and click Create repository.
Copy your public repository URL to submit alongside Part 2.

Task Checklist
[ ] Created GitHub account using academic email.
[ ] Enabled Two-Factor Authentication (2FA) in Settings.
[ ] Created public repository named sdlc-foundations-lab with a README.md.
[ ] Pasted public repository link in the header above.



PART 2: REAL-WORLD ENGINEERING SCENARIOS 
Scenario A: SDLC & Framework Selection

Context: A fintech company wants to release a new peer-to-peer payment feature. A government regulatory agency requires complete compliance auditing before release, but competitors are rapidly capturing market share.
Task:
Compare Waterfall vs. Agile (Scrum) for this launch using the criteria below:
Adaptability & Time-to-Market


Regulatory & Compliance Risk Handling


Choose a hybrid or primary framework (e.g., Scrum vs. Waterfall vs. Spiral). Explain your reasoning in 2–3 sentences.

Framework Comparison Table


Criteria
Waterfall 
Agile (Scrum) 
Adaptability & Time-to-Market


Waterfall is less flexible because requirements are planned early. It can take longer to release the product. 
Scrum is more flexible because the team works in short sprints and can change requirements. It can help release features faster. 
Regulatory & Compliance Risk Handling


Waterfall is good for documentation, approvals, and following fixed requirements. This can make compliance easier to track. 
Scrum can handle changing requirements, but the team needs to include compliance checks and documentation in every sprint. 


2. Framework Recommendation & Justification:
Which primary or hybrid framework (e.g., Scrum, Waterfall, or Spiral) do you recommend for this fintech regulatory project? Explain your choice in 2–3 sentences.

Answer:
I recommend a hybrid approach using Agile Scrum with some Waterfall controls for compliance. Scrum will help the team develop and release the payment feature quickly, while Waterfall-style documentation and approval checkpoints can help make sure the project follows government regulations. This gives the company both flexibility and better compliance control.
Think of it like this:
Scrum = move fast and make changes easily.
Waterfall = document, check, approve, and follow requirements carefully.
Because this is a fintech project, we need both.







Scenario B: DevOps & CI/CD Pipeline Breakdown

Context: A team merges code, but the production app breaks during deployment because testing was done manually on individual laptops rather than in an automated pipeline.
Task:
Identify where the communication and process gap occurred between Dev and Ops.
Map out the automated CI/CD pipeline stages (Plan -> Code -> Build -> Test -> Release -> Deploy ->Operate -> Monitor) and state which stage would catch this bug before it reaches production.

1. Gap Analysis:
Identify where the communication and process breakdown occurred between Dev and Ops.
Answer: The communication and process gap happened because the developers tested the code only on their own laptops and did not use a shared automated testing process. The Operations team received code that had not been tested in an environment similar to production. A CI/CD pipeline would allow the code to be automatically built and tested before deployment.
 Simple explanation
The problem was:
Developer's laptop → "It works on my computer!" → Production → App breaks
A better process is:
Developer → GitHub → Build → Automated Test → Release → Deploy → Production
The automated test gives the team a chance to find the problem before it reaches production.


2. Pipeline Stage Identification:
Fill in the missing stages of the continuous assembly line and circle/bold the stage that catches local testing bugs before production release:


The complete pipeline is:
Plan → Code → Build → Test → Release → Deploy → Operate → Monitor
Therefore, the missing stages are:
Build
Test
Completed answer:
Plan → Code → Build → Test → Release → Deploy → Operate → Monitor
Stage that catches the bug:
TEST
The Test stage catches bugs before the application is released and deployed to production.

Stage
Simple Meaning
Plan
Decide what to build 
Code
Developers write the code 
Build 
Turn the code into a usable application 
Test
Check if the application works 
Release
Prepare the application for release 
Deploy
Put the application into an environment 
Operate
Keep the application running 
Monitor
Watch for problems and performance 



Scenario C: Git Lifecycle & Branching Strategy
1. Data Movement Command Mapping

Write the standard Git command used to transfer code between each environment:

Working Directory ->  Staging Area:git add .


Staging Area -> Local Repository:git commit -m "Add project files" 
Local Repository -> Remote Repository (GitHub):git push 
Remote Repository -> Working Directory:git pull 


2. GitFlow Collision Prevention:
Explain how utilizing Feature Branches and a Develop branch prevents two developers from overwriting each other's code on Main. ( 2 to 3 sentences)

Answer: Feature branches allow each developer to work on their own feature without directly changing the Main branch. The Develop branch can be used to combine and test the different features before they are moved to Main. This helps prevent developers from overwriting each other's code and keeps Main more stable. 

Developer A:

Feature/Login
     ↓
Develop

Developer B:

Feature/Payment
     ↓
Develop

Developer C:

Feature/Login ──┐
                ↓
             Develop
                ↓
             Main
                ↑
Feature/Payment ┘


Instead of both developers working directly on Main, they work on separate branches. 


FINAL SUBMISSION CHECKLIST
[ ] Part 1 checklist completely verified.
[ ] All scenario questions answered clearly.
[ ] Repository set to Public for grading access.



