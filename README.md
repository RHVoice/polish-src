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
