# Polish language rules

Run `./foma2fst NAME` in this directory to compile `NAME.foma` into
`data/languages/Polish/NAME.fst`. Use `./checktrans` to test the result.

## G2P compatibility

`./foma2fst g2p` builds a six-part FST for RHVoice 1.18 or newer.
The first network handles Unicode transliteration and Greek elision.
The second converts the resulting symbols to phonemes. The last four assign
stress (`wordstress.foma`, `stress.foma`): they mark the words of
`nouns-yka.foma`, the endings which do not move the stress and the vowels
which are not a syllable, and then place it.
Keeping the networks separate reduces the number of transitions.

For packages supporting earlier engines, run `./foma2fst g2p --legacy`
as the last build step, including after `./chardescupdate`. This replaces
the same output file with one composed network. Older engines would read
only the first part of the multi-part file. The composed network is about
220 MB and takes about four minutes to build.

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
*zrobili*. The same holds for *-śmy* and *-ście* in the past tense: *zrobiliśmy*
and *zrobiliście* are stressed like *zrobili*. The rules are in
`wordstress.foma`, together with the nouns and adjectives that only look like
conditionals, such as *żałoby* and *słaby*. Nouns such as *specjaliście* are
listed in `nouns-liscie.foma`.

Some words are stressed on the third syllable from the end in the model norm:
*muzyka*, *polityki*, *opera*, *ryzyko*, *uniwersytet*, *czterysta*. They are
listed in `nouns-yka.foma`. Only the forms which are at most one syllable
longer than the stem have this stress: *muzyki*, *muzykom*, *politykiem*, but
*muzykami*, *politykowi*, *uniwersytetu*. A stem of `YkaStem` can have any
prefix, so check new entries against verbs and native nouns (*przetyka*,
*latarnika*, *kaplice*). Words stressed on the last syllable, such as *eksmąż*
and *wicekról*, are in the stress section of the dictionary.

Every vowel letter is a syllable of its own when the stress is placed: *moim*,
*kolei*, *idea*, *muzeum*, *nauka* are stressed on the last but one vowel. The
exceptions are in `markWeakVowel` in `wordstress.foma`: *au* and *eu* in
*auto* and *terapeuta*, *-uum* in *indywiduum*, and foreign spellings such as
*Taylor*, *street* and *House*. When a word with two adjacent vowels has the
wrong stress, narrow or extend a context there, and compare a large word list
before and after.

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
