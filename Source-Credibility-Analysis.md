
# Source Credibility Analysis

The scope of this document is define the different procedures and methodologies that are using throughout FANDANGO in order to measure the credibility of a certain source. Firstly, when we talk about a **source**, we are referring to a Publisher or a certain author that is spreding news or any othe multimedia content throught the Internet.


## Technology involved in the Analysis

The following frameworks are employed to assess the analysis:

 1.  **Elasticsearch** which is a powerful search engine that is employed to stored the information of the different sources to be retrieved, processed or updated.
 2. **Neo4j** which is a potential Graph Framework and contains different features that might be used when analysing relationships among the different elements of the analysis.
 3. **Open Page Rank API**  [Here you can find the documentation.](https://www.domcop.com/openpagerank/documentation)
 4. **Twitter API** [Here you can find the documentation.](https://developer.twitter.com/en/docs/api-reference-index)
 5. **NewsAPI** [Here you can find the documentation.](https://newsapi.org/docs/get-started)
 6. **Botometer API** [Here you can find the documentation.](https://cnets.indiana.edu/blog/2020/09/01/botometer-v4/)

## Publisher Partial Scores
The scope of this document is to define the collection of features that are collected from publishers in order to produce the final Trustworthiness score. All the partial metrics will contain a "rank" parameter which can be understood as the score of such metric. Moreover, this rank will be between 0 and 1.

### Open Page Rank 

Using the Open Page Rank API, we are capable of measuring the importance of the source on the Internet Network. The algorithm for this purpose is based on the so-called Google Page Rank Algorithm as well as the Alexa Rank algorithm. 

Basically, the higher the rank is, the higher the importance of the source on the Internet. Therefore, the range of the algorithm is (0, +inf). 
An example of an object stored in Elasticsearch is the following:

```bash
"open_rank_analysis": {
"domain": "elconfidencial.com",
"page_rank_decimal": 6.53,
"original_rank": 20711,
"rank": 0.766,
"last_updated": "2020/10/18 00:00:00",
"analysed": true
}
```

The object above contains the following parameters:
 1. **domain**: domain of the source or publisher
 2. **page_rank_decimal**:  page rank indicator computed by the Open Page API.
 3. **original_rank**: Original Page Rank metric in the range between $(0, inf)$
 4. **rank**: The final score of the metric in the range (0, 1) after mapping the original_rank to a function in order to adequate the output in a range valid for FANDANGO.
 5. **last_updated**: The last time the metric was updated.
 6. **analysed** boolean parameter indicating whether the analysis was conducted or not with success.

### Suffix Analysis
The next metric considers the suffix of the domain since many domains are well known such as the .edu (Academic), .org(Organizations) or .gov (Goverment). On the other hand, there exist other well-known suffix such as the commercial one (.com), the network domain (.net) as well as all the countries domains. 

Therefore this metric is a straighforward calculation where each specific suffix has a **deterministic score** (i.e Academic or Goverement Suffix will have a much higher score than a .com suffix). More specifically, the weights are extracted from a Gaussian distribution $`G(\mu =0, \sigma =1)`$ where for instance the Goverment or the Academic sufixes will have a weight corresponding to the highest probability of the distribution $`(x=0)`$ and so on.

Let's see an example of the object in Elasticsearch:
```bash
"suffix_rank_analysis": {
"suffix": "com",
"importance": 2,
"rank": 0.7,
"analysed": true
}
```
The object above contains the following parameters:
 1. **suffix**: suffix extracted from the publisher
 2. **importance**: value between 1 and 5 which denotes the "trustworthiness" of the suffix (can be adapted). For instance, .gov or .edu will have more importance that .co.uk or .com
 3. **rank**: The final score of the metric in the range (0, 1) after mapping the importance to a function in order to adequate the output.
 4. **analysed** boolean parameter indicating whether the analysis was conducted or not with success.


### Category Rank
The category rank is used to attempt to distinguish between different kinds of sources such as newspapers, magazines, blogs, or scientific sites for instance. The object gathered after the analysis is the following:

```bash
"category_rank_analysis": {
"id": "daily-mail",
"name": "Daily Mail",
"description": "",
"url": "http://www.dailymail.co.uk/",
"category": "General Interest",
"language": "en",
"country_code": "GB",
"importance": 4,
"rank": 0.9,
"analysed": true
}
```
The object above contains the following parameters:
 1. **id**: a identifier of the source or publisher (lowercase name)
 2. **name**: the name of the source or publisher
 3. **description**: A description of the source or publisher if available.
 4. **url** url of the source or publisher.
 5. **category** category of the source or publisher (general, sports, entertainment, government, religion, satire, science)
 6. **language** language of the source or publisher if available, otherwise "N/A"
 7. **country_code** country code of the source or publisher if available, otherwise "N/A"
 8. **importance** importance of the category betwween 1 and 5 (can be adapted). For instance a science source will have higher importance than a entertainment site.
 9. **rank** final rank of the metric in the range (0, 1) after mapping the importance into a function
 10. **analysed** boolean parameter indicating whether the analysis was conducted or not with success.
 
### Whois Rank
This metric is devoted to investigating the registration of the source on the Internet. The higher the information we can collect, the better since it is an indicator that the source has registred the minimum set of legal data. The retrieved object is the following:

```bash
"whois_rank_analysis": {
"domain_name": "dailymail.co.uk",
"created_date": "1996/01/01 00:00:00",
"updated_date": "2019/02/15 00:00:00",
"expired_date": "2019/02/15 00:00:00",
"organization": "N/A",
"street": "N/A",
"city": "N/A",
"state": "N/A",
"postal_code": "N/A",
"country_code": "N/A",
"country": "N/A",
"registrar_name": "Nom-IQ Limited t/a Com Laude [Tag = NOMIQ]",
"registrar_ANAID": "470",
"estimated_domain_age": 8904,
"rank": 0.706,
"analysed": true
}
```
 1. **domain_name**: domain name of the source according to WHOIS
 2. **created_date**: the date when the source was firstly registered
 3. **updated_date**: an updated date when the source had to update the registration.
 4. **expired_date** expired date.
 5. **organization** organization of the registered domain if available, otherwise "N/A" 
 6. **street** street where the source was registered if available, otherwise "N/A"
 7. **city** city where the source was registered if available, otherwise "N/A"
 8. **state** state where the source was registered if available, otherwise "N/A"
 9. **postal_code** postal code where the source was registered if available, otherwise "N/A"
 10. **country_code** country code where the source was registered if available, otherwise "N/A"
 11. **country** country name where the source was registered if available, otherwise "N/A"
 12. **registrar_name** registered name of the company of the source if available, otherwise "N/A"
 13. **registrar_ANAID** registered ANAID indicator.
 14. **estimated_domain_age** estimated age of the domain in days
 15. **rank** final metric between 0 and 1 based on some parameters such as the estimated_domain_age, and how many of the registration parameters are available.
 16. **analysed** boolean parameter indicating whether the analysis was conducted or not with success.

### Text Rank

The goal of this rank is to measure the level of trustworthiness according to the credibility of the set of articles associated to the source or publisher.

```bash
"text_rank_analysis": {
"rank": 0.245,
"total_articles": 10
}
```

The following parameters are produced:
 1. **rank**: a median value of the text scores provided by the text analyser.
 2. **total_articles**: the number of articles associated to such source or publisher which were curently analysed by the text analyser of FANDANGO.

### Anonymous Rank

The objective of this metric is indicate how many authors associated to the source or publisher are unknown. This fact can be a consecuence of two main issues:
- The Crawlers were not capable of extracting the authors after scraping the source
- The authors are not included in the source

Consequently, the following parameters are computed:
```bash
"anonymous_rank_analysis": {
"rank": 0.909,
"total_authors": 10
}
```

The following parameters are produced:
 1. **rank**: percentage of unknown authors.
 2. **total_authors**: the number of authors associated to such source or publisher.

### Twitter Rank
This section is devoted to analysing the source Twitter account whether it was possible since the process includes a query using the URL of the source or publisher to retrieve the user account from Twitter. 


```bash
"twitter_rank_analysis": {
"analysed": true,
"english_score": 0.7967206940193189,
"universal_score": 0.8091273704655436,
"english_display_scores": {
"astroturf": 0.8,
"fake_follower": 0.6,
"financial": 0,
"other": 3.3,
"overall": 3.3,
"self_declared": 0.8,
"spammer": 0
},
"universal_display_scores": {
"astroturf": 0.6,
"fake_follower": 0.6,
"financial": 0,
"other": 3.7,
"overall": 3.7,
"self_declared": 1,
"spammer": 0.2
},
"rank": 0.197}
```
  1. **analysed**: boolean parameter indicating whether the analysis was conducted or not with success.
 2. **english_score**: probability of the Twitter account associated to the source or publisher to be suspicious according to a set of features via a Machine learning model english-language-based.
 3. **universal_score**: probability of the Twitter account associated to the source or publisher to be suspicious according to a set of features via a Machine learning model non-language-based.
 4. **rank**: final rank in the range (0, 1) indicating the trustworthiness of the account according to the aforementioned scores.
 
 Moreover, each of the analysers has the following parameters:
 1. **astroturf**: manually labeled political bots and accounts involved in follow trains that systematically delete content.
 2.  **fake_follower**: probability of the Twitter account to have fake followers.
 3. **financial**: probability of the Twitter account to provide financial information on their Tweets.
 4. **other**: miscellaneous other bots obtained from manual annotation, user feedback, etc.
 5. **overall**: is based on all available features (including linguistic features that assume English content) while the language-independent score excludes the language-related features
 6. **self_declared**: whether the account is in the Bot repository  [WikiBot](https://botometer.osome.iu.edu/bot-repository/)
 7. **spammer**:  probability of being spambot.

## Overall Score

The final overall score is computed by considering a probabilistic weighted average of the aforementioned features together with the importance of each of them. The importance or weight fo each feature can be easily modify according to the criteria of the experts and the reliability of each metric. Moreover, the importance is provided by an integer between 1-5, where 1 indicates the lowest grade and 5 the highest.

Currently, the importances for each metric are the following:

 1. Open Page Rank: 5
 2. Whois Rank: 5
 3. Category Rank: 4
 4. Twitter Rank: 4
 5. Suffix Rank: 2
 6. Text Rank: 1
 7. Anonymous Rank: 1

As expected, the aforementioned weights or importances must be normalized between 0 and 1 and must sum up 1 to build a final probabilistic score. To do so, we again employed a Gaussian distribution for obtaining the weights in the aforementioned specific order.

![](https://github.com/fandangOrg/fandango/blob/master/documentation/analyzers/social_graph_analyzer/images/score_publisher.PNG)

## Relevance

Another important parameter to be considered when providing any kind of score is its "relevance" or confidence. More specifically, the idea is not only producing a metric to indicate the credibility of the source but also the confidence of such score. In order to generate this relevance score, we are considering the following equation:

![](https://github.com/fandangOrg/fandango/blob/master/documentation/analyzers/social_graph_analyzer/images/eq_relevance.gif)

where the alpha parameter is 0.20 and x is the total articles that have been analysed by the publisher. Of course this metric can be modified using any other input parameter that is is desired.