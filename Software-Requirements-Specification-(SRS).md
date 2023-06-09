> ÇANKAYA UNIVERSITY

Software Requirements Specification

> Speech Emotion Recognition
>
> **Abdullah Özder - 202011410, Furkan Duran - 201811027, Elif Aybüke
> Coşkun - 201811018,**
>
> **Şima Kayısı - 201811043, İhsan Bardakcı - 201717007**

# Table of Contents

1.  [INTRODUCTION **2**](#introduction)

    1.  [Purpose 2](#purpose)

    2.  [Scope of Project 2](#scope-of-project)

    3.  [Glossary 3](#glossary)

    4.  [References 3](#references)

    5.  [Overview of the Document 4](#overview-of-the-document)

2.  [OVERALL DESCRIPTION **4**](#overall-description)

    1.  [Product Perspective 4](#product-perspective)

        1.  Development Methodology 4

    2.  [User Characteristic 4](#user-characteristic)

        1.  Participants 4

        2.  Admin 5

3.  [REQUIREMENTS SPECIFICATION **5**](#requirements-specification)

    1.  [External Interface Requirements
        5](#external-interface-requirements)

        1.  User interfaces 5

        2.  Hardware interfaces 7

        3.  Software interfaces 7

        4.  Communications interfaces 7

    2.  [Functional Requirements 7](#functional-requirements)

        1.  Home Page Use Case 7

        2.  Log In Page Use Case 8

        3.  Speech Page Use Case 9

        4.  Text Page Use Case 10

        5.  Result Page Use Case 11

    3.  [Performance Requirement 12](#performance-requirement)

    4.  [Software System attributes 13](#software-system-attributes)

        1.  Availability 13

        2.  Ease of Use 13

        3.  Reliability 13

        4.  Maintainability 13

        5.  Security 13

        6.  Scalability 13

    5.  [Safety Requirement 14](#safety-requirement)

4.  [REFERENCES **1**4](#references-1)

<!-- -->

1.  # INTRODUCTION

    1.  ## Purpose

> The purpose of this document is to introduce and detail the system
> called Speech Emotion Recognition. This system makes an emotion
> analysis from voice data and produces a result among the options
> "anger", "excited", "sadness", "frustration", "happiness", "neutral".
> It is planned to be used both in a system that normal people can use
> in their daily lives and in a system where priority is given to the
> emotional state of the customer, especially for those working in the
> call center. This document also mentions the details and requirements
> of the project.

## Scope of Project

> Speech is the main and most effective way of human communication.
> There is no transfer of emotion just by speaking the words in a
> straight tone. There is a transfer of emotion in every person's
> speech, even if he is not aware of it. Detecting this emotional state
> is also a difficult task, because when a person says "awesome" they
> may be making an allusion to it. But it is a fact that there are
> physiological changes in people according to their emotional state.
> There are also devices that determine mood by transferring data from
> things such as heart rate, blood pressure, blood pressure to a device.
> But without the need for a device, it is possible to determine the
> emotion from facial expressions and voice.
>
> The Speech Emotion Recognition system, on the other hand, aims to
> perform an emotion analysis only through voice without the need for a
> machine. Through this system, this system can be used in many areas in
> daily life. For example, in job interviews, it is aimed to understand
> the emotional state of a candidate from his voice. It is important in
> the process of recruiting people, in the process of assessing human
> emotions, in matters such as detecting lies and other issues like
> this.
>
> Another area that can be used is education. It can be understood which
> student is nervous, happy or angry from the voices of the students
> during the online education. In this way, more or less comments can be
> made about the efficiency level of the course.
>
> Another area is customer service. Customer service is one of the most
> important factors that increase or decrease the value of a company on
> the consumers' side. For this reason, it is aimed to further improve
> and reach the best levels of communication between customers and
> businesses around the world. With the increasing e-commerce sector,
> many people are connected to customer service. Most of the people who
> connect to customer service are connected to customer service because
> they have problems. And while waiting in line to connect, many
> customers get nervous or angry. The Speech Emotion Recognition system
> is also a candidate to be one of the ideal solutions for this
> scenario.
>
> It aims to connect angry customers to customer service by measuring
> the emotional state of the customers and making a ranking. Another of
> the potential uses of the Speech Emotion Recognition system.
>
> In the Speech Emotion Recognition system, there are 2 actors, the
> admin and the user whose voice will be analyzed. In order for the
> system to be used and for the voice analysis to start, the voice data
> must be processed by the system. The owner of this voice data, usually
> the user, is aware that his voice is being processed and must give the
> necessary data privacy permission.
>
> The Speech Emotion Recognition system will produce a result after the
> required permission and voice processing is complete. The options for
> these results are "anger", "excited", "sadness", "frustration",
> "happiness", "neutral".

## Glossary

> SER The main project is an abbreviation of the name Speech Emotion
> Recognition.

## References

> \[1\] Sucksmith, E., Allison, C., Baron-Cohen, S., Chakrabarti, B., &
> Hoekstra, R. A. Empathy and emotion recognition in people with autism,
> first-degree relatives, and controls. Neuropsychologia, 51(1),
> 98-105,2013

## Overview of the Document

> The second part of the document includes titles and details such as
> External Interface Requirements, Functional Requirements, Software
> System attributes, Safety Requirement.
>
> The Requirement Specification chapter is written for software
> developers and details of the functionality of the system are
> described in technical terms.
>
> The remainder of the document covers the details of the Speech Emotion
> Recognition system in a technical way.

2.  # OVERALL DESCRIPTION

    1.  ## Product Perspective

> Speech Emotion Recognition is a project that is designed to be used in
> daily life, education, job interviews and many other areas, and
> produces a result by analyzing emotion from voice. The basic dynamic
> of the project is to take a voice file as input and process it with
> certain methods and produce a result. 6 different results can be
> produced according to the content of this produced voice file. With
> this project, it is to do emotion analysis only with sound, without
> the need for any tool or machine.

1.  **Development Methodology**

2.  **Product Features**

> The software described in this SRS document will be used to help
> people understand their mood from speech or text that users write.
> Since it provides the continuation of human and speech life, it is a
> software that can adapt to any desired area.

2.  ## User Characteristic

    1.  **Participants**

        1.  Student

        2.  Customer

        3.  Worker

    2.  **Admin**

        1.  Company

        2.  Teacher

        3.  Employer

<!-- -->

3.  # REQUIREMENTS SPECIFICATION

    1.  ## External Interface Requirements

        1.  **User interfaces**

> Our software works actively on all platforms with Python installed.
> Here's what the user can do with interface:
>
> <img src="media/image1.png" style="width:6.86111in;height:3.35556in" />
>
> \- Files can be added externally (voice or text)

<img src="media/image2.png" style="width:5.8in;height:2.84375in" />

> -Can only manually write the text he wants to find his emotion.

<img src="media/image3.png" style="width:5.99514in;height:2.55208in" />

> -After people upload the audio files they have previously recorded or
> after the text they have
>
> written, they enter this page and select the speech or text page they
> have applied, and the result is evaluated. As a result of the
> evaluation, there is a screen that concludes which of the 2 basic
>
> emotions is.

<img src="media/image4.png" style="width:6.86111in;height:3.38264in" />

<img src="media/image5.png" style="width:6.86111in;height:3.38264in" />

> -This page contains information about using the system. When the user
> has a question about the system, it allows them to take advantage of
> this page and continue the process.

<img src="media/image6.png" style="width:5.69861in;height:2.78125in" />

<img src="media/image7.png" style="width:6.08333in;height:2.97948in" />

2.  **Hardware interfaces**

> Computer must have one USB port for video recording. It also requires
> one microphone input for voice recording.

3.  **Software interfaces**

> -Computer must have the libraries associated with Python. Example:
> Librosa.
>
> \-**Visual Studio Code**: To implement the project, we chose HTML,
> CSS, and Javascript languages that provide more interactive support.

4.  **Communications interfaces**

> Internet connection required to run this software.

2.  ## Functional Requirements

    1.  **Home Page Use Case**

### Use Case:

-   Speech

-   Text

-   FAQ

### Use Case Diagram:

<img src="media/image8.png" style="width:3.65625in;height:3.23527in" />

> **Description:**
>
> The home page schema has basic operations on what the "User" role can
> access. The user encounters this menu when user first logs into the
> system. User can use "Speech", "Text", and "FAQ" operations.

### Initial Step by Step Description:

1.  The user must enter the home screen.

2.  The user should choose the theme for emotion recognition. If it is
    speech emotion recognition, "Speech", if it is to recognize emotion
    from text, click the "Text" button.

3.  The user can use the "FAQ" button for questions that come to mind.
    This screen contains frequently asked questions.

    1.  **Speech Page Use Case**

### Use Case:

-   Browse File

-   Submit

-   

### Use Case Diagram:

<img src="media/image9.png" style="width:4.44792in;height:3.4375in" />

> **Description:**
>
> User will use this screen for emotion recognition from audio file.
> From this screen, the user can upload and delete audio files and
> submit the audio for emotion recognition. From this screen, the user
> can use "Browse File” and "Submit" operations.

### Initial Step by Step Description:

1.  The user must first click the "Browse File" button to select the
    audio file from his computer. If user does not want to select an
    audio file from his computer.

2.  

3.  After uploading the audio file, the user should click the "Submit"
    button to see the results.

    1.  **Text Page Use Case**

### Use Case:

-   Submit

### Use Case Diagram:

<img src="media/image10.png" style="width:3.05158in;height:3.77437in" />

> **Description:**
>
> User will use this screen for emotion recognition from text file. The
> user can write text from this screen and submit the text for emotion
> recognition. The user can use the "Submit" operation from this screen.

### Initial Step by Step Description:

1.  The user must first fill in the text part with the text for emotion
    > recognition.

2.  After typing the user text, he should click the "Submit" button to
    > see the results.

    1.  **Result Page Use Case**

### Use Case:

-   Select

-   Evaluate

### Use Case Diagram:

> <img src="media/image11.jpeg" style="width:3.06158in;height:3.77437in" />
>
> **Description:**
>
> Finally, the user uses this screen to see the results of the uploaded
> text or audio file.

### Initial Step by Step Description:

1.  The user must first select "Text" if he has uploaded a text file, or
    "Speech" if user has uploaded an audio file, and then click the
    "Select" button.

2.  After making the selection, the user can click the "Evaluate" button
    to see the results of the uploaded audio or text file.

    1.  ## Performance Requirement

> Since the Speech Emotion Recognition System does not require
> high-performance hardware, a strong internet connection will be
> sufficient. In addition, a personal computer suitable for daily use
> will be sufficient.

2.  ## Software System attributes

    1.  **Availability**

        -   The system will work on Windows-based and Android-based
            > operating systems.

    2.  **Ease of Use**

        -   This system is being created as a user-oriented project. It
            should be simple for the user to use. This simplicity should
            be the same for the first user and should be the same for
            the frequent user. The interface we have created will be
            simple, user-friendly and understandable as a result.

    3.  **Reliability**

        -   The reliability of the System depends on the sound quality
            or the accuracy of the text to be analyzed.

        -   The data provided by the user will be used to compare with
            the result and to measure the reliability.

        -   If enough data are collected, the most recent machine
            learning algorithms should be able to reliably utilize the
            user's data.

    4.  **Maintainability**

        -   The administrator will review and update the training and
            testing files throughout the period of three months.

        -   The maintenance period is not a matter because the reliable
            version is always run on the server which allows users to
            access past summarization.

    5.  **Security**

>  Since no data is acquired and saved from the run time, there is no
> adaptability requirement.

6.  **Scalability**

>  Since only one participant uses the system at a time, there is no
> scalability requirement.

## Safety Requirement

> Users' data will be retained in the database so it can be utilized for
> system development, upgrades, and maintenance, which are scheduled to
> be carried out every three months. The system will be strengthened and
> its stability will be increased using the data. A pre-approval text
> will be declared at the stage of system membership, declaring that the
> data will only be used for system improvement, in order for these data
> to be utilized as the consent of persons.

# 4. REFERENCES

1.  H. Lei, F. Ganjeizadeh, P. Jayachandran and P. Ozcan, "A statistical
    analysis of the effects of Scrum and Kanban on software development
    projects", 2016.

2.  "HOW-TOS - What are the minimum system requirements?",
    *Vive.com*, 2016. \[Online\]. Available:
    [https://www.vive.com/eu/support/category_howto/839576.html.](http://www.vive.com/eu/support/category_howto/839576.html)
    \[Accessed: 18- Nov- 2016\].
