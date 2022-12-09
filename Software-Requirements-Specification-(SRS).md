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

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Word.Document>
<meta name=Generator content="Microsoft Word 12">
<meta name=Originator content="Microsoft Word 12">
<link rel=File-List
href="file:///C:\Users\Casper\AppData\Local\Temp\msohtmlclip1\01\clip_filelist.xml">
<link rel=themeData
href="file:///C:\Users\Casper\AppData\Local\Temp\msohtmlclip1\01\clip_themedata.thmx">
<link rel=colorSchemeMapping
href="file:///C:\Users\Casper\AppData\Local\Temp\msohtmlclip1\01\clip_colorschememapping.xml">
<!--[if gte mso 9]><xml>
 <w:WordDocument>
  <w:View>Normal</w:View>
  <w:Zoom>0</w:Zoom>
  <w:TrackMoves/>
  <w:TrackFormatting/>
  <w:HyphenationZone>21</w:HyphenationZone>
  <w:PunctuationKerning/>
  <w:ValidateAgainstSchemas/>
  <w:SaveIfXMLInvalid>false</w:SaveIfXMLInvalid>
  <w:IgnoreMixedContent>false</w:IgnoreMixedContent>
  <w:AlwaysShowPlaceholderText>false</w:AlwaysShowPlaceholderText>
  <w:DoNotPromoteQF/>
  <w:LidThemeOther>TR</w:LidThemeOther>
  <w:LidThemeAsian>X-NONE</w:LidThemeAsian>
  <w:LidThemeComplexScript>X-NONE</w:LidThemeComplexScript>
  <w:Compatibility>
   <w:BreakWrappedTables/>
   <w:SnapToGridInCell/>
   <w:WrapTextWithPunct/>
   <w:UseAsianBreakRules/>
   <w:DontGrowAutofit/>
   <w:SplitPgBreakAndParaMark/>
   <w:DontVertAlignCellWithSp/>
   <w:DontBreakConstrainedForcedTables/>
   <w:DontVertAlignInTxbx/>
   <w:Word11KerningPairs/>
   <w:CachedColBalance/>
  </w:Compatibility>
  <w:DoNotOptimizeForBrowser/>
  <m:mathPr>
   <m:mathFont m:val="Cambria Math"/>
   <m:brkBin m:val="before"/>
   <m:brkBinSub m:val="&#45;-"/>
   <m:smallFrac m:val="off"/>
   <m:dispDef/>
   <m:lMargin m:val="0"/>
   <m:rMargin m:val="0"/>
   <m:defJc m:val="centerGroup"/>
   <m:wrapIndent m:val="1440"/>
   <m:intLim m:val="subSup"/>
   <m:naryLim m:val="undOvr"/>
  </m:mathPr></w:WordDocument>
</xml><![endif]--><!--[if gte mso 9]><xml>
 <w:LatentStyles DefLockedState="false" DefUnhideWhenUsed="true"
  DefSemiHidden="true" DefQFormat="false" DefPriority="99"
  LatentStyleCount="267">
  <w:LsdException Locked="false" Priority="0" SemiHidden="false"
   UnhideWhenUsed="false" QFormat="true" Name="Normal"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="false"
   UnhideWhenUsed="false" QFormat="true" Name="heading 1"/>
  <w:LsdException Locked="false" Priority="9" QFormat="true" Name="heading 2"/>
  <w:LsdException Locked="false" Priority="9" QFormat="true" Name="heading 3"/>
  <w:LsdException Locked="false" Priority="9" QFormat="true" Name="heading 4"/>
  <w:LsdException Locked="false" Priority="9" QFormat="true" Name="heading 5"/>
  <w:LsdException Locked="false" Priority="9" QFormat="true" Name="heading 6"/>
  <w:LsdException Locked="false" Priority="9" QFormat="true" Name="heading 7"/>
  <w:LsdException Locked="false" Priority="9" QFormat="true" Name="heading 8"/>
  <w:LsdException Locked="false" Priority="9" QFormat="true" Name="heading 9"/>
  <w:LsdException Locked="false" Priority="39" Name="toc 1"/>
  <w:LsdException Locked="false" Priority="39" Name="toc 2"/>
  <w:LsdException Locked="false" Priority="39" Name="toc 3"/>
  <w:LsdException Locked="false" Priority="39" Name="toc 4"/>
  <w:LsdException Locked="false" Priority="39" Name="toc 5"/>
  <w:LsdException Locked="false" Priority="39" Name="toc 6"/>
  <w:LsdException Locked="false" Priority="39" Name="toc 7"/>
  <w:LsdException Locked="false" Priority="39" Name="toc 8"/>
  <w:LsdException Locked="false" Priority="39" Name="toc 9"/>
  <w:LsdException Locked="false" Priority="35" QFormat="true" Name="caption"/>
  <w:LsdException Locked="false" Priority="10" SemiHidden="false"
   UnhideWhenUsed="false" QFormat="true" Name="Title"/>
  <w:LsdException Locked="false" Priority="1" Name="Default Paragraph Font"/>
  <w:LsdException Locked="false" Priority="11" SemiHidden="false"
   UnhideWhenUsed="false" QFormat="true" Name="Subtitle"/>
  <w:LsdException Locked="false" Priority="22" SemiHidden="false"
   UnhideWhenUsed="false" QFormat="true" Name="Strong"/>
  <w:LsdException Locked="false" Priority="20" SemiHidden="false"
   UnhideWhenUsed="false" QFormat="true" Name="Emphasis"/>
  <w:LsdException Locked="false" Priority="59" SemiHidden="false"
   UnhideWhenUsed="false" Name="Table Grid"/>
  <w:LsdException Locked="false" UnhideWhenUsed="false" Name="Placeholder Text"/>
  <w:LsdException Locked="false" Priority="1" SemiHidden="false"
   UnhideWhenUsed="false" QFormat="true" Name="No Spacing"/>
  <w:LsdException Locked="false" Priority="60" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light Shading"/>
  <w:LsdException Locked="false" Priority="61" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light List"/>
  <w:LsdException Locked="false" Priority="62" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light Grid"/>
  <w:LsdException Locked="false" Priority="63" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Shading 1"/>
  <w:LsdException Locked="false" Priority="64" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Shading 2"/>
  <w:LsdException Locked="false" Priority="65" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium List 1"/>
  <w:LsdException Locked="false" Priority="66" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium List 2"/>
  <w:LsdException Locked="false" Priority="67" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 1"/>
  <w:LsdException Locked="false" Priority="68" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 2"/>
  <w:LsdException Locked="false" Priority="69" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 3"/>
  <w:LsdException Locked="false" Priority="70" SemiHidden="false"
   UnhideWhenUsed="false" Name="Dark List"/>
  <w:LsdException Locked="false" Priority="71" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful Shading"/>
  <w:LsdException Locked="false" Priority="72" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful List"/>
  <w:LsdException Locked="false" Priority="73" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful Grid"/>
  <w:LsdException Locked="false" Priority="60" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light Shading Accent 1"/>
  <w:LsdException Locked="false" Priority="61" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light List Accent 1"/>
  <w:LsdException Locked="false" Priority="62" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light Grid Accent 1"/>
  <w:LsdException Locked="false" Priority="63" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Shading 1 Accent 1"/>
  <w:LsdException Locked="false" Priority="64" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Shading 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="65" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium List 1 Accent 1"/>
  <w:LsdException Locked="false" UnhideWhenUsed="false" Name="Revision"/>
  <w:LsdException Locked="false" Priority="34" SemiHidden="false"
   UnhideWhenUsed="false" QFormat="true" Name="List Paragraph"/>
  <w:LsdException Locked="false" Priority="29" SemiHidden="false"
   UnhideWhenUsed="false" QFormat="true" Name="Quote"/>
  <w:LsdException Locked="false" Priority="30" SemiHidden="false"
   UnhideWhenUsed="false" QFormat="true" Name="Intense Quote"/>
  <w:LsdException Locked="false" Priority="66" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium List 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="67" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 1 Accent 1"/>
  <w:LsdException Locked="false" Priority="68" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="69" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="70" SemiHidden="false"
   UnhideWhenUsed="false" Name="Dark List Accent 1"/>
  <w:LsdException Locked="false" Priority="71" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful Shading Accent 1"/>
  <w:LsdException Locked="false" Priority="72" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful List Accent 1"/>
  <w:LsdException Locked="false" Priority="73" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful Grid Accent 1"/>
  <w:LsdException Locked="false" Priority="60" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light Shading Accent 2"/>
  <w:LsdException Locked="false" Priority="61" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light List Accent 2"/>
  <w:LsdException Locked="false" Priority="62" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light Grid Accent 2"/>
  <w:LsdException Locked="false" Priority="63" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Shading 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="64" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Shading 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="65" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium List 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="66" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium List 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="67" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="68" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="69" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="70" SemiHidden="false"
   UnhideWhenUsed="false" Name="Dark List Accent 2"/>
  <w:LsdException Locked="false" Priority="71" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful Shading Accent 2"/>
  <w:LsdException Locked="false" Priority="72" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful List Accent 2"/>
  <w:LsdException Locked="false" Priority="73" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful Grid Accent 2"/>
  <w:LsdException Locked="false" Priority="60" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light Shading Accent 3"/>
  <w:LsdException Locked="false" Priority="61" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light List Accent 3"/>
  <w:LsdException Locked="false" Priority="62" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light Grid Accent 3"/>
  <w:LsdException Locked="false" Priority="63" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Shading 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="64" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Shading 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="65" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium List 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="66" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium List 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="67" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="68" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="69" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="70" SemiHidden="false"
   UnhideWhenUsed="false" Name="Dark List Accent 3"/>
  <w:LsdException Locked="false" Priority="71" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful Shading Accent 3"/>
  <w:LsdException Locked="false" Priority="72" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful List Accent 3"/>
  <w:LsdException Locked="false" Priority="73" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful Grid Accent 3"/>
  <w:LsdException Locked="false" Priority="60" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light Shading Accent 4"/>
  <w:LsdException Locked="false" Priority="61" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light List Accent 4"/>
  <w:LsdException Locked="false" Priority="62" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light Grid Accent 4"/>
  <w:LsdException Locked="false" Priority="63" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Shading 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="64" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Shading 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="65" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium List 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="66" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium List 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="67" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="68" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="69" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="70" SemiHidden="false"
   UnhideWhenUsed="false" Name="Dark List Accent 4"/>
  <w:LsdException Locked="false" Priority="71" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful Shading Accent 4"/>
  <w:LsdException Locked="false" Priority="72" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful List Accent 4"/>
  <w:LsdException Locked="false" Priority="73" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful Grid Accent 4"/>
  <w:LsdException Locked="false" Priority="60" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light Shading Accent 5"/>
  <w:LsdException Locked="false" Priority="61" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light List Accent 5"/>
  <w:LsdException Locked="false" Priority="62" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light Grid Accent 5"/>
  <w:LsdException Locked="false" Priority="63" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Shading 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="64" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Shading 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="65" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium List 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="66" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium List 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="67" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="68" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="69" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="70" SemiHidden="false"
   UnhideWhenUsed="false" Name="Dark List Accent 5"/>
  <w:LsdException Locked="false" Priority="71" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful Shading Accent 5"/>
  <w:LsdException Locked="false" Priority="72" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful List Accent 5"/>
  <w:LsdException Locked="false" Priority="73" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful Grid Accent 5"/>
  <w:LsdException Locked="false" Priority="60" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light Shading Accent 6"/>
  <w:LsdException Locked="false" Priority="61" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light List Accent 6"/>
  <w:LsdException Locked="false" Priority="62" SemiHidden="false"
   UnhideWhenUsed="false" Name="Light Grid Accent 6"/>
  <w:LsdException Locked="false" Priority="63" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Shading 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="64" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Shading 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="65" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium List 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="66" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium List 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="67" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="68" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="69" SemiHidden="false"
   UnhideWhenUsed="false" Name="Medium Grid 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="70" SemiHidden="false"
   UnhideWhenUsed="false" Name="Dark List Accent 6"/>
  <w:LsdException Locked="false" Priority="71" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful Shading Accent 6"/>
  <w:LsdException Locked="false" Priority="72" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful List Accent 6"/>
  <w:LsdException Locked="false" Priority="73" SemiHidden="false"
   UnhideWhenUsed="false" Name="Colorful Grid Accent 6"/>
  <w:LsdException Locked="false" Priority="19" SemiHidden="false"
   UnhideWhenUsed="false" QFormat="true" Name="Subtle Emphasis"/>
  <w:LsdException Locked="false" Priority="21" SemiHidden="false"
   UnhideWhenUsed="false" QFormat="true" Name="Intense Emphasis"/>
  <w:LsdException Locked="false" Priority="31" SemiHidden="false"
   UnhideWhenUsed="false" QFormat="true" Name="Subtle Reference"/>
  <w:LsdException Locked="false" Priority="32" SemiHidden="false"
   UnhideWhenUsed="false" QFormat="true" Name="Intense Reference"/>
  <w:LsdException Locked="false" Priority="33" SemiHidden="false"
   UnhideWhenUsed="false" QFormat="true" Name="Book Title"/>
  <w:LsdException Locked="false" Priority="37" Name="Bibliography"/>
  <w:LsdException Locked="false" Priority="39" QFormat="true" Name="TOC Heading"/>
 </w:LatentStyles>
</xml><![endif]-->

<!--
 /* Font Definitions */
 @font-face
	{font-family:"Cambria Math";
	panose-1:2 4 5 3 5 4 6 3 2 4;
	mso-font-charset:162;
	mso-generic-font-family:roman;
	mso-font-pitch:variable;
	mso-font-signature:-536869121 1107305727 33554432 0 415 0;}
@font-face
	{font-family:Calibri;
	panose-1:2 15 5 2 2 2 4 3 2 4;
	mso-font-charset:162;
	mso-generic-font-family:swiss;
	mso-font-pitch:variable;
	mso-font-signature:-469750017 -1073732485 9 0 511 0;}
 /* Style Definitions */
 p.MsoNormal, li.MsoNormal, div.MsoNormal
	{mso-style-unhide:no;
	mso-style-qformat:yes;
	mso-style-parent:"";
	margin-top:0cm;
	margin-right:0cm;
	margin-bottom:.25pt;
	margin-left:6.8pt;
	text-align:justify;
	text-indent:-.4pt;
	line-height:111%;
	mso-pagination:widow-orphan;
	font-size:12.0pt;
	font-family:"Times New Roman","serif";
	mso-fareast-font-family:"Times New Roman";
	color:black;
	mso-ansi-language:EN-US;}
.MsoChpDefault
	{mso-style-type:export-only;
	mso-default-props:yes;
	font-size:12.0pt;
	mso-ansi-font-size:12.0pt;
	mso-bidi-font-size:12.0pt;
	mso-ansi-language:EN-US;}
.MsoPapDefault
	{mso-style-type:export-only;
	margin-top:0cm;
	margin-right:0cm;
	margin-bottom:.25pt;
	margin-left:6.8pt;
	text-align:justify;
	text-indent:-.4pt;
	line-height:111%;}
@page WordSection1
	{size:612.0pt 792.0pt;
	margin:70.85pt 70.85pt 70.85pt 70.85pt;
	mso-header-margin:35.4pt;
	mso-footer-margin:35.4pt;
	mso-paper-source:0;}
div.WordSection1
	{page:WordSection1;}
-->

<!--[if gte mso 10]>

 /* Style Definitions */
 table.MsoNormalTable
	{mso-style-name:"Normal Tablo";
	mso-tstyle-rowband-size:0;
	mso-tstyle-colband-size:0;
	mso-style-noshow:yes;
	mso-style-priority:99;
	mso-style-qformat:yes;
	mso-style-parent:"";
	mso-padding-alt:0cm 5.4pt 0cm 5.4pt;
	mso-para-margin-top:0cm;
	mso-para-margin-right:0cm;
	mso-para-margin-bottom:.25pt;
	mso-para-margin-left:6.8pt;
	text-align:justify;
	text-indent:-.4pt;
	line-height:111%;
	mso-pagination:widow-orphan;
	font-size:12.0pt;
	font-family:"Times New Roman","serif";
	mso-ansi-language:EN-US;}

<![endif]-->
</head>

<body lang=TR style='tab-interval:35.4pt'>
<!--StartFragment-->



Term | Definition
-- | --
SER | The main   project is an abbreviation of the name Speech Emotion Recognition.
  |  
  |  



<!--EndFragment-->
</body>

</html>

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

![image](https://user-images.githubusercontent.com/116352884/206783260-cadd86a3-700e-4ba7-b54c-b0282dcccbf9.png)

\- Can provide contact details.

![image](https://user-images.githubusercontent.com/116352884/206783454-e11549e4-59d9-477d-a8c7-3861d88fd35c.png)

-Can only manually write the text he wants to find his emotion.

![image](https://user-images.githubusercontent.com/116352884/206783498-60b9a3d1-ed4c-4478-8ccc-7e37bfafd270.png)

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

![image](https://user-images.githubusercontent.com/116352884/206783545-a25145ac-31b6-416a-966d-f2a725a5b340.png)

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

![image](https://user-images.githubusercontent.com/116352884/206783574-b4e9bc83-c689-4914-a426-14351dc923e7.png)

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

![image](https://user-images.githubusercontent.com/116352884/206783605-645ca007-65fa-443e-9b61-bb13521a1b4b.png)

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

![image](https://user-images.githubusercontent.com/116352884/206783641-83d909f6-9a60-49e0-996c-676474d83010.png)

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

![image](https://user-images.githubusercontent.com/116352884/206783667-420fda43-f222-449e-977c-b9361f792a3e.png)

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
