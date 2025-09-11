# Data Engineer interviews: Everything you need to prepare
This guide is a summary of the [Technical Interview Handbook](https://www.techinterviewhandbook.org/software-engineering-interview-guide/) adapted for Data Engineering interviews. It includes common questions, topics, and resources to help you prepare for your interviews.

In summary, we will go over the following topics:
1. How to be shortlisted for interviews
2. Finding out about the interview format
3. Mastering one programming language

## 1. How to be shortlisted for interviews
You need to have a strong resume. Period. Otherwise, you won't even get to the interview stage. 
Companies get millions of applications, and they need to filter them out.
- Only use Word or Google Docs to create and edit your resume;
- Export it as PDF;
- Use a common standard template, don't worry about being original, because ATS tools are made to read standard templates;
- Do not use headers or footers, instead, reduce margins if you need more space;
- Use standard fonts such as Arial, Calibri or Garamond with minimum size of 10;
- Use sections;

### How to structure your resume (e.g.: sections 101)?
The main sections of your resume should be:
- Start with a headline such as "Data Engineer with 5 years of experience leading teams", this section will contain your professional summary;
    Ask yourself:
    - Does the headline has less than 10 words?
    - Does this professional summary summarize your entire professional experience?
    - Does it leave a strong first impression?
    - Does it make the recruiter want to read more?
    - Does it align with the job description you are applying for?
    - Does it start with the best selling points about you (including key skills and achievements)?
    - Does it has less than 50 words?
    - Does it use an active voice (you are the subject that does the action)?
    - Does it use action words (e.g., "led", "developed", "designed")?
    - Does it start describing your job role (e.g., "Data Engineer")?
- Next, add your **Contact Information**, including LinkedIn, GitHub and portfolio website if you have one;
    Ask yourself:
    - Is your name at the top of the resume?
    - Does it include your phone number?
    - Does your phone number is formatted correctly (e.g., +1 (123)456-7890)?
    - Does it include your location (city, state, country)?
    - Does it include your email address (preferably gmail)?
    - Does it include your LinkedIn profile URL?
    - Does it include your GitHub profile URL?
    - Does it include your portfolio website URL (if you have one)?
    - Does it use | to separate different contact information?
- Next, add your **Skills**, including programming languages, tools, and technologies you are proficient in;
    - Is it structured as `Skill Summary: List of skills separated by |`?
    - Does it contains *programming languages*, *databases*, *frameworks*, etc?
- Next, add your **Work Experience**, including your job title, company name, location, and dates of employment. Use bullet points to describe your responsibilities and achievements;
    Ask yourself:
    - Does it start with your most recent job?
    - Does every job contains company, location, job title, start and end dates formatted as `MMM YYYY` (e.g.: Sep 2025) and separated by |?
    - Does it contain the scope of your role?
    - Does it contain a list of achievements (not responsibilities) with following structure `Summary: Action + ... + quantifiable outcome`?
- Next, add your **Education**, including your degree, school name, location, and graduation date;
    Ask yourself:
    - Does it start with your most recent degree?
    - Does it follows the recommended format of:
        ```
        Degree Name and type, Year
        University Name, Location
        GPA: X.XX/4.00 (if 3.5 or above)
        Key achievements: Achievement 1 | Achievement 2 | Achievement 3
        ```?
- Optional sections include **Certifications**, **Projects**, **Publications**, and **Awards**;
    - **Projects** is the most important optional section, try to include at least the 2 most relevant projects;
    Ask yourself:
    - Is it linked to your github or somewhere the recruiter can see the project?

### Additional tips for resume writing
#### Keywords 
Every recruiter quickly scans your resume for keywords that match the job description. Make sure to include relevant keywords from the job description in your resume, especially in the skills and work experience sections.

#### List of action words to use in your resume
| Area          | Power Verbs                                                                                                 |
|---------------|--------------------------------------------------------------------------------------------------------------|
| Communication | Aided, Advised, Clarified, Collaborated, Coordinated, Formulated, Influenced, Mediated, Resolved, Suggested  |
| Creative      | Conceptualized, Created, Designed, Developed, Generated, Improvised, Integrated, Performed, Planned, Visualized |
| Organization  | Achieved, Acquired, Assigned, Coordinated, Delegated, Developed, Established, Evaluated, Organized, Planned, Prepared, Prioritized |
| Leadership    | Coordinated, Designated, Directed, Drove, Established, Executed, Facilitated, Handled, Headed, Improved, Influenced, Initiated, Led, Managed, Organized, Overhauled, Oversaw, Planned, Prioritized, Recognized, Represented, Reviewed |
| Research      | Collected, Computed, Conducted, Critiqued, Diagnosed, Evaluated, Examined, Experimented, Identified, Inspected, Investigated, Monitored, Reviewed, Tested |
| Service       | Advised, Coached, Coordinated, Demonstrated, Mentored, Provided                                              |
| Teaching      | Advised, Clarified, Coached, Evaluated, Inspired, Supported, Taught, Trained                                 |
| Technical     | Architected, Assembled, Built, Constructed, Designed, Developed, Engineered, Enhanced, Implemented, Improved, Increased, Operated, Programmed, Repaired, Restored, Standardized, Upgraded, Utilized |

## 2. Finding out about the interview format
Every company has a different interview format. Some companies have a phone screen, followed by a technical interview, followed by a system design interview, followed by a behavioral interview. Other companies have a different format. The best way to find out about the interview format is to ask the recruiter. 
There are some common interview formats:
- First Screening with Quiz: During the first screening with the recruiter, you may be asked to answer a live quiz with few questions. Common questions include:
    - What is the difference between a database and a data warehouse?
    - What is the difference between ETL and ELT?
    - What is the difference between a star schema and a snowflake schema?
    - What is the difference between batch processing and stream processing?
    - What is the difference between SQL and NoSQL databases?
    - What is the difference between a data lake and a data warehouse?
    - What is the difference between a data engineer and a data scientist?
    - What is the difference between a data pipeline and a data workflow?
    - What is the difference between a data mart and a data warehouse?
    - What is the difference between a data catalog and a data dictionary?
    How to prepare:
    - Take 30 minutes every day to review common questions and answers about data engineering fundamentals;
    - Use flashcards to memorize the answers;
    - Use spaced repetition to review the flashcards;
    - Read blogs and articles about data engineering fundamentals;
- Online coding assessment: This is usually some HackerRank or LeetCode style assessment with 2-3 coding problems to solve in a limited time (usually 60-90 minutes). You may also be asked to answer some multiple choice questions about data structures and algorithms. Common topics include arrays, strings, linked lists, trees, graphs, hash tables, sorting and searching algorithms, dynamic programming, etc.
    How to prepare:
    - Master one programming language (Python, Java, C++, etc);
    - Sharpen your computer science fundamentals (data structures and algorithms);
    - Practice coding interview problems (HackerRank, LeetCode, etc);
- Technical Interview: This is usually a live coding interview with a data engineer or software engineer. You will be asked to solve 1-2 coding problems in a limited time (usually 45-60 minutes).
- System Design Interview: This is usually a live interview with a data engineer or software engineer. You will be asked to design a system or a component of a system. Common topics include designing data pipelines, data warehouses, data lakes, ETL processes, data modeling, etc.
    How to prepare:
    - Master system design interviews;
    - Practice designing systems and components;
    - Hello Interview is a great resource to practice system design interviews;
- Behavioral or Cross Functional Interview: This is usually a live interview with a manager or a team lead. You will be asked about your past experiences, your strengths and weaknesses, your career goals, etc.
    How to prepare:
    - Prepare for behavioral interviews;
    - Use the STAR method to answer behavioral questions;
    - Practice answering behavioral questions with a friend or a mentor;

## 3. Master one programming language
Choose one programming language and master it. Common languages for data engineering include Python, Java and JavaScript. You should be comfortable with the syntax, data structures, algorithms, and libraries of the language you choose. You should also be able to write clean, efficient, and maintainable code.
You must master data structures and algorithms in the language you choose. Common data structures include arrays, strings, linked lists, trees, graphs, hash tables, etc. Common algorithms include sorting and searching algorithms, dynamic programming, etc.
You also need to understand the time and space complexity of your code. You should be able to analyze the time and space complexity of your code using Big O notation.