# Polish language rules

Run `./foma2fst NAME` in this directory to compile `NAME.foma` into
`data/languages/Polish/NAME.fst`. Use `./checktrans` to test the result.

## G2P compatibility

`./foma2fst g2p` builds a two-part FST for RHVoice 1.18 or newer.
The first network handles Unicode transliteration and Greek elision.
The second converts the resulting symbols to phonemes and assigns stress.
Keeping the networks separate reduces the number of transitions.

For packages supporting earlier engines, run `./foma2fst g2p --legacy`
as the last build step, including after `./chardescupdate`. This replaces
the same output file with one composed network. Older engines would read
only the first part of the two-part file.

## Pronunciation exceptions

Use `data/languages/Polish/userdict/src/dict.txt` for initialisms, names,
stress overrides and spelling changes. For example, `s(i=j)est*` keeps
*siesta* and its inflections in one word. An ampersand creates a new word
with its own stress and grammatical role. Avoid it inside a single word.

The dictionary sees the original spelling, before Unicode transliteration.
For rules that depend on phonetic context or need to cover transliterated
input, edit `exceptions.foma` and rebuild G2P. The separate Ancient Greek
dictionary handles Greek spelling and diacritics before transliteration.
