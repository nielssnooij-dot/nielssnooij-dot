## Niels Karel Snooij

I want the sea and the soil to still be worth looking at in fifty years.

That is the whole reason I do this. Take a litre of seawater from below five
hundred metres and most of what you sequence matches no described species. A
reference database answers that with silence, because a catalogue can only
return what is in it. So I build small models that read DNA and can say "this
looks like nothing I know" without knowing what it is instead.

The second half is health. Bacteria write short peptides to defend themselves,
and the genes for them sit unread in public genomes. I look for the ones whose
product has never been made, work out what it should weigh, and write the
package a laboratory would need. One laboratory has been sitting on eight of
them since 20 October 2026. Five others said no, all five for lack of capacity
rather than the science.

I measure everything against the simplest method that could give the same
answer. On recognising a taxon nothing has ever described, that method is
counting four-letter words, and it is still ahead of my model: 0.7764 against
0.7528 at 300 bases, and my interval of 0.722 to 0.7828 contains it, so the
measurement does not separate the two. I publish that as well.

### What is here

**[EH14 X](https://github.com/silentoperon/eh14x)** reads marker genes and
environmental DNA. On short amplicons it tells a real read from a PCR artefact
better than the tool people use for it, UCHIME in vsearch 2.32: 0.9735 against
0.9442 on the same set of 4,000 real and 2,000 chimeric reads, a difference of
0.0293 with interval 0.0208 to 0.0385. That set ran at equal abundance, so both
methods saw only the letters; in a real sample UCHIME also has the abundance of
every read and I do not model it. The head takes 250 to 332 bases and refuses
the rest.

**[dark-taxa-novelty](https://github.com/silentoperon/dark-taxa-novelty)** is the
benchmark, with the baseline in one numpy file so you can beat it yourself.

Nothing I have designed has been made in a laboratory yet. Negative results get
posted here too.

[Silent Operon](https://github.com/silentoperon) ·
[bioxcompute.com](https://bioxcompute.com) ·
[ORCID](https://orcid.org/0009-0001-3411-1062)
