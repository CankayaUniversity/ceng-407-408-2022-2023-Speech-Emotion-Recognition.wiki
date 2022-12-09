                                                        ÇANKAYA UNIVERSITY  
                                                Software Requirements Specification  

                                                     Speech Emotion Recognition
Abdullah Özder - 202011410, Furkan Duran - 201811027, Elif Aybüke Coşkun - 201811018 , Şima Kayısı - 201811043, İhsan Bardakcı - 201717007

>
> **Table of Contents**

[1. INTRODUCTION](#introduction) **3**

> [1.1 Purpose](#purpose) 3
>
> [1.2 Scope of Project](#scope-of-project) 3
>
> [1.3 Glossary](#glossary) 4
>
> [1.4 References](#references) 4
>
> [1.5 Overview of the Document](#overview-of-the-document) 4

[2. OVERALL DESCRIPTION](#overall-description) **5**

> [2.1 Product Perspective](#product-perspective) 5
>
> [2.1.1. Development Methodology](#development-methodology)
>
> 2.1.2. Product Features 5
>
> [2.2 User Characteristic](#user-characteristic) 7
>
> [2.2.1. Participants](#participants) 7
>
> [2.2.2. Admin](#admin) 7

[3. REQUIREMENTS SPECIFICATION](#requirements-specification) **7**

> [3.1 External Interface
> Requirements](#external-interface-requirements) 7
>
> [3.1.1. User interfaces](#user-interfaces) 7
>
> [3.1.2. Hardware interfaces](#hardware-interfaces) 7
>
> [3.1.3. Software interfaces](#software-interfaces) 7
>
> [3.1.4. Communications interfaces](#communications-interfaces) 7
>
> [3.2 Functional Requirements](#functional-requirements) 8
>
> [3.2.1.](#home-page-use-case) 8
>
> [3.2.2.](#_heading=h.4i7ojhp) 9
>
> [3.2.3.](#_heading=h.2xcytpi) 10
>
> [3.2.4.](#_heading=h.1ci93xb) 11
>
> [3.3 Performance Requirement](#performance-requirement) 14
>
> [3.4 Software System attributes](#software-system-attributes) 14
>
> [3.4.1. Portability](#availability) 14
>
> [3.4.2. Performance](#ease-of-use) 14
>
> [3.4.3. Usability](#maintainability) 14
>
> [3.4.4. Adaptability](#security) 14
>
> [3.4.5. Scalability](#scalability) 15
>
> [3.5 Safety Requirement](#safety-requirement) 15

[4. REFERENCES](#references-1) **15**

1.  # INTRODUCTION 

    1.  ## Purpose 

The purpose of this document is to introduce and detail the system
called Speech Emotion Recognition. This system makes an emotion analysis
from voice data and produces a result among the options \"happy\",
\"angry\", \"sad\", \"neutral\". It is planned to be used both in a
system that normal people can use in their daily lives and in a system
where priority is given to the emotional state of the customer,
especially for those working in the call center. This document also
mentions the details and requirements of the project.

## Scope of Project 

Speech is the main and most effective way of human communication. There
is no transfer of emotion just by speaking the words in a straight tone.
There is a transfer of emotion in every person\'s speech, even if he is
not aware of it. Detecting this emotional state is also a difficult
task, because when a person says \"awesome\" they may be making an
allusion to it. But it is a fact that there are physiological changes in
people according to their emotional state. There are also devices that
determine mood by transferring data from things such as heart rate,
blood pressure, blood pressure to a device. But without the need for a
device, it is possible to determine the emotion from facial expressions
and voice.

The Speech Emotion Recognition system, on the other hand, aims to
perform an emotion analysis only through voice without the need for a
machine. Through this system, this system can be used in many areas in
daily life. For example, in job interviews, it is aimed to understand
the emotional state of a candidate from his voice. It is important in
the process of recruiting people, in the process of assessing human
emotions, in matters such as detecting lies and other issues like this.

Another area that can be used is education. It can be understood which
student is nervous, happy or angry from the voices of the students
during the online education. In this way, more or less comments can be
made about the efficiency level of the course.

Another area is customer service. Customer service is one of the most
important factors that increase or decrease the value of a company on
the consumers\' side. For this reason, it is aimed to further improve
and reach the best levels of communication between customers and
businesses around the world. With the increasing e-commerce sector, many
people are connected to customer service. Most of the people who connect
to customer service are connected to customer service because they have
problems. And while waiting in line to connect, many customers get
nervous or angry. The Speech Emotion Recognition system is also a
candidate to be one of the ideal solutions for this scenario.

It aims to connect angry customers to customer service by measuring the
emotional state of the customers and making a ranking. Another of the
potential uses of the Speech Emotion Recognition system.

In the Speech Emotion Recognition system, there are 2 actors, the admin
and the user whose voice will be analyzed. In order for the system to be
used and for the voice analysis to start, the voice data must be
processed by the system. The owner of this voice data, usually the user,
is aware that his voice is being processed and must give the necessary
data privacy permission.

The Speech Emotion Recognition system will produce a result after the
required permission and voice processing is complete. The options for
these results are \"Angry\", \"Sad\", \"Neutral\" and \"Happy\".

## Glossary 

+-------------------+--------------------------------------------------+
| > **Term**        | **Definition**                                   |
+===================+==================================================+
| > SER             | The main project is an abbreviation of the name  |
|                   | Speech Emotion Recognition.                      |
+-------------------+--------------------------------------------------+
|                   |                                                  |
+-------------------+--------------------------------------------------+
|                   |                                                  |
+-------------------+--------------------------------------------------+
|                   |                                                  |
+-------------------+--------------------------------------------------+

## References 

\[1\] Sucksmith, E., Allison, C., Baron-Cohen, S., Chakrabarti, B., &
Hoekstra, R. A. Empathy and emotion recognition in people with autism,
first-degree relatives, and controls. Neuropsychologia, 51(1),
98-105,2013

## Overview of the Document 

> The second part of the document includes titles and details such as
> External Interface Requirements, Functional Requirements, Software
> System attributes, Safety Requirement.
>
> The Requirement Specification chapter is written for software
> developers and details of the functionality of the system are
> described in technical terms.

The remainder of the document covers the details of the Speech Emotion
Recognition system in a technical way.

2.  # OVERALL DESCRIPTION 

    1.  ## Product Perspective 

Speech Emotion Recognition is a project that is designed to be used in
daily life, education, job interviews and many other areas, and produces
a result by analyzing emotion from voice. The basic dynamic of the
project is to take a voice file as input and process it with certain
methods and produce a result. 4 different results can be produced
according to the content of this produced voice file. With this project,
it is to do emotion analysis only with sound, without the need for any
tool or machine.

1.  ### Development Methodology 

2.  **Product Features**

The software described in this SRS document will be used to help people
understand their mood from speech or text that users write. Since it
provides the continuation of human and speech life, it is a software
that can adapt to any desired area.

2.  ## User Characteristic 

    1.  ### Participants 

> 2.2.1.1. Student
>
> 2.2.1.2. Customer
>
> 2.2.1.3. Worker

### Admin 

> 2.2.2.1. Company
>
> 2.2.2.2. Teacher
>
> 2.2.2.3. Employer

3.  # REQUIREMENTS SPECIFICATION 

    1.  ## External Interface Requirements 

        1.  ### User interfaces 

Our software works actively on all platforms with Python installed.
Here\'s what the user can do with interface:

\- Files can be added externally (voice or text)

![](./media/image3.png){width="3.3750590551181103in"
height="1.9088451443569554in"}

\- Can provide contact details.

![](./media/image8.png){width="3.0025in" height="1.7283464566929134in"}

-Can only manually write the text he wants to find his emotion.

> ![](./media/image5.png){width="3.0371522309711287in"
> height="1.7291666666666667in"}

### Hardware interfaces 

> Computer must have one USB port for video recording. It also requires
> one microphone input for voice recording.

### Software interfaces 

-Computer must have the libraries associated with Python. Example:
Librosa.

\-**Visual Studio Code**: To implement the project, we chose HTML, CSS,
and Javascript languages ​​that provide more interactive support.

\- **Database**

### Communications interfaces 

Internet connection required to run this software.

## Functional Requirements 

### 3.2.1. Home Page Use Case

**Use Case:**

· Speech

· Text

· Log In As

· FAQ

**Use Case Diagram:**

![](./media/image7.png){width="3.1496062992125986in"
height="3.937007874015748in"}

**Description:**

The home page schema has basic operations on what the \"User\" role can
access. The user encounters this menu when user first logs into the
system. User can use \"Speech\", \"Text\", \"Log In\" and \"FAQ\"
operations.

**Initial Step by Step Description:**

1\. The user must enter the home screen.

2\. The user should choose the theme for emotion recognition. If it is
speech emotion recognition, \"Speech\", if it is to recognize emotion
from text, click the \"Text\" button.

3\. If the user wants to log in, user must click the \"Log In\" button
and log in. If validation is not obtained, the log in must be repeated.

4\. The user can use the \"FAQ\" button for questions that come to mind.
This screen contains frequently asked questions.

### 3.2.2. Log In Page Use Case

**Use Case:**

· Log In

· FAQ

**Use Case Diagram:**

![](./media/image1.png){width="2.940944881889764in"
height="3.543307086614173in"}

**Description:**

The login page only focuses on login. The user can log in by filling in
the \"User Name\" and \"Password\" sections on this page. If
verification is not achieved, the entry is repeated.

**Initial Step by Step Description:**

1\. The user comes to the login screen.

2\. User fills in \"User Name\" and \"Password\".

3\. The user clicks the \"Log In\" button and logs into the system.

### 3.2.3. Speech Page Use Case

**Use Case:**

· Drag File

· Browse File

· Delete File

· Submit

**Use Case Diagram:**

![](./media/image2.png){width="3.3464566929133857in"
height="3.937007874015748in"}

**Description:**

User will use this screen for emotion recognition from audio file. From
this screen, the user can upload and delete audio files and submit the
audio for emotion recognition. From this screen, the user can use \"Drag
File\", \"Browse File\", \"Delete File\" and \"Submit\" operations.

**Initial Step by Step Description:**

1\. The user must first click the \"Browse File\" button to select the
audio file from his computer. If user does not want to select an audio
file from his computer, user should drag and drop the audio file into
the \"Drag File\" section.

2\. If the user uploaded a wrong file, they can click the \"Delete
File\" button to delete the selected file and upload a new file.

3\. After uploading the audio file, the user should click the \"Submit\"
button to see the results.

### 

### 3.2.4. Text Page Use Case

**Use Case:**

· Submit

**Use Case Diagram:**

![](./media/image4.png){width="3.425196850393701in"
height="3.937007874015748in"}

**Description:**

User will use this screen for emotion recognition from text file. The
user can write text from this screen and submit the text for emotion
recognition. The user can use the \"Submit\" operation from this screen.

**Initial Step by Step Description:**

1\. The user must first fill in the text part with the text for emotion
recognition.

2\. After typing the user text, he should click the \"Submit\" button to
see the results.

### 3.2.5. Result Page Use Case

**Use Case:**

· Select

· Evaluate

**Use Case Diagram:**

![](./media/image6.png){width="3.3464566929133857in"
height="3.937007874015748in"}

**Description:**

Finally, the user uses this screen to see the results of the uploaded
text or audio file.

**Initial Step by Step Description:**

1\. The user must first select \"Text\" if he has uploaded a text file,
or \"Speech\" if user has uploaded an audio file, and then click the
\"Select\" button.

2\. After making the selection, the user can click the \"Evaluate\"
button to see the results of the uploaded audio or text file.

## Performance Requirement 

> Since the Speech Emotion Recognition System does not require
> high-performance hardware, a strong internet connection will be
> sufficient. In addition, a personal computer suitable for daily use
> will be sufficient.

4.  ## Software System attributes 

    1.  ### Availability 

-   The system will work on Windows-based and Android-based operating
    > systems.

    1.  ### Ease of Use 

```{=html}
<!-- -->
```
-   This system is being created as a user-oriented project. It should
    > be simple for the user to use. This simplicity should be the same
    > for the first user and should be the same for the frequent user.
    > The interface we have created will be simple, user-friendly and
    > understandable as a result.

    1.  ### Reliability

-   The reliability of the System depends on the sound quality or the
    > accuracy of the text to be analyzed.

-   The data provided by the user will be used to compare with the
    > result and to measure the reliability.

-   If enough data are collected, the most recent machine learning
    > algorithms should be able to reliably utilize the user\'s data.

    1.  ### Maintainability 

```{=html}
<!-- -->
```
-   The administrator will review and update the training and testing
    > files throughout the period of three months.

-   The maintenance period is not a matter because the reliable version
    > is always run on the server which allows users to access past
    > summarization.

    1.  ### Security 

>  Since no data is acquired and saved from the run time, there is no
> adaptability requirement.

### Scalability 

 Since only one participant uses the system at a time, there is no
scalability requirement.

## Safety Requirement 

> Users\' data will be retained in the database so it can be utilized
> for system development, upgrades, and maintenance, which are scheduled
> to be carried out every three months. The system will be strengthened
> and its stability will be increased using the data. A pre-approval
> text will be declared at the stage of system membership, declaring
> that the data will only be used for system improvement, in order for
> these data to be utilized as the consent of persons.

# REFERENCES 

1.  H. Lei, F. Ganjeizadeh, P. Jayachandran and P. Ozcan, \"A
    statistical analysis of the effects of Scrum and Kanban on software
    development projects\", 2016.

2.  \"HOW-TOS - What are the minimum system requirements?\",
    *Vive.com*, 2016. \[Online\]. Available:
    https://www.vive.com/eu/support/category_howto/839576.html.
    \[Accessed: 18- Nov- 2016\].
