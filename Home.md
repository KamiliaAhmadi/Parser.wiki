The main goal of this project is to enhance the life of the visually impaired people. This project aims to build maps for enhancing the navigation of blind people based on narrative description of the environment. Utilizing natural language processing techniques, we extract information from the description of the environment like university campuses, airports, and hospital and build a graph-based map which is readable for a robot. The robot is then programmed to help the blind people in order to navigate without assistance.

We first the part of speech using Stanford Parser (http://nlp.stanford.edu/software/lex-parser.shtml). Stanford parser generates a tree of sentences with the tag of each word of the sentence. Then we aim to extract landmarks and associated actions in order to build the navigation graph. Extracting land marks and actions are mainly based on the following approaches: 1) preposition-based extraction, 2) article-based extraction, 3) utilizing existential quantifiers, 4) verb-based extraction, and 5) detecting the passive sentences. Having a parsed tree of a sentence using Stanford parser, our algorithm assesses all of the nodes and their tagged labels from the root of the tree to the leaves using Depth First Search.

**Preposition based extraction**
In this type of extraction, we expect if a preposition detected, then a noun phrase excels the preposition. The noun phrase is extracted as our land mark and the action associated with the extracted landmark is the nearest tagged verb before the preposition.

**Article based extraction**
For article-based extraction, we traverse the tree from root to reach the node with the label of “DT” (the tag of the article in Stanford parser). In order to get rid of the nouns which have been mistakenly tagged as article by Stanford Parser, we check the tagged article and it must belong to the list of known articles. The list of known articles in English language includes {"the", "a", "an", "some", "this", "these", "another"}. After detecting the article, the coming noun phrase after the article is a landmark. Then starting from the marker node (which here is the article) to the left of the sentence, the first verb is the action associated with the extracted land mark. If there is no verb detected, then we use different heuristics such as 1) undetected verb technique, 2) inference based on the existence of measurement in landmark, 3) inference based on the marker staring with uppercase letters, and 4) checking the passiveness of the sentence.  


**Extraction based on existential quantifiers**	
When there is an existential quantifiers in a sentences, generally it is followed by a noun phrase. Therefore, in this type of extraction we traverse the tree until reaching a node with the label of “EX” (which is existential quantifier based on Stanford parser), then the noun phrase coming after this node to the right, is the Landmark. Since the existential quantifiers always comes along with “is” and “are” (which are the based verbs tagged as “VB” in Stanford parser), the inferred actions associated with landmark are MTRANSes.  

**Verb-based Extraction**
In this category of extraction, there is a noun phrase is followed by a verb. The noun phrase is mainly the object of the transitive verb or simply gives information associates with the verb. In the current domain, the information is mostly the destination or the goal of the verb. Examples could be: 
•	You see the water fountain.
•	You reach the elevator.
For extracting the landmark and actions, I traverse the tree until detection of a node which has one of the following tags as {"VBP", "VB", "VBN", "VBG", "VBD", "VBZ" }. The node is the action of the sentence but since Stanford Parser sometimes mistakenly tags none verbs as verb I need to check the tagged verb with our dictionary of none verbs. Afterward, the noun phrase coming after this node is the Landmark associated with the extracted action. 


**Passive sentences**
A sentence is passive if the detected verb is pat participle (tagged as “VBN”) and the leaf comes before it is tagged as “VBZ”, “VBN”, or “VB”. Some passive sentences has 3 parts like “has been detected” then I need to check the two leaves to the left of the current leaf (“VBN”) for any occurrence of nodes with tags of “VBZ”, “VBN”, or “VB”. Then the first noun phrase to the left of the passive verb is a Landmark.


