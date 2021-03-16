**ICP 8 TASKS**

***

**OBJECTIVES**

***

For this ICP, we are required to perform the following Steps:
1. Take Three Text Abstract online (news articles, blogs, etc) 
1. Perform triplet extraction on the Abstracts by using python and have Triplets ready for ontology <S,P,O>. 
1. Create the ontologies from the triplet using Protégé tool and:
* List the unique Predicates <P>
* List the unique Subjects <S> 
* List the unique Objects <O>

***

**DESIGN AND IMPLEMENTATION**
The first step of this ICP requires us to have three text abstracts so i searched for latest news articles and used them as my text abstracts. I named them text1, text2 and text3 respectively

***

**PERFORMING TRIPLET EXTRACTION ON EACH OF THE TEXT**

***

With the help of the codes we used in ICP3, I was able to apply the similar to code to my text abstracts listed above. I performed the triplet exraction and read results to an output file labeled output1, output2 and output3 respectively for all three text abstracts
Importing modules and libraries needed to perform triplet extraction
![](https://github.com/clairendo4/KDM_ICP8/blob/main/SCREENSHOTS/1.png)
![](https://github.com/clairendo4/KDM_ICP8/blob/main/SCREENSHOTS/2%20installing%20stanza.png)

***

**Performing triplet extraction on text1**
![](https://github.com/clairendo4/KDM_ICP8/blob/main/SCREENSHOTS/3%20triplet%20extraction%20text1.png)
**performing triplet extraction on text2**
![](https://github.com/clairendo4/KDM_ICP8/blob/main/SCREENSHOTS/4%20triplet%20extraction%20text2.png)
**performing triplet extraction on text3**
![](https://github.com/clairendo4/KDM_ICP8/blob/main/SCREENSHOTS/5.%20triplet%20extraction%20text3.png)

***
**CREATING ONTOLOGIES FROM CREATED TRIPLETS **

***
First we create and save our ontology as an owl/xml syntax function file. I named my ontology as triplets.owl
![](https://github.com/clairendo4/KDM_ICP8/blob/main/SCREENSHOTS/1%20saving%20ontology.png)
Now i create my entities based on the triplets, i will create ontologies for output1,output2 and output3

***
**ONTOLOGY FOR OUTPUT1**

***
My output1 text file which was triplets from my text1 file , Because i used a large text file, i had so many unique SPOs , so i created a table for better visualization

***

**SPO TABLE FOR TEXT1**

***

![](https://github.com/clairendo4/KDM_ICP8/blob/main/SCREENSHOTS/SPO1%20TABLE.png)

***

**CREATING ENTITIES IN PROTEGE**

***

i created entity classes for my subjects and objects as well as object property subclasses for my predicates
![](https://github.com/clairendo4/KDM_ICP8/blob/main/SCREENSHOTS/1.creating%20entities.png)
predicates
![](https://github.com/clairendo4/KDM_ICP8/blob/main/SCREENSHOTS/1%20predicates%20view.png)
applying description so we can link the predicates with objects and subjects
![](https://github.com/clairendo4/KDM_ICP8/blob/main/SCREENSHOTS/1.%20describtion.png)
ontology view
![](https://github.com/clairendo4/KDM_ICP8/blob/main/SCREENSHOTS/1%20webvowl.png)
![](https://github.com/clairendo4/KDM_ICP8/blob/main/SCREENSHOTS/1%20webvowl2.png)
![](https://github.com/clairendo4/KDM_ICP8/blob/main/SCREENSHOTS/1%20webvowl4.png)
CREATING ONTOLOGY FOR OUTPUT2
As above, first we create our ontology and save as OWL/XML SYNTAX file. Then we create entities based on the relationships between our subjects and objects and lastly , we can view our ontology created using webvowl
SPO TABLE2
the table below lists my unique subjects, predicates and objects for my input text2
![](https://github.com/clairendo4/KDM_ICP8/blob/main/SCREENSHOTS/SPO%20TABLE2.png)
Naming my ontology as output1.owl
![](https://github.com/clairendo4/KDM_ICP8/blob/main/SCREENSHOTS/2%20naming%20ontology.png)
creating entities
![](https://github.com/clairendo4/KDM_ICP8/blob/main/SCREENSHOTS/2%20entities.png)
creating object property for predicates and description for ranges and domains so as to link my subjects and objects
![](https://github.com/clairendo4/KDM_ICP8/blob/main/SCREENSHOTS/2%20predicates.png)
![](https://github.com/clairendo4/KDM_ICP8/blob/main/SCREENSHOTS/2%20predicates%20describtion.png)
Viewing ontology in webvowl
![](https://github.com/clairendo4/KDM_ICP8/blob/main/SCREENSHOTS/2%20webvowl.png)

***

**CREATING ONTOLOGY FOR OUTPUT3**

***
Below is a table showing the subjects, predicates and objects from my text3 triplet extraction
SPO TABLE3
![](https://github.com/clairendo4/KDM_ICP8/blob/main/SCREENSHOTS/SP0%20TABLE3.pdf)
named my ontology as output3.owl
creating entities for subjects and objects
![](https://github.com/clairendo4/KDM_ICP8/blob/main/SCREENSHOTS/3%20entities.png)
creating the predicates under object property
![](https://github.com/clairendo4/KDM_ICP8/blob/main/SCREENSHOTS/3%20predicates.png)
Viewing our ontology in webvowl
![](https://github.com/clairendo4/KDM_ICP8/blob/main/SCREENSHOTS/3%20webvowl.png)
![](https://github.com/clairendo4/KDM_ICP8/blob/main/SCREENSHOTS/3%20webvowl2.png)
![](https://github.com/clairendo4/KDM_ICP8/blob/main/SCREENSHOTS/3%20webvowl3.png)
**WHAT I LEARNED IN THIS ICP**
In this ICP, I Learned more about triplets by performing triplet extraction on some text abstracts and how to create ontologies from scratch. 

***

**CHALLENGES FACED**
This was a straightforward task , i only faced challenges in understanding what exactly was required in terms of how many subjects, objects and predicates for each of the text. So i found my self extracting triplets from large files and ended up with lots of triplets but i was able to input all the unique SPOs in protege and produced my ontology

***

**SCREENSHOT OF GITHUB REPOSITORY**
![](https://github.com/clairendo4/KDM_ICP8/blob/main/SCREENSHOTS/GITHUB%20REPOSITORY.png)
***

**VIDEO LINK**
https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=79998cfe-5a1a-43ad-a724-aced000b1bb6