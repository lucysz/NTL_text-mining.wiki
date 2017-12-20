# December 3 - 10 Week 9   
  
This week, I finally analyzed the data and tried to connect the pattern that I found using the data analysis of readability test to the likelihood of misdiagnosis. The result shows that the smog index is highest for chapter 19 and then chapter 3, which shed some light to the high probability of misdiagnosis of Bipolar related disorders. However, chapter 19 is difficult out of my expectation. Some other disorders that are usually reported as common disorders for misdiagnoses are Anxiety disorders, Depression disorders, ADHD, etc. However, these disorders have smog index not that high and even lower than the average smog index of all disorders. The result is kind of counterintuitive, so I went to visit Professor Randy Frost and he suggested that the name of disorders might cause some inflation of the smog index, especially for the long and complex names of disorders in chapter 19. So I went back to check the text for each disorder, eliminating names of disorder, reference and non-character notations (all non-letter elements except for numbers and periods). Then I did the same thing in the previous weeks, detecting the outliers, eliminating the sentences contain low information, and then calculated the smog index for each disorder. Even though the difference between every pair chapters becomes larger, Chapter 19 still has higher Smog index on average compared with Chapter 3 and other disorders that are reported as common disorders for misdiagnoses still have Smog Index lower than average. So I checked the text for those commonly misdiagnosed disorders, and I find that the language usage is truly easy but the diagnostic features contain mainly descriptive sentences and examples.   
      
So we can conclude that misdiagnosis might be related to the difficulty level of the text but it is not true for all cases. When text in diagnostic features is simple but obscure, not containing enough information to distinguish the disorder, misdiagnosis would also occur with higher possibility. However, we should also realize another possibility that there is actually no different between disorders; the classification is wrong essentially. A future direction for revision of DSM-5 is finding a balance; description of the disorder should have lower difficulty level in general but specialized enough for the key difference with other disorders. 

# November 26 - December 3 Week 9   

This week I revised the code of web scrapper and text tokenizer. The new tokneizer will not break "e.g." into 2 sentences but recognize it as a special type of word. Before computing Smog Index for any sentence or paragraph, the text was cleaned by eliminating names of disorder, reference and non-character notations (all non-letter elements except for numbers and periods) were eliminated from the text. I

In order to check whether a disorder is hard because one or two sentences in the text is extremely hard or a disorder is hard in general, I calculated the difficulty ratio (the number of polysyllabic words over the number of words in the sentence) per sentence for each of 158 disorders to detect any sentence with extremely high difficulty level and is recognized as an outlier. Then unusually difficult sentences for each diagnosis were analyzed and removed if they are irrelevant to making diagnosis. Here are some sentences that I will consider eliminating (part of sentence): 

•	About coding notes: “If the substance is known, it should be reflected in the name of the disorder upon coding.” (Chapter 16 Diagnostic Feature of Other (or Unknown) Substance Intoxication)

•	Brief Introduction of disorders: “Intellectual disability is a heterogeneous condition with multiple causes.” (Chapter 1 Associated Feature of Intellectual Disability (Intellectual Developmental Disorder))

•	Refer to a diagnostic criteria: “The learning difficulties manifest as a range of observable, descriptive behaviors or symptoms (as listed in Criteria A1–A6).” (Chapter 1 Specific Learning Disorder) But here I will delete the parenthesis but not the complete sentence. 

After cleaning and standardizing these difficult sentences, I parsed the text for each disorder into the Smog Index Calculator in Python and created the following boxplot. 



# November 12 - 19 Week 8   
  
This week, I have changed the y axis of the stacked barplot to be percentage of the whole chapter. For the most difficult chapter, Chapter 19 has 75% high level diagnoses, 25% low level diagnoses. Chapter 3 has 60% high level diagnoses and 40% medium level diagnoses. Only Chapter 3 and Chapter 19 has high level diagnoses more than 50% and Chapter 4 has high level diagnoses for just 50%. The validation of smog test is still under testing and the cutoff points of low, medium and high level are still needed to be better determined.   
The sentence check of each diagnoses text is trivial and a little bit vague. Because generally speaking, all of the descriptive text for the diagnoses have been divided into many sentences, so even though there is some sentences that are more difficult than normal level, it would not influence the whole paragraph's difficulty level that much.    
  

# November 5 - 12 Week 7   
  

This week, I fixed the problem with the beautiful soup program and the program for Smog Index Calculation program.   
The side by side boxplot has been created: x axis is the chapter, y axis measures the Smog Index. The boxplot is to some degree out of my expectation: it is a little bit strange that the chapter 19 is the most difficult chapter and then chapter 3, which is about bipolar. There are some outliers in chapter 15 and chapter 16. For chapter 15, the easiest one is Kleptomania and the hardest one is Intermittent Explosive Disorder. For chapter 16, the hardest ones are Sedative, Hypnotic, or Anxiolytic Intoxication, and Stimulant Intoxication. Among the whole data set of smog index,  the largest is Sexual Sadism Disorder and the minimum is the hair-pulling. I calculated the smog index using diagnostic features and associated features. The result index data is obtained using the text that I eliminated all other signs except for the periods.     

I also created another stacked barplot for visualization, I divided the output of the smog index into three levels, Low(index < 15), median(index<17) and high(index >= 17). The stacked barplot shows the relative difficulty between chapters and the easiest chapter are Chapter 8 and Chapter 14, each with only one diagnosis and marked as Low level; relatively difficult chapters include Chapter 3, Bipolar chapter only contains median and high level diagnoses; another relatively difficult chapter are Chapter 17 and 18, which only contain median and high level diagnoses. One interesting chapter is Chapter 19, containing either Low or High(highest) Level diagnoses.    
**Something to fix for next week:**   
1. Change the counts on y axis of the barplot to be percent. So the height of each bar would be the same and we can easily check the percent of diagnoses in the chapter is considered to be low, medium or high level diagnosis.   
2. Look at the difficulty level for each sentence in the diagnoses. We want to know whether the paragraph is considered to be difficult because it is generally difficult or just because one of the sentence in the paragraph is difficult. We might start from the most difficult chapters and check the situation and then apply the sentence checking for all sentences in the DSM-5. 

# October 29 - November 5 Week 6  

This week, we fixed the Beautiful Soup to fetch all diagnostic features and associated features. In the new version, the 5 highest scores are Sexual Sadism Disorder(22.2), Pedophilic Disorder(21.1), Voyeuristic Disorder(21.0), Substance/Medication-Induced Obsessive-Compulsive Related Disorder(20.9), Sexual Masochism Disorder(20.6). Four of them are in chapter 19 and one in chapter 16. For the next week, we will find a way to visualize the results of readability test. 

# October 22-29 Week 5

This week, I mainly concentrate on creating the data set of smog index for each diagnosis's diagnostic features. Out of 223 diagnoses, 162 have description about diagnostic features. The top five most complicated diagnoses are Bipolar and Related Disorder Due to Another Medical Condition, Sexual Sadism Disorder, Sedative, Hypnotic, or Anxiolytic Intoxication, Social (Pragmatic) Communication Disorder and Substance/Medication-Induced Obsessive-Compulsive and Related Disorder. And the easiest one is Trichotillomania (Hair-Pulling Disorder), which is reasonable.   
<b>Something that I need to fix for the future step:</b>  
1. Replace all non-character letters to be blank space(not all of them, periods and some other notation would not be eliminated). Because such as "Depression-induced" would be recognized as a single word, which will inflate the difficulty level.   
2. For some diagnoses, the diagnostic features are short, in order to have better understanding of how clinician actually feel when they are reading the text, we think include the associated features in the text that we want to analyze would be helpful. 

# October 15-22 Week 4  
I have finished the readability analysis for this week and find out some indices that can be used to analyze the readability of a text, including Flesch-Reading Ease index, Gunning Fog index, Coleman Liau index and Smog index. These indices' output approximates the U.S. grade level thought necessary to comprehend the text either using the number of syllabus in the words as the metric or using the number of words in the whole text. By comparing the indices, we can assess how difficult the DSM text is to the readers. Using Flesch-Reading Ease index as our main index, the text is marked as "difficult" if index >=30 and "very confusing" if index < 30. I calculated the index for each diagnosis in DSM-5(diagnostic criteria, diagnostic feature and all other description about that diagnosis) and find that except for 18 diagnoses which are marked as "difficult", all other diagnoses are marked as "very confusing", which means they are difficult to understand even for college graduates. However, some problems involve in my algorithm:    
  
1. Even though some diagnoses do not contain much difficult information, the whole description text for each diagnosis is usually very long and complicated. It is not representative enough using the whole description text. A more accurate way to do this is narrowing the scope: just calculate the readability index using diagnostic feature for each diagnosis.  
   
2. Right now, we use Flesch-Reading Ease index as our main index, but so many studies found that "The Flesch-Kincaid formula significantly underestimated reading difficulty compared with the gold standard SMOG formula." So compared with Flesch-Reading Ease index, SMOG Index, particularly used for checking health messages, should be regarded as our main index.   

Besides, I also did the sentimental analysis separately for positive tones and negative tones. The result is still the same that most of the diagnoses are highly negative. However, as we are using the lexicons that is not especially designed for health issues, some of the neutral words in the health text would be regarded as the negative in real life. So we can expect that the negativity is definitely overestimate using lexicon of English language. I found some one built the lexicon especially for health issues online using some high-level machine learning and computational technique, but that lexicon is not open to public.   
A possible way to fix such problem is instead of analyzing sentiment in the text, we analyze the appearance and disappearance of the symptom by analyzing some most common adverbs.(using speech tag) However, this part is still obscure and needs further discussion.

# October 1-15 Week 2 & 3
Still getting familiar with Beautiful Soup for scrapping the DSM-5 online version. Some difficulties include:  
  
1. I am able to scrap the code, the name and the diagnostic criteria separately into different files but as some diagnostic do not have corresponding codes and also have tables in the criteria. It is difficult to match them.   
2. I still feel unfamiliar with some of the functions of Beautiful Soup, so I am still reading through the documentations.   

For the sentimental analysis part. I used the algorithm to tokenize all text in each chapter using the file I created with Beautiful soup(so the file only contains the main contents but not name or code for the diagnoses). Each word is tagged as positive tone or negative tone and the program counts how many tags(positive and negative) have been created. The positive/ negative tones are determined according to the positive.yml and negative.yml found online. So some of the details about these two files still need to be checked.   
Using this program just for now, all of the chapters are negative with the sentiment score smaller than -1000. (The tone is negative when sentiment score is negative, vice versa. And the more negative the score is, the more negative the tone is.) So right now we don't know how much precisely the chapters are negative but at least we know using such algorithm, chapters are indeed negative. And we need to think of an adjustment of this sentiment bias. But it makes sense because it is a diagnostic manual about mental disorder; a lot of words' usage must be negative-toned.    
  
Right now I am also working on the bias caused by the readability and still working on the programming stuff. 
  
For the gender bias, it is similar with the sentimental bias detecting but for this moment I cannot find a collected file of gender-biased words. More research needs to be done with gender bias. 

To-do List:  
1. For Readability:
Try by diagnoses but not the whole chapter (Check)  
Check see whether one diagnoses make the whole chapter very confusing. (Check)  
Check the indices and their cut-off point.(Check)


# September 18-25 Week 1

Going over the techniques that we used to reduce the bias in the DSM-5 in this summer: tf-idf, cosine similarity, etc. However, during this summer we did not get in touch with the grammar bias, such as the similarity of the construction of sentences. The raw data of tf-idf on the features of 500 of n-grams(3-6) is in  the repository and we probably want to do with more features and all n-gram sizes. The plain text file of the DSM-5 is also in the repository. 
  
**Some techniques that I found to detect the text bias include:**    
 
**1. Keyword Analysis:**  
   Keyword analysis is usually the first step of analyzing text bias. We use the TF-IDF(text frequency- inverse document frequency) to do the keyword analysis which measures the randomized frequency(weight) that a keyword appears in the document. Not just decomposing a sentence into keywords, we still want to maintain some sentence structure and meanings of phrases. So we calculated the TF-IDF value on n-grams of 3-6. (*3 is the min number of words in a cluster that can express certain meaning in English language).    
  
**2. Article Grammatical and Lexical Differences:**  
   The example of article grammatical and lexical differences:   
 
   _To attract the readers’ attention, journalists often use descriptive language that involves the use of colorful adjectives.The use of adverbs in news writing is not against the rules, but most of them are not necessary and the overuse of them can be considered bad journalistic writing style. It has been proven that not only lexical choices can lead to slanted reporting, but even simple syntactic structure of sentences, such as the use of active or passive constructions, which allow a reporter to suppress the agent of the news actions._    

   Solution to deal with the article grammatical and lexical differences is using a parser to extract SVO(subject-­‐verb-­‐object) triplets.   

**3. Readability**  
  Another possible bias is Readability, a possible essential part in our project. Because DSM-5 is written by the psychologists but used by clinicians. Measuring how well the clinicians can understand the text in DSM-5 would to some degree measure the bias that why certain diagnoses are always made compared with others by certain clinicians. Readability can be calculated using two metrics: 1. complexity of sentences; 2. complexity of words. The formula of readability is provided below:  
  0.1579(Difficult words/Words * 100) + 0.0496(Words/Sentences)
