**ICP 8 TASKS**

***

OBJECTIVES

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
CREATING ONTOLOGIES FROM CREATED TRIPLETS 

***
First we create and save our ontology as an owl/xml syntax function file. I named my ontology as triplets.owl
![](https://github.com/clairendo4/KDM_ICP8/blob/main/SCREENSHOTS/1%20saving%20ontology.png)
Now i create my entities based on the triplets, i will create ontologies for output1,output2 and output3

***
ONTOLOGY FOR OUTPUT1

***
My output1 text file which was triplets from my text1 file , Because i used a large text file, i had so many unique SPOs , so i created a table
SPO TABLE FOR TEXT1

CREATING ENTITIES IN PROTEGE
i created entity classes for my subjects and objects as well as object property subclasses for my predicates

subjects
