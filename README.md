# Fixing mojibake

[![Built on QuiddityML](https://img.shields.io/badge/Built%20on-QuiddityML-e8b44a)](https://quiddityml.com)

Text read with the wrong encoding turns "café" into "cafÃ©", and the junk ends up in training data as if it were real words. Find where the damage happens, then write a repair that undoes it without touching good text.

![Fixing mojibake](images/step-2.png)
![Fixing mojibake](images/step-6.png)
![Fixing mojibake](images/step-8.png)

## What I found

The sources Email, Archive and partner were broken by wrongfully decoding with latin-1 and Windows-1252.
Looks_broken may say no to a correct word like naïve because it only tests latin-1, which does not support certain words.
Mojibake can be undone because the original bytes are there and just need to be decoded properly, but if the bad bytes are replaced, then we loose that possibility.

## What I built

Your repair finds text that was decoded with the wrong encoding, undoes one or more layers of Latin-1 or Windows-1252 damage, and leaves correct text unchanged.

## Skills

- Unicode
- UTF-8
- Encodings
- Data cleaning

## Run it

```bash
pip install -r requirements.txt
jupyter notebook project.ipynb
```

---

Built step by step on [QuiddityML](https://quiddityml.com), the ML course where you learn by building. Natural Language Processing, Unit 1: Welcome to NLP.
