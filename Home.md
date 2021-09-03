# Tokenizing the data of webpage and finding most discussed topics and visualizing it

I'm going to choose one webpage and pull data from it. Let's use the Tokenizing approach to find out high-frequency words in the data from the webpage. We will visualize the high-frequency words using a line graph, bar chart, and pie chart after we have obtained them.


### Import the below mentioned packages

```
import urllib.request as request 
import nltk
from bs4 import BeautifulSoup
from nltk.corpus import stopwords
import matplotlib.pyplot as plt
```

Now let's fetch data of the following webpage URL: [https://en.wikipedia.org/wiki/SpaceX](https://en.wikipedia.org/wiki/SpaceX)

Using 'urllib.request' package we are fetching data from a webpage.

```
# Sending request to fetch data of weburl
response = request.urlopen('https://en.wikipedia.org/wiki/SpaceX')

# Reading the response
html = response.read()
```
you will receive the data from the webpage and store it in the variable 'html'. Received response/data will contain whole webpage data including HTML tags which we don't require and will be removing.

Now we have to parse and start cleaning the data. Inorder to fetch only main text by removing the HTML tag we will use BeautifulSoup package as shown below:

```
# parsing the response to html
soup = BeautifulSoup(html,"html5lib")

# Fetching only the text 
text = soup.get_text(strip=True)

```
At This point, We have obtained only the main text by removing the HTML tags and excess spaces.

Now perform the tokenization on the data. Tokenization is nothing but breaking down the data into smaller chunks. In general, we have two types of tokenizations, one is word tokenization and the other is sentence tokenization.

We are performing word tokenization.
```
# tokenizing by word
tokens = [ t for t in text.split()]
```


we have tokenized the data, but it contains general English words which are used for grammar to form structure sentences(Eg: the,is,are..etc). 
So, while analyzing the data we have to remove those. Those common words are fetched from "stopwords" package.

Cleaning the Data by removing stopwords.

```
### duplication of tokens data to clean_tokens variable.
clean_tokens = tokens[:]

### Remove the token if it is present in stopwords.
for token in tokens:
    if token in stopwords.words('english'):
        clean_tokens.remove(token)
```

We have cleaned the tokenized data. Now we need to find the frequency of words for which we are going use NLTK package.

```
# Find the frequence of the words
freq = nltk.FreqDist(clean_tokens)
```
We have obtained the frequency of words result in the variable 'freq'.we can go ahead and use 'freq' for visualizing. But to make it a little more interesting let's add one condition to it.

**Condition - Remove the words which are repeated less than 5 times.

```
newDict_tokens = freq.copy()

# Deleting words which are repeated less than 5 times
for key,val in freq.items():
    if val < 5:
        newDict_tokens.pop(key)
```
Removed the words which aren't repeated more than 5 times. 

Now we have a list of words and their frequencies. So, lets visualize obtained information in a line graph.

```
# Data visualization using line graph
## showing top 10 high frequency word 
newDict_tokens.plot(10,cumulative=False,title="Top 10 high Frequency words\n")
```

![](https://github.com/dineshsayana/NLP/blob/main/figure%201.PNG)

## Representing same data in form of bar chart and pie chart

```
dict1 = dict(newDict_tokens)
sorted_dict = {}
sorted_keys = sorted(dict1, key=dict1.get,reverse=True)
count =0
for t in sorted_keys:
    sorted_dict[t] = dict1[t]
    count+= 1
    if count == 10:
        break

keys = sorted_dict.keys()
values = sorted_dict.values()


plt.bar(keys,values)
plt.xticks(rotation = 45)
plt.title("\nTop 10 high Frequency words\n",fontweight='bold')
plt.xlabel("words",fontsize=14)
plt.ylabel("No.of times repeated",fontsize=14)

plt.show()
```
![](https://github.com/dineshsayana/NLP/blob/main/bar_chart_fig.PNG)

* PIE Chart
```
plt.pie(values,labels=keys)
plt.title("\nTop 10 high Frequency words\n",fontweight='bold')
plt.show()
```

![](https://github.com/dineshsayana/NLP/blob/main/pie_chart_fig.PNG)


