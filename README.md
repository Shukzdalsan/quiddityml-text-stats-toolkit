# Text stats toolkit

[![Built on QuiddityML](https://img.shields.io/badge/Built%20on-QuiddityML-e8b44a)](https://quiddityml.com)

A word count alone says little about how hard a text is to read. Build three small text functions and use them to compare a children's story with a rental contract.

## What I found

The story has more words than the contract. The contract has the longer longest word.

The word count (total number of words) tells you more about how hard each text is to read, because longer texts generally require more effort to process and understand. The length of the longest word matters less for overall readability.

If `longest_word` kept the periods, it would return `'dreamed.'` for the story (with the period attached), since `'dreamed'` is 7 letters and `'chasing'` is 7 letters, but `'dreamed.'` would be 8 characters, making it technically longer. However, since the function strips periods first, it correctly returns `'chasing'` (the first 7-letter word).

## What I built

Your three functions count the words in a text, find its longest word without the punctuation and return both in one summary dict.

## Skills

- Functions
- Return values
- String methods
- Dictionaries

## Run it

```bash
pip install -r requirements.txt
jupyter notebook project.ipynb
```

---

Built step by step on [QuiddityML](https://quiddityml.com), the ML course where you learn by building. Python for ML, Unit 10: Functions.
