```mdextension
Title: Introduction to Computer Methods in Physics
Subtitle: PHYS 251<br>Spring, 2027
```

%https://stearnscenter.gmu.edu/knowledge-center/designing-your-syllabus/

# Course Information

* **Day and Time**: M/W 10:30 - 11:45 am
* **First Class**: Wednesday, January 20th
* **Last Class** Monday, May 3rd
* **Location**: Enterprise 274
* **Instructor**: Bob Weigel <[rweigel@gmu.edu](mailto:rweigel@gmu.edu)>
* **Learning Assistant**: Deven Linthicum <[dlinthi@gmu.edu](mailto:dlinthi@gmu.edu)>
* **Office Hour**: M/W 9:30-10:30 am, 259 Planetary Hall; also often available on Discord
* **Course URL**: [http://rweigel.github.io/phys251](http://rweigel.github.io/phys251) (Canvas not used)
* **Credits**: 3 (Lecture)
* **Prerequisite**: PHYS 160 or PHYS 170

* **Catalog Description**: Introduction to using computers in physics based on examples from mechanics and astronomy. Fulfills Mason Core requirement in information technology (all except ethics).

%Quizzes: 
%[1](quizzes/q1.html) |
%[2](quizzes/q2.html) |
%[3](quizzes/q3.html) |
%[4](quizzes/q4.html) |

# Notes

This list of notes will be extended as topics are covered in class.

|
[print](notes/print.html)
|
[math](notes/math.html)
|
[operators](notes/operators.html)
|
[if](notes/if.html)
|
[lists](notes/lists.html)
|
[functions](notes/functions.html)
|

Advanced notes not covered in class or on quizzes and exams:

|
[lists](notes/lists-advanced.html)
|
[functions](notes/functions-advanced.html)
|

# Class Schedule and Log

* First class: Wednesday, January 20th
* Spring Break: Monday, March 8th through Friday, March 12th
* Last class: Monday, May 3rd
* Final exam: Wednesday, May 5th from 10:30 am - 1:15 pm in regular classroom. ([Full final exam schedule](https://registrar.gmu.edu/spring-2027-final-exam-schedule/))

%## Wednesday, April 28th

%## Monday, April 26th

%## Wednesday, April 21st

%## Monday, April 19th

%## Wednesday, April 14th

%## Monday, April 12th

%## Wednesday, April 7th

%## Monday, April 5th

%## Wednesday, March 31st

%## Monday, March 29th

%## Wednesday, March 24th

%## Monday, March 22nd

%## Wednesday, March 17th

%## Monday, March 15th

%## Wednesday, March 3rd

```comment
## Monday, March 1st

* [Quiz #6](quizzes/quizzes.html#quiz-6) covering [NumPy](notes/numpy.html)

## Wednesday, February 24th

* Cover [NumPy](notes/numpy.html)

## Monday, February 22nd

* [Quiz #5](quizzes/quizzes.html#quiz-5) covering [NumPy](notes/numpy.html)

## Wednesday, February 17th

* Cover [NumPy](notes/numpy.html)

## Monday, February 15th

* [Quiz #4](quizzes/quizzes.html#quiz-4) covering [iteration](notes/iteration.html)

## Wednesday, February 10th

* Cover [iteration](notes/iteration.html)

## Monday, February 8th

* [Quiz #3](quizzes/quizzes.html#quiz-3) covering [functions](notes/functions.html), [terms](terms.html), and [iteration](notes/iteration.html)

## Wednesday, February 3rd

* Cover [iteration](notes/iteration.html)
```

## Monday, February 1st

* [Quiz #2](quizzes/quizzes.html#quiz-2) covering [operators](notes/operators.html), [if](notes/if.html), and [lists](notes/lists.html). The 20-minute quiz will be at the start of class unless there are questions about the topics covered.
* Cover [functions](notes/functions.html) and [terms](terms.html)

## Wednesday, January 27th

* Cover [lists](notes/lists.html)

## Monday, January 25th

* [Quiz #1](quizzes/quizzes.html#quiz-1) covering [print](notes/print.html) and [math](notes/math.html). The 20-minute quiz will be at the start of class unless there are questions about the topics covered.
* Cover [operators](notes/operators.html) and [if](notes/if.html)

## Wednesday, January 20th

* Introductions
* Course logistics
  * I don't use Canvas. Everything needed for this course is linked to from this page.
  * Cover syllabus (this page)
  * Discord for communication; see email for invite code
  * Anonymous feedback may be provided in [a Google Doc](https://docs.google.com/document/d/1UT8FGnJPvE87VWi5o9PjKZTD6IWPMtnENjgJ0ct0-Rs/_remove_). You must remove the `\_remove\_` in the URL to see this document. Open in Incognito Mode if you want to be anonymous.
  * Installing [Spyder Interactive Development Environment (IDE)](https://www.spyder-ide.org/download), which comes with a Python interpreter. Later, I will show you how to install additional Python packages.
* Discussion of email question ("LLMs can produce software programs 10x faster and 10x better than humans. Why should we learn to program?")

```comment

   1. The question is similar to "most working engineers don't use calculus, why should they take three semesters of calculus in college?"
   2. I don't know the future
   3. Programers use compilers but don't know how they work
   4. When I manage students, I have to review their code. With AI, it is if I have 10 students. I don't have time to understand everything they did. 
   5. If I give two people a programming task, the ones with programming experience write better prompts and get better results. They know what can be done and how to ask for it.

   In summary, I don't know. I do know this:
   * If I give traditional homeworks, the majority of students will use AI and not learn much. 80% of them will claim the used AI "a little".
   * I don't know how having only quizzes and no homeworks will affect learning.

* Study notes --
  Humans tend to study inefficiently:
  * Cramming
  * Reading instead of active problem-solving
  * Assuming that understanding the solution to a problems means that you can solve the problem.
  * Not using spaced repetition
  Better:
  * Solve problems in test format
  * Schedule isolated time from distractions
  * Use spaced repetition
  * Work on problems with other students when unmotivated.
```

* Cover [print](notes/print.html) and [math](math/math.html)

# Topics Covered

The first four weeks of this course involve learning the core Python programming features that are needed to numerically solve physical problems and perform basic data analysis.

The remainder of the class involves solving problems by writing programs to numerically solve problems encountered in a first-year undergraduate physics course (mechanics).

Some of the problems that you will solve will have analytic solutions while others will not and a numerical method is needed to solve them. At least two numerical techniques are covered: numerical integration and numerical solutions to differential equations.

The number of methods and the number of topics covered in this course is intentionally not large; an emphasis is placed on mastery and a deep understanding of fundamentals. A significant emphasis is placed on developing an intuition for how to develop a program for different types of problems, how to determine if the numerical solution is sensible, and how to predict features of the expected solution to a problem based on physical reasoning and theory.

# Motivation and Learning Outcomes

**Motivation**

**Learning Objectives**

* To develop proficiency with basic programming syntax in a high-level procedural programming language (Python).

* To use a programming language to numerically solve basic physics and engineering problems encountered in first-year coursework.

* To be proficient in developing ideas for ways to predict expected features of a solution to a problem that can be only solved numerically.

* To be proficient in developing ideas for ways to determine if a numerical solution is physically reasonable or correct.

* To use a programming language to analyze and visualize data.

* To have experience using packages for one or more programming languages to solve advanced programming and data analysis problems that will be encountered in the physics and engineering curriculum.

* To develop proficiency in troubleshooting, debugging, validation, and verification of computer programs.

* To develop and analyze the results of numerical experiments of physical systems.

# Methods of Instruction

* In-class time will be approximately 30% lecture/demonstration and 70% in-class discussion and whiteboard work.

* No homework will be assigned.

* Quizzes will be given weekly. They will be based on the material covered in class. The problems will be similar in scope and difficulty as the in-class problems.

# Textbook

There is not a single textbook that covers all of the material in this course. I will provide hand--outs or links to references for each topic covered.

For basic python syntax,
* [Think Python](https://greenteapress.com/thinkpython2/thinkpython2.pdf) (book)
* [Real Python](https://realpython.com/) (web only)
* [W3 Schools](https://www.w3schools.com/python/) (web only)

# Evaluation

* Quizzes will account for 70% of the course grade.
* Final exam will account for 30% of the course grade.

Grading scale:

* \> 96% A+
* 93--96% A
* 90--92.9̅% A-
* 87--89.9̅% B+
* 83--86.9̅% B
* 80--82.9̅% B-
* 77--79.9̅% C+
* 73--76.9̅% C
* 70--72.9̅% C-
* 60--69.9̅% D
* < 60% F

# AI Policy

You are welcome to use AI tools to assist with your learning and problem-solving in this course.

I will provide examples of the effective use of AI to enhance learning.

# Communication

If you have a question whose answer may be of interest to other students, please post it to Discord and make it visible to other students. (You can post anonymously, if desired.)

If you need to communicate with me about something private, please send it to `rweigel@gmu.edu` from your MasonLive email address.

# Common Policies

Common Policies Affecting All Courses at George Mason University All Courses at George Mason University

Source: https://stearnscenter.gmu.edu/home/gmu-common-course-policies/

Updated for August 2026

These four policies affect students in all courses at George Mason University. This Course Policy Addendum must be made available to students in all courses (see [Catalog Policy AP.2.5](https://catalog.gmu.edu/policies/academic/course-information/#AP-2-5)).

Additional policies affecting this course, and additional resources or guidance regarding these policies, may be provided to students by the instructor.

## Academic Standards

Academic Standards exist to promote authentic scholarship, support the institution’s goal of maintaining high standards of academic excellence, and encourage continued ethical behavior of faculty and students to cultivate an educational community which values integrity and produces graduates who carry this commitment forward into professional practice.

As members of the George Mason University community, we are committed to fostering an environment of trust, respect, and scholarly excellence. Our academic standards are the foundation of this commitment, guiding our behavior and interactions within this academic community. The practices for implementing these standards adapt to modern practices, disciplinary contexts, and technological advancements. Our standards are embodied in our courses, policies, and scholarship, and are upheld in the following principles: 

* Honesty: Providing accurate information in all academic endeavors, including communications, assignments, and examinations.
* Acknowledgement: Giving proper credit for all contributions to one’s work. This involves the use of accurate citations and references for any ideas, words, or materials created by others in the style appropriate to the discipline. It also includes acknowledging shared authorship in group projects, co-authored pieces, and project reports.  
* Uniqueness of Work: Ensuring that all submitted work is the result of one’s own effort and is original, including free from self-plagiarism. This principle extends to written assignments, code, presentations, exams, and all other forms of academic work. 
* Violations of these standards—including but not limited to plagiarism, fabrication, and cheating—are taken seriously and will be addressed in accordance with university policies. The process for reporting, investigating, and adjudicating violations is [outlined in the university’s procedures](https://academicstandards.gmu.edu/). Consequences of violations may include academic sanctions, disciplinary actions, and other measures necessary to uphold the integrity of our academic community. 

The principles outlined in these academic standards reflect our collective commitment to upholding the highest standards of honesty, acknowledgement, and uniqueness of work. By adhering to these principles, we ensure the continued excellence and integrity of George Mason University’s academic community. 

**Student responsibility**: Students are responsible for understanding how these general expectations regarding academic standards apply to each course, assignment, or exam they participate in; students should ask their instructor for clarification on any aspect that is not clear to them.

## Accommodations for Students with Disabilities

Disability Services at George Mason University is committed to upholding the letter and spirit of the laws that ensure equal treatment of people with disabilities. Under the administration of University Life, Disability Services implements and coordinates reasonable accommodations and disability-related services that afford equal access to university programs and activities. Students can begin the registration process with Disability Services at any time during their enrollment at George Mason University. If you are seeking accommodations, please visit https://ds.gmu.edu/ for detailed information about the Disability Services registration process. Disability Services is located in Student Union Building I (SUB I), Suite 2500. Email: ods@gmu.edu. Phone: (703) 993-2474.

Student responsibility: Students are responsible for registering with Disability Services and communicating about their approved accommodations with their instructor in advance of any relevant class meeting, assignment, or exam.

## FERPA and Use of GMU Email Addresses for Course Communication

The [Family Educational Rights and Privacy Act (FERPA)](https://studentprivacy.ed.gov/ferpa) governs the disclosure of [education records for eligible students](https://registrar.gmu.edu/ferpa/) and is an essential aspect of any course. **Students must use their GMU email account** to receive important University information, including communications related to this class. Instructors will not respond to messages sent from or send messages regarding course content to a non-GMU email address.

**Student responsibility**: Students are responsible for checking their GMU email regularly for course-related information, and/or ensuring that GMU email messages are forwarded to an account they do check.

## Title IX and Non-Discrimination: Access and Compliance with George Mason’s Nondiscrimination Policies

George Mason University is committed to providing a safe and non-discriminatory learning, living, and working environment across all educational programs, services, and activities for all members of the University community. University educational programs, services, and activities will be free from discrimination on the basis of race, color, religion, ethnic national origin (including shared ancestry and/or ethnic characteristics), sex, disability, military status (including veteran status), sexual orientation, gender identity, gender expression, age, marital status, pregnancy status, genetic information, or any other characteristic protected by law.

**Required Reporting**

**All non-confidential employees, including your faculty members, have a legal requirement to report all relevant details, obtained directly or indirectly, about any incident of discrimination or harassment, including Title IX Prohibited Conduct, to the Office of Access, Compliance, and Community (OACC), which includes the Title IX Coordinator.**

Reportable Conduct by an employee, a student, or a third party includes:

* Discrimination and harassment under Title VI or Title VII, which can include unequal and unfavorable treatment in the educational/work environment or conduct (oral, written, graphic) that is physically threatening, harmful, or humiliating.

* Prohibited Conduct under Title IX, which can include sexual harassment, sexual assault, gender-based stalking, or dating/domestic violence.

Upon notification, OACC professionals will assess the report and determine if outreach is required. If outreach is required, the potentially harmed individual (the “Complainant”) will receive a communication, likely in the form of an email, with an offer to meet with a representative of the appropriate team.

**Applicable Policies and Resources**

* [University Policy 1201](https://oacc.gmu.edu/access-services/non-discrimination): Non-Discrimination; Contact masoneo@gmu.edu with related questions.

* [University Policy 1202](https://universitypolicy.gmu.edu/policies/sexual-harassment-policy/): Sexual and Gender-Based Harassment and Other Interpersonal Violence; Contact titleix@gmu.edu with related questions.

* [University Policy 1204](https://universitypolicy.gmu.edu/policies/prohibited-relationships-with-students/): Prohibited Relationships with Students; General questions may be directed to OACC at oacc@gmu.edu, or by phone at 703-993-8730, or in person on the Fairfax campus in Aquia 373 or at Mason Square in Van Metre Hall Suite 222.

**Student opportunity**: If you prefer to speak to someone confidentially, please contact one of Mason’s confidential employees in [Student Support and Advocacy](https://ssac.gmu.edu/) (SSAC), [Counseling and Psychological Services](https://caps.gmu.edu/) (CAPS), [Student Health Services](https://shs.gmu.edu/) (SHS), and/or the [Office of the University Ombudsperson](https://ombuds.gmu.edu/).

# University Resources

* Learning Services https://learningservices.gmu.edu/
* Student Support and Advocacy Center https://ssac.gmu.edu/
* Counseling and Psychological Services https://caps.gmu.edu/
