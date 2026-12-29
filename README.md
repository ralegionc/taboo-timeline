# When did words become swears?

In a novel from 1850 you might read "be d--d". The printer didn't dare to write "damned" in full. Today nobody minds. But other words that used to be normal are now off limits.

I wanted to see this in numbers. **What counts as offensive moved in three waves: first religion, then the body, then race.**

![When each word was considered offensive in print](figures/fig2_timeline.png)

## How do you measure shame?

By counting dashes! Google has scanned millions of books and publishes how often each phrase appears in each year. So for every year I can ask: of all uses of a swear word, how many were printed with dashes?

**The catch:** "d-d" could be anything, for example something from chemistry. So I only look inside fixed phrases. In "be d--d", it can only be one word.

## A second witness: Parliament

The British House of Commons has a written record of every debate. I read 15,531 days of it with a program, 983 million words. When a member goes too far, the Speaker steps in: "I must ask the honourable Member to withdraw that word." I counted which words lead to that.

## What I found

**First religion.** "Damn" had its peak in 1834, when 31% of uses were hidden. Now it's 0.3%.

**Then the body.** The best-known swear words of today were hidden most often in the 1910s and around 1949.

**Then race.** This one is different. The n-word was never hidden behind dashes. Instead, people began to talk *around* it: "the n-word". That was very rare in 1960 and rose steadily until the 2010s. The Commons record shows the change too. Between 1919 and 1979 the word was said in full 315 times. Since 2000, more than half of the few mentions have been "the n-word".

**Parliament worries about something else.** Swearing isn't the worst thing there. It's calling someone a **liar** or a **hypocrite**. After "hypocrite", the Speaker steps in about 80 times more often than normal. After "damn", it's 6 times.

## Is it only chance?

I repeated the analysis 11 times and changed one decision each time, such as which phrases count. The order of the waves stayed the same every time.

## Try it yourself

```bash
git clone https://github.com/ralegionc/taboo-timeline
cd taboo-timeline
pip install -r requirements.txt
python fetch_ngrams.py
python ngram_index.py
```

This gets the numbers for the books, with about 200 requests. The debates need 1.9 GB and more time. All steps are in the technical write-up.

You can also try single phrases in the [Google Books Ngram Viewer](https://books.google.com/ngrams).

## What it can't tell you

- **A dash is a printer's decision,** not the opinion of the whole country.
- **Books aren't how people talk.** On the street, it sounded different.
- **It's only English,** and the Parliament is only one place.

## Finding your way around the code

| File | What it does |
|---|---|
| `words.py` | The words, phrases and kinds of dashes |
| `fetch_ngrams.py` | Gets the numbers from Google |
| `ngram_index.py` | Calculates how often a word was hidden |
| `hansard_index.py` | The same for Parliament |
| `sensitivity.py` | Repeats it with other decisions |

Start with `words.py`. Please note that it contains the words in full.

## Want the details?

The [technical write-up](docs/TECHNICAL.md) has all numbers and many traps, such as old print where an "s" looks like an "f".
