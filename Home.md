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
