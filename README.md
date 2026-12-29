# Movie Review Sentiment Analyzer
**Classify movie reviews as positive or negative.**

Movie Review Sentiment Analyzer reads English movie reviews and labels each one positive or negative, with the words behind the decision.

- Live app: https://usman-406.github.io/movie-sentiment/
- Cinema website integration: https://usman-406.github.io/movie-sentiment/cinema.html

## How it works
IMDB dataset (Maas et al., 2011) → cleaning (negations kept) → TF-IDF (words + two-word phrases) → Logistic Regression.
Accuracy 90.56%, F1 0.907 on 24,791 unseen test reviews. The trained model runs in the browser (`sentiment-analyzer.js`).

## Use it on any website
```html
<script src="sentiment-analyzer.js"></script>
<script>
  const result = SentimentAnalyzer.analyze("I loved this film");
  console.log(result.label); // "positive", "negative" or "unsure"
</script>
```

Built by Usman Ali (Reg. No. 8076), Abasyn University, for the Natural Language Processing course.
