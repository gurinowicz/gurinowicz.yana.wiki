**7 Principles of Software Testing**
* Testing shows prEsence of defects
* Exhaustive testing is not possible
* Early testing
* Defect clustering
* Pesticide paradox
* Testing is context dependent
* Absence of errors fallacy

**Principle 1 - Testing shows presence of defects.**

Testing only reduces the probability of the presence of defects that are in the software, but does not guarantee their absence.

**Principle 2 - Exhaustive testing is impossible.**

Complete testing using all input combinations of data, results, and preconditions is physically unfeasible (except for trivial cases).

**Principle 3 - Early testing.**

You should start testing at early stages of software development life-cycle in order to find defects as early as possible.

**Principle 4 - Defects clustering.**

Most of the defects are located in a limited number of modules.

**Principle 5 - Pesticide paradox.**

If you repeat the same test scenarios over and over again, at some point this test suite will stop detecting new defects.

**Principle 6 - Testing is context dependent.** 

Testing is done differently depending on the context. For example, security-critical software is tested differently than a news portal.

**Principle 7 - Absence-of-errors fallacy.** 

The absence of defects found during testing does not always mean that a product is ready for release. The system should be user-friendly and meet user expectations and needs.

**What is Software Testing**

Software testing is a process, to evaluate the functionality of a software application with an intent to find whether the developed software met the specified requirements or not and to identify the defects to ensure that the product is defect-free in order to produce a quality product.

**The purpose of testing:**
* to verify that the software meets the requirements,
* to provide confidence in the quality of the software,
* searching for obvious bugs in the software,
* which must be detected before they can be discovered by the users of the software,
* the purpose of testing is to verify that the software meets the requirements.

**Verification And Validation:**
_Verification_ is the process of evaluating the system to see if the results of the current development phase meet the conditions that were formulated at the beginning.

_Validation _is the process of determining whether the software being developed meets the expectations and needs of the user and their requirements for the system.

_Verification means Are we building the product right? _
_Validation means Are we building the right product? _

**Quality Assurance and Quality Control**

**Quality Assurance** is process oriented and focuses on defect prevention, while quality control is product oriented and focuses on defect identification.

**QC (Quality Control) **- Analysis of the test results and quality of new versions of the product.It helps ensure the quality of the product (not the process).

QC tasks include: 
Verifying that the software is ready for release;
checking the requirements and quality of the project.

**Stages of testing:**

Testing Stage 1 – Test Plan

Software testing should always begin with establishing a well-thought-out test plan to ensure an efficient execution of the entire testing process. An efficient test plan must include clauses concerning the amount of work to be done, deadlines and milestones to be met, methods of testing, and other formalities like contingencies and risks.

Testing Stage 2 – Analysis

At this stage, a functional validation matrix is made. The in-house or [outsourced testing team](https://testfort.com/qa-outsourcing) analyzes the requirements and test cases that are to be automated and which one need to be tested manually. Like all other different stages of testing, this one has a crucial effect on the outcome of the project and therefore needs a lot of attention.

Testing Stage 3 – Design

If the testing team has reached this stage, it means that there is no confusion or misunderstanding concerning the test plan, validation matrix, or test cases. At the Designing step of the software testing stages, the testing team makes suitable scripts for automated test cases and generates test data for both [automated](https://testfort.com/automated-testing) and [manual test](https://testfort.com/manual-testing) cases.

Testing Stage 4  – Development

At this stage, scripting is provided. In particular cases, development stage also includes unit tests and generating of [performance and stress test](https://testfort.com/performance-testing) plans. Usually it happens when testing starts together with the software development process.

Testing Stage 5 – Execution

As soon as the entire scripting has been made, its execution begins. First, the testing team executes unit tests, and then functionality tests. They identify bugs on the superficial level and report them to the software developers. After that, detailed testing is carried out. The execution part of the test stages is completed when test and bug reports are made up.

Testing Stage 6 – Bug fixing

When the testing team identifies the bugs, they send it to development team. If the development team considers fixing the bugs, the testing team has to retest the software in order to check that no new bugs have been created while fixing using, among other things, [regression testing](https://testfort.com/regression-testing).

Testing Stage 7 – Software is implemented

This is the final one of the testing stages and takes place all test cases are executed and all procedures are carried out. The software is delivered to the end user who tests it and reports if any bugs take place.

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-77fef862-7fff-2f60-e81f-7f78e41b6db9"><h1 dir="ltr" style="line-height:1.38;margin-left: -28.346456692913385pt;margin-right: -14.486220472440891pt;text-align: center;margin-top:9pt;margin-bottom:9pt;"><span style="font-size:20pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Types of testing</span></h1><div dir="ltr" style="margin-left:0pt;" align="left">

**Unit Testing**
Unit tests are usually written by the developers themselves.This type of testing is used to test a part of code (for example, a function, method, class, etc.этсетера) for functionality. | Юнит-тестированиеUnit-тесты, чаще всего, пишут сами разработчики.Этот тип тестирования применяется для проверки части кода (например, функция, метод, класс и т.п.) на функциональность.
-- | --
**Integration Testing**
It is used to check the functionality of parts of the system connected together. | Интеграционное тестированиеПрименяется для проверки работоспособности частей системы, соединенных вместе.
**Regression Testing**	
Regression testing is used to check that functionality that was already working was not broken after new features were added. | Регрессионное тестирование Регрессионное тестирование используется для проверки того, что функциональность которая уже работала не была сломана после добавления новых фич.
**System Testing**	
Complete end-to-end testing to make sure the whole system works as it should. | Системное тестирование Полное end-to-end тестирование, чтобы убедиться, что вся система работает как надо.
**Smoke Testing**	
A quick test that is done to make sure that the application works on basic scenarios.The application must perform basic functions | Дымовое тестирование Быстрый тест, который делают, чтобы удостовериться, что приложение отрабатывает на базовых сценариях. Приложение должно выполнять основные функции
**Performance Testing**	
checking that system performance is as expected.The speed of making requests under different loads. | Тестирование производительностипроверка что производительность системы соответствует ожиданиям. Скорость выполнения запросов под разной нагрузкой.
**User-Acceptance Testing**	
checking for compliance with customer requirements.As a rule, it is immediately before the release. | Пользовательское тестирование/Приемочное тестирование	проверка на соответствие требованиям клиента. Как правило, его непосредственно перед релизом.
**Stress Testing**	
It is used to check that the application works in non-standard conditions (for example, under high load) | Стресс тестированиеПрименяется для проверки того, что приложение работает в нестандартных условиях (например, при высокой нагрузке)
**Usability Testing**	
Check how easy it is to use the application.As a rule, this is done by a small group of future users.Feedback is collected on how easy, comfortable or not easy, not comfortable to use the application. | Тестирование юзабилити	 Проверяет, насколько удобно пользоваться приложением. Как правило, это делает небольшая группа из будущих пользователей. Собирается обратная связь о том, насколько легко, комфортно или не легко, не комфортно пользоваться приложением.
**Security Testing**	
Check the possibility of hacking the application.It is especially important for fintech applications or applications that collect and store sensitive information. | Тестирование безопасности Проверяют возможность взлома приложения. Особенно важно для финтех-приложений или приложений, собирают и сохраняют конфиденциальную информацию.

</div></b><!--EndFragment-->
</body>
</html>

**Levels of Testing in Software Testing**

* Unit Testing : checks if software components are fulfilling functionalities or not.
* Integration Testing : checks the data flow from one module to other modules.
* System Testing : evaluates both functional and non-functional needs for the testing.
* Acceptance Testing : checks the requirements of a specification or contract are met as per its delivery.

Unit testing:
A [Unit](https://www.guru99.com/unit-testing-guide.html) is a smallest testable portion of system or application which can be compiled, liked, loaded, and executed. This kind of testing helps to test each module separately.
The aim is to test each part of the software by separating it. It checks that component are fulfilling functionalities or not. This kind of testing is performed by developers.

Integration testing:
[Integration](https://www.guru99.com/integration-testing.html) means combining. For Example, In this testing phase, different software modules are combined and tested as a group to make sure that integrated system is ready for system testing.
Integrating testing checks the data flow from one module to other modules. This kind of testing is performed by testers.

System Testing
[System testing](https://www.guru99.com/system-testing.html) is performed on a complete, integrated system. It allows checking system’s compliance as per the requirements. It tests the overall interaction of components. It involves load, performance, reliability and security testing.
System testing most often the final test to verify that the system meets the specification. It evaluates both functional and non-functional need for the testing.

Acceptance testing:
[Acceptance testin](https://www.guru99.com/user-acceptance-testing.html)g is a test conducted to find if the requirements of a specification or contract are met as per its delivery. Acceptance testing is basically done by the user or customer. However, other stockholders can be involved in this process.

_Conclusion:_
_A level of software testing is a process where every unit or component of a software/system is tested._
_The primary goal of system testing is to evaluate the system’s compliance with the specified needs._
_In Software Engineering, four main levels of testing are Unit Testing, Integration Testing, System Testing and Acceptance Testing._

**Test Design Techniques**

Broadly speaking there are two main categories of Test Design Techniques: 

[Static Techniques](https://tryqa.com/what-is-static-testing-technique/)

[Dynamic Techniques](https://tryqa.com/what-is-dynamic-testing-technique/)

A. **Static Techniques - Testing of the software documents manually or with a set of tools but without executing the Software.**

**Two types of static testing techniques**

i) Reviews (Manual Examination)

ii) Static Analysis (Automated Analysis)

**i) Reviews**
_Types of Reviews:_

* a) Informal Review
* b) Walkthrough
* c) Technical Review
* d) Inspection

**ii) Static Analysis tools are typically used by developers, Compilers offer some support for Static analysis,

**B. Dynamic Test Design Techniques -the software is tested by executing it on a computer.**

_Categories of Dynamic Test Design Techniques:_

i) Specification-based or Black-box Techniques
* a) Equivalence Partitioning (EP)
* b) Boundary Value Analysis (BVA)
* c) Decision Table Testing
* d) State Transition Testing
* e) Use Case Testing Etc…

ii) Structure-based or White-box Techniques
* a) Statement Testing and coverage
* b) Decision Testing and Coverage
* c) Condition Testing, Multi Condition Testing etc…

iii) Experience-based Techniques
* a) Error Guessing
* b) Exploratory Testing

Black-box Test Design Techniques
* a) Equivalence Partitioning (EP)
* b) Boundary Value Analysis (BVA)
* c) Decision Table Testing
* d) State Transition Testing
* e) Use Case Testin

**Regression Testing. **
is a type of testing that is done to verify that a code change in the software does not impact the existing functionality of the product. This is to ensure that the product works fine with new functionality, bug fixes or any changes to the existing feature.
Regression Testing Techniques:
* Retest everything. This method applies regression testing across every existing test suite when multiple updates or changes are made to a software application's primary or root code. 
* Selection of regression tests. 
* Prioritization of test cases. 
* Hybrid strategy.

Regression - a new module has been added to the system and we need to make sure that the previous modules are also working correctly 
This type of testing is mandatory in every new build. As you remember, build is an intermediate version of a product. Regression testing usually does not cover the entire application, but only those sections that in some way or another code change in one way or another.
It is also recommended that regression testing be done multiple times, and since there may be a lot of functionalities in an application, regression testing is often automated in order to save of testers and save testing time in general.
How to choose tests for regression? First, a regression should always include tests that cover security testing, or some critical business functions. It's imperative to include those areas that change most often in the course of development. It's also a must Include tests of functions with a high probability of error.

**What is confirmation testing? **

Confirmation testing is a type of software testing technique used by testers to check if the previously posted bugs are rectified or not in the system or its components. Confirmation Testing is also known as retesting.
Confirmation testing or retesting is the same with different names. The purpose of confirmation testing is to confirm that the detected bug is retested and it is fixed by the development team, which means there are no live bugs in the software.
When to do Confirmation Testing?
Confirmation testing is performed when:
* A bug is fixed: During testing the software, if the tester detects a bug, he informs the respective development team to fix the bug and after fixing the bug, it is tested by the tester to confirm its status.
* Before Regression Testing: Confirmation testing is always performed before regression testing because Confirmation testing identifies the bug and confirms its fixing. Regression testing tests that the change after bug fixing does not affect the connected functionalities of the software.
* Need highly successful software: When a customer demands a high success rate of the software and is ready to spend a good amount on testing.  
* Bug has been Rejected: The detected bug goes through the bug life cycle and in the case, it is rejected by the development team then confirmation testing is performed to reproduce and fix the bug so that software functionality does not affect it.  

**Как часто следует проводить регрессионное тестирование продукта?**

Regression testing is recommended to be done every time after updating the program or website, which may include fixing defects, merging code, migrating to another OS or database, adding new functionality, and other changes. 

**What is Integration Testing?**

Integration Testing is defined as a type of testing where software modules are integrated logically and tested as a group. A typical software project consists of multiple software modules, coded by different programmers. The purpose of this level of testing is to expose defects in the interaction between these software modules when they are integrated
Integration Testing focuses on checking data communication amongst these modules. Hence it is also termed as ‘I & T’ (Integration and Testing), ‘String Testing’ and sometimes ‘Thread Testing’.

**Configuration Testing.** 

is a software testing technique in which the software application is tested with multiple combinations of software and hardware in order to evaluate the functional requirements and find out optimal configurations under which the software application works without any defects or flaws.
As discussed above, Configuration Testing is a software testing where the application under test has to be tested using multiple combinations of Software and Hardware.

**What is Exploratory Testing? **

Exploratory Testing is a type of software testing where Test cases are not created in advance but testers check system on the fly. They may note down ideas about what to test before test execution. The focus of exploratory testing is more on testing as a “thinking” activity.
Exploratory Testing is widely used in Agile models and is all about discovery, investigation, and learning. It emphasizes personal freedom and responsibility of the individual tester.

**What is performance testing?**

Performance testing is a testing measure that evaluates the speed, responsiveness and stability of a computer, network, software program or device under a workload. Organizations will run performance tests to identify performance-related [bottlenecks](https://www.techtarget.com/searchnetworking/definition/bottleneck).
The goal of performance testing is to identify and nullify the performance bottlenecks in [software](https://www.techtarget.com/searchapparchitecture/definition/software) [applications](https://www.techtarget.com/searchsoftwarequality/definition/application), helping to ensure software quality. Without some form of performance testing in place, system performance may be affected by slow response times and inconsistent experiences between users and the operating system ([OS](https://www.techtarget.com/whatis/definition/operating-system-OS)).
In turn, this creates an overall poor user experience ([UX](https://www.techtarget.com/searchcio/definition/UX-user-experience)). Performance testing helps determine if a developed system meets speed, responsiveness and stability requirements while under [workloads](https://www.techtarget.com/searchdatacenter/definition/workload) to help ensure more positive UX.
Performance tests should be conducted once [functional testing](https://www.techtarget.com/searchsoftwarequality/definition/functional-testing) is completed.

**What is smoke testing?**

Smoke testing is the type of test that ensures a build's stability. It flushes out any high-severity, showstopper defects that prevent tests from continuing. The results of a smoke test determine whether a build meets [quality-gate criteria](https://www.techtarget.com/searchsoftwarequality/definition/quality-gate). If it does meet the criteria, QA can accept the build into the environment and proceed with further testing. Under this approach, smoke testing is a form of acceptance testing.

**What is sanity testing?**

Sanity tests are high-level assessments designed to ensure an application's reliability. Specifically, this testing type focuses on test cases that contain new features to identify defects in the build. Often, sanity tests also include a test of critical application workflows and integrations. Testing teams will often perform sanity testing when there isn't enough time to attain full test coverage, especially when it comes to UI, cross-browser and mobile components.

**End To End Testing**

End-to-end testing is a Software testing methodology to test an application flow from start to end. The purpose of this testing is to simulate the real user scenario and validate the system under test and its components for integration and data integrity.
It is performed from start to finish under real-world scenarios like communication of the application with hardware, network, database, and other applications.
The main reason for carrying out this testing is to determine various dependencies of an application as well as ensure that accurate information is communicated between various system components. It is usually performed after the completion of functional and system testing of any application.

**Security Testing **

Security testing checks whether software is vulnerable to cyber attacks, and tests the impact of malicious or unexpected inputs on its operations. Security testing provides evidence that systems and information are safe and reliable, and that they do not accept unauthorized inputs.
Security testing is a type of non-functional testing. Unlike functional testing, which focuses on whether the software’s functions are working properly (“what” the software does), non-functional testing focuses on whether the application is designed and configured correctly (“how” it does it). 
Main goals of security testing:
* Identify assets—things that need to be protected, such as software applications and computing infrastructure.
* Identify threats and vulnerabilities – activities that can cause damage to an asset, or weaknesses in one or more assets that can be exploited by attackers.
* Identify risk—security testing aims to evaluate the risk that specific threats or vulnerabilities will cause a negative impact to the business. Risk is evaluated by identifying the severity of a threat or vulnerability, and the likelihood and impact of exploitation.
* Perform remediation—security testing is not just a passive evaluation of assets. It provides actionable guidance for remediating vulnerabilities discovered, and can verify that vulnerabilities were successfully fixed. 

Key principles of security testing:

* Security testing aims to ensure that an organization’s systems, applications, and data upholds the following security principles:
* Confidentiality – limiting access to sensitive access managed by a system.
* Integrity – ensuring that data is consistent, accurate, and trustworthy throughout its lifecycle and cannot be modified by unauthorized entities.
* Authentication – ensuring sensitive systems or data are protected by a mechanism that verifies the identity of the individual accessing them.
* Authorization – ensuring sensitive systems or data properly control access for authenticated users according to their roles or permissions.
* Availability – ensuring that critical systems or data are available for their users when they are needed.
* Non-repudiation – ensures that data sent or received cannot be denied, by exchanging authentication information with a provable time stamp.

Types:

* Vulnerability Scanning
* Security Scanning
* Penetration testing
* Risk Assessment
* Security Auditing
* Ethical hacking
* Posture Assessment

**What Is a Traceability Matrix (RTM)?  **

A traceability matrix is a document that details [the technical requirements](https://www.wrike.com/project-management-guide/faq/what-are-technical-requirements-in-project-management/) for a given [test scenario](https://learn.marsdd.com/article/product-testing-methods/#:~:text=Test%20cases%20probe%20each%20way,changes%20that%20might%20be%20necessitated.) and its current state. It helps the testing team understand the level of testing that is done for a given product. 
The traceability process itself is used to review the test cases that were defined for any requirement. It helps users identify which [requirements](https://www.wrike.com/blog/requirements-gathering-guide/#What-is-requirements-gathering-in-project-management) produced the most number of defects during a testing cycle. 
Not only does this show areas in need of improvement, but it also helps mitigate future roadblocks and identify process weaknesses. 
A requirements traceability matrix (RTM) is a tool that helps identify and maintain the status of the [project](https://www.wrike.com/project-management-guide/faq/what-is-a-project-in-project-management/)’s requirements and deliverables. It does so by establishing a thread for each component. It also [manages the overall project requirements](https://www.wrike.com/blog/effective-requirements-management-plan-guide/). This method is straightforward and can be easily done by anyone. 
There are many kinds of RTMs. For example, a test matrix is used to prove that tests were conducted. It can also be used to identify issues and requirements during the [development of software](https://developers.wrike.com/).

**User interface testing is performed along with the following types of testing (UI):**

* Testing for compliance with GUI standards.
* Testing with different screen resolutions.
* Testing cross-browser or compatibility with different internet browsers and their versions.
* Testing of localized versions: translation accuracy (multilingualism, multicurrency), checking the length of interface element names, etc..
* Testing the graphical user interface on target devices (smartphones, kpps, tablets).
GUI testing includes:
* User Interface (UI) testing - testing performed by interacting with the system through a graphical user interface:
* navigation;
* colors, graphics, design;
* content of the displayed information;
* cursor behavior and hotkeys;
* displaying different amounts of data (no data, minimum and maximum amounts);
* changing the window size or screen resolution.

Usability Testing - testing to determine the degree of clarity, ease of study and use, the attractiveness of the software product for the user if used in given operating conditions:
* visual design;
* navigation;
* logicality.

Compatibility testing (compatibility testing) - testing process to determine the possibility of interaction of software product, check the performance of the application in different environments (browsers and their versions, operating systems, their types, versions and bit sizes).

Types of tests:
* Cross-browser testing (different browsers or browser versions).
* Cross-platform testing (different operating systems or versions of operating systems).

**BLACK BOX TESTING**
Also known as Behavioral Testing, Black box testing is a software testing technique where the application is tested without the knowledge of its internal code structure. The name only depicts that the software program is not perceived through the tester’s eyes. This type of testing commonly focuses on only the input and output of the software system. 

Black Box Testing Techniques: 

* Information int– As the first step of every security assessment procedure, information gathering involves extracting knowledge about the application from outside sources by using Search Engine Discovery/ Reconnaissance and Web App Fingerprint. 
* Configuration and Deploy Management Testing – Application Configuration management weakness are assessed in this technique, along with hunting sensitive information from the backups and old, unrefined files. 
* Data Validation Testing – This technique employs Reflected Cross-Site Scripting, Stored Cross-site Scripting and [SQL Injections](https://www.kratikal.com/blog/sql-injection-attack-a-major-application-security-threat/) to examine whether the provided data is valid or complete.
* Cryptography – Black Box Testing inspects the unencrypted channels through which sensitive information is sent, as well as examination of weak SSL/TLS ciphers and the protection of the application’s transport layer.

**WHITE BOX TESTING**
This type of software testing evaluates and verifies the ‘source code’, or the internal workings of a software system, such as its code and infrastructure. 

**GREY BOX TESTING**
Grey Box Testing is a combination of Black Box Testing and White Box Testing techniques. In Black Box, the tester is not aware of the internal workings of the application being tested, while White Box Testing allows the tester to have that knowledge freely. Grey Box Testing grants a partial information of the internal structure to the tester, including the access to internal data and design for the purpose of creating test cases. 

Grey Box Testing Techniques:
 
* Identity Management Testing – This Grey Box Testing technique evaluates Role Definitions, User Registration Process, and Account Provisioning Process to detect vulnerabilities.
* Authentication Testing – Components of the authentication process are tested, such as Default Credentials, Weak Lock Out Mechanism, the Bypass Authentication Schema and the credentials transported over an encrypted channel. 
* Authorization Testing – Through Directory Transversal File Include, Bypass Authorization Schema and [Privilege Escalation](https://www.kratikal.com/blog/vapt-prevent-privilege-escalation/), the Authorization Mechanism is tested to discover vulnerabilities.
* Session Management Testing – This technique Tests things like Cookie Attributes, Session Fixation and Session Hijacking to analyze the application. 
* Input Validation Testing – Through certain Injection attacks, like SQL Injection, XML Injection, SSI Injection, and Cross-site Scripting attacks, the application’s vulnerabilities are highlighted

**Risk-based testing (RBT)**

is a type of software testing that functions as an organizational principle used to prioritize the tests of features and functions in software, based on the risk of failure, the function of their importance and likelihood(вероятность) or impact of failure.

Risks can be positive or negative:

* Positive risks are referred to as opportunities and help in business sustainability. For example investing in a New project, Changing business processes, Developing new products.
* Negative Risks are referred to as threats and recommendations to minimize or eliminate them must be implemented for project success.

Risk based Test Process:
* Risk Identification
* Risk Analysis
* Risk Response
* Test Scoping
* Test Process definition


**STLC** 
STLC stands for Software Testing Life Cycle. STLC is a sequence (последовательность) of different activities performed by the testing team to ensure the quality of the software or the product.
STLC is an integral part of Software Development Life Cycle (SDLC). But, STLC deals only with the testing phases.
STLC starts as soon as requirements are defined or SRD (Software Requirement Document) is shared by stakeholders.
STLC provides a step-by-step process to ensure quality software.
In the early stage of STLC, while the software or the product is developing, the tester can analyze and define the scope of testing, entry and exit criteria and also the Test Cases. It helps to reduce the test cycle time along with better quality.
As soon as the development phase is over, the testers are ready with test cases and start with execution. This helps to find bugs in the initial phase.

STLC Phases:
* Requirement Analysis − When the SRD is ready and shared with the stakeholders, the testing team starts high level analysis concerning the AUT (Application under Test).
* Test Planning − Test Team plans the strategy and approach.
* Test Case Designing − Develop the test cases based on scope and criteria’s.
* Test Environment Setup − When integrated environment is ready to validate the product.
* Test Execution − Real-time validation of product and finding bugs.
* Test Closure − Once testing is completed, matrix, reports, results are documented.

_Entry and Exit Criteria_
Entry criteria gives the prerequisite items that must be completed before testing can begin.
Exit Criteria for STLC phases can be defined as items/documents/actions/tasks that must be completed before concluding (заключение) the current phase and moving on to the next phase.
Exit criteria is a set of expectations; this should be met before concluding the STLC phase.
For Instance, to conclude the Test Cases development phase, following expectations should be met −
Test Cases should be written and reviewed.
Test Data should be identified and ready.
Test automation script should be ready if applicable.

