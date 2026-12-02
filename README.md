## Meter Analyzer for Hungarian Poems:

The Python program Hunpoem\_meter\_analyzer recognizes both Hungarian quantitative and qualitative meters. It categorizes poems as dactylic, anapestic, trochaic, or iambic, and provides a regularity score between 0 and 1, indicating how consistently the poem's rhythm follows the recognized abstract quantitative meter. In addition, the program identifies qualitative meters that have an "aaaa..." or "abab..." structure.

The input to the program is the level3\_without\_meter TEI XML files from the ELTE Poetry Corpus, which contain syllable length annotations for each line. To use the program, see the documentation in the Python file.

## Evaluation data:

The file evaluation\_based\_on\_Szepes\_Szerdahelyi.tsv contains evaluation data based on the example poems from the book Verstan by Erika Szepes and István Szerdahelyi, published in 1981.

## Licence:

If you use this program, please cite one of the following papers:

Horváth, Péter 2026. Detecting Rhyme and Meter in Hungarian Poetry: From Algorithms to Web Tools and Research. Journal of Computational Literary Studies 5: 1-20. https://doi.org/10.48694/jcls.4315

Horváth Péter 2021. Két eljárás magyar nyelvű versek metrumának gépi felismertetéséhez. Digitális Bölcsészet 4: 79-103. https://doi.org/10.31400/dh-hun.2021.4.2361

This software is licensed under the [CC BY-NC](https://creativecommons.org/licenses/by-nc/4.0/) license.

## Creator:

[Péter Horváth](https://github.com/horvathpeti99)

## Acknowledgements

The authors acknowledge the support of the National Laboratory for Digital
Heritage. Project no. 2022-2.1.1-NL-2022-00009 has been implemented with the
support provided by the Ministry of Culture and Innovation of Hungary from the
National Research, Development and Innovation Fund, financed under the
2022-2.1.1-NL funding scheme.
