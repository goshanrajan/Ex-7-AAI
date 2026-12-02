<H3>ENTER YOUR NAME T.GOSHANRAJAN</H3>
<H3>ENTER YOUR REGISTER NO. 212225040098 </H3>
<H3>EX. NO.7</H3>
<H3>DATE: 2/12/2026</H3>
<H1 ALIGN =CENTER>Implementation of Text  Summarization</H1>
<H3>Aim: to perform automatic text summarization using Natural Language Processing (NLP) techniques. </H3> 
 <BR>
<h3>Algorithm:</h3>
Step 1 Import necessary libraries for natural language processing tasks.<BR>
Step 2: Download NLTK resources, including the punkt tokenizer and stopwords.<BR>
Step 3: Define Text Preprocessing Function to tokenize, remove stopwords, and perform stemming.<BR>
Step 4: Define the Text Summarization Function using a simple frequency-based approach.<br>
    - Calculate the frequency of each word in the preprocessed text.<br>
    - Calculate a score for each sentence based on the sum of word frequencies.<br>
    - Select the top N sentences with the highest scores to form the summary.<br>
Step 5: Construct the main program to read the paragraph  and perform text summarization<br>
      - Generate and print the original text.<br>
      - Generate and print the text summary using the  Text Summarization function<br>
<H3>Program:</H3>

```py
import nltk
from nltk.corpus import stopwords
from nltk.tokenize import word_tokenize, sent_tokenize
from nltk.stem import PorterStemmer

nltk.download("punkt", quiet=True)
nltk.download("punkt_tab", quiet=True)
nltk.download("stopwords", quiet=True)


def preprocess_text(text):
    """Tokenize text, remove stopwords/punctuation, and stem the words."""
    words = word_tokenize(text.lower())
    stop_words = set(stopwords.words("english"))
    filtered_words = [
        word for word in words
        if word not in stop_words and word.isalnum()
    ]

    stemmer = PorterStemmer()
    return [stemmer.stem(word) for word in filtered_words]


def generate_summary(text, num_sentences=3):
    sentences = sent_tokenize(text)
    if not sentences:
        return ""

    word_frequencies = nltk.FreqDist(preprocess_text(text))

    sentence_scores = {}
    for sentence in sentences:
        sentence_scores[sentence] = sum(
            word_frequencies[word]
            for word in preprocess_text(sentence)
        )

    num_sentences = max(1, min(num_sentences, len(sentences)))
    ranked = sorted(
        sentence_scores,
        key=lambda sentence: sentence_scores[sentence],
        reverse=True
    )[:num_sentences]

    # Return the selected sentences in their original document order.
    summary_sentences = [sentence for sentence in sentences if sentence in ranked]
    return " ".join(summary_sentences)


if __name__ == "__main__":
    input_text = """
Natural language processing (NLP) is a subfield of artificial intelligence.
It involves the development of algorithms and models that enact NLP.
NLP is used in various applications, including chatbots, language understanding, and language generation.
This program demonstrates a simple text summarization using NLP.
"""

summary = generate_summary(input_text)
print("Original Text:")
print(input_text)
print("\nSummary:")
print(summary)

```


<H3>Output</H3>

<img width="1227" height="320" alt="image" src="https://github.com/user-attachments/assets/f2bbcda7-08d0-49d0-b065-f65d2cc2bd6a" />
<img width="1225" height="317" alt="image" src="https://github.com/user-attachments/assets/2de757b8-ce0f-4add-8774-f0bdb58fc391" />


<H3>Result:</H3>
Thus ,the program to perform the Text summarization is executed sucessfully.


