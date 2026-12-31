# Polish language rules

Run `./foma2fst NAME` in this directory to compile `NAME.foma` into
`data/languages/Polish/NAME.fst`. Use `./checktrans` to test the result.

## G2P compatibility

`./foma2fst g2p` builds a three-part FST for RHVoice 1.18 or newer.
The first network handles Unicode transliteration and Greek elision.
The second converts the resulting symbols to phonemes, and the third assigns
stress (`stress.foma`).
Keeping the networks separate reduces the number of transitions.

For packages supporting earlier engines, run `./foma2fst g2p --legacy`
as the last build step, including after `./chardescupdate`. This replaces
the same output file with one composed network. Older engines would read
only the first part of the multi-part file.

## Pronunciation exceptions

Use `data/languages/Polish/userdict/src/dict.txt` for initialisms, names,
stress overrides and spelling changes. For example, `s(i=j)est{a,y}*` keeps
*siesta* and *siesty* in one word. An ampersand creates a new word
with its own stress and grammatical role. Avoid it inside a single word.

The dictionary sees the original spelling, before Unicode transliteration.
For rules that depend on phonetic context or need to cover transliterated
input, edit `exceptions.foma` and rebuild G2P.

A voiceless consonant normally devoices *w*, *z* and *rz* after it. This is
wrong at the seam of a compound: *sześćwatowy*, *wszechwładny* and
*ekswojskowy* have a voiced *w*, *pięćsetzłotowy* has a voiced *z*. When
another first part turns up, add it to `CompoundSeam` in `exceptions.foma`
and test the inflected forms and the form with *nie-*.

Foreign words are read as they are spelled, so *Twitter*, *switch* and
*software* keep a voiced *w* too. Their contexts are in `EnglishW`.

The conditional endings *-by*, *-bym*, *-byś*, *-byśmy* and *-byście* do not
move the stress: *zrobiłby* is stressed like *zrobił*, *zrobilibyśmy* like
*zrobili*. The rule is in `stress.foma`, together with the nouns and adjectives
that only look like conditionals, such as *żałoby* and *słaby*.

The separate Ancient Greek dictionary handles Greek spelling and diacritics
before transliteration.

## Transcription tests

Run `./checktrans` after rebuilding the rules or editing the dictionary.
All suites use one `input=expected` pair per line.

- `checktrans-tests.ini` checks the phoneme sequence.
- `checktrans-prosody.ini` also checks stress and word boundaries using
  `RHVoice-transcribe-sentences -s -b '#'`. Append `1` to a stressed vowel
  and separate words with ` # `, as in `Dzień dobry=dzi e1 ni # d o1 b r ih`.
- `checktrans-gpos.ini` also checks the part of speech of function words, using
  `RHVoice-transcribe-sentences -v -b '#'`, as in `to=t o1 (conj)`.

To test a different data directory, set `RHVOICE_DATA_PATH` to the directory
containing `languages` and `voices`.

## Number tests

Run `./checknumbers` with Python 3, `foma` and `flookup` on your PATH.
It compiles `numbers.foma` in a temporary directory and checks 1–999
on their own and at each scale from *tysiąc* through *bilion*. Separate
cases cover mixed groups, leading zeros, the digit limit and punctuation.

The test compares concatenated word forms. Use `./checktrans` after
rebuilding the FSTs to check tokenization and pronunciation in RHVoice.
