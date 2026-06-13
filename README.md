# RhymeGame Word-Commonality (Zipf) Data

Word-commonality data used by **[RhymeGame](https://rhymegame.com)** to gauge how
common/everyday a word is (a proxy for how "singable" or usable it is in a lyric).

Each row maps a word to a **Zipf frequency** value — a logarithmic measure of word
frequency where higher = more common. On the Zipf scale, roughly: `7` ≈ extremely
common function words (`the`, `a`), `4`–`5` ≈ ordinary everyday words, `2`–`3` ≈
uncommon/rare, and below `2` ≈ very rare.

## File

- **`word-commonality-zipf.csv`** — ~99,000 rows, header `word,zipf`. Example:

  ```csv
  word,zipf
  the,7.73
  danced,4.93
  ```

## Source & attribution

This data is **derived from [wordfreq](https://github.com/rspeer/wordfreq)** by
Robyn Speer et al., licensed under the **Creative Commons Attribution-ShareAlike
4.0 International** license (CC BY-SA 4.0).

wordfreq incorporates data from OpenSubtitles, SUBTLEX (Marc Brysbaert et al.),
Wikipedia, Google Books Ngrams, and the Leeds Internet Corpus.

## What was changed (modifications)

This is **adapted material**. Starting from wordfreq's frequency data, RhymeGame:

- converted the frequencies to the **Zipf scale**,
- **lemmatized** — folded inflected forms onto their lemma (taking the max Zipf),
  so e.g. `danced` / `dancing` inherit the commonality of `dance`,
- restricted the vocabulary to words present in RhymeGame's pronunciation
  dictionary, and
- re-bucketed the values into the app's commonality tiers.

## License

This derived data is likewise made available under **CC BY-SA 4.0** (ShareAlike).
The full license text is in [`LICENSE`](LICENSE), and is also available at
<https://creativecommons.org/licenses/by-sa/4.0/>.
