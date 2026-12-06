# `RusLawOD`: Russian Law Open Data

**English** | [Русский](README.ru.md)

[![Hugging Face](https://img.shields.io/badge/🤗_Hugging_Face-RusLawOD-yellow)](https://huggingface.co/datasets/irlspbru/RusLawOD) &nbsp;&nbsp;&nbsp; [![arXiv](https://img.shields.io/badge/arXiv-2406.04855-b31b1b.svg)](https://arxiv.org/abs/2406.04855) &nbsp;&nbsp;&nbsp; [![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/) &nbsp;&nbsp;&nbsp; ![R](https://img.shields.io/badge/R-4.0+-blue) &nbsp;&nbsp;&nbsp; ![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)

`RusLawOD` is a corpus of legal acts of the Russian Federation and their metadata, covering the period from 1991 to July 2026. It comprises 308,056 texts (198,777,737 tokens) of laws, non-classified federal regulations and other acts, together with their metadata.

`Version 3.1`

If you use RusLawOD in your research, please cite it (see [Citation](#citation)).

## Background

Since 1990, Russian legislation has been published in official print gazettes, and since 1990 normative legal acts cannot enter into force without official publication. Some attempts to build electronic databases of legal acts were made in the 1980s. In the early 1990s, commercial information companies created proprietary databases of legislation and court decisions. Since 2011, legal acts have been officially published on the Official Internet Portal of Legal Information ([pravo.gov.ru](http://pravo.gov.ru)). The portal now covers federal, regional and municipal legislation, but its coverage is incomplete. Moreover, officially published documents are available there only as images (scanned TIFF files or PDFs without a text layer).

We therefore use the most convenient source that can also be regarded as the most authoritative one available: IPS Zakonodatelstvo Rossii (the information legal system “Legislation of Russia”), which is part of the pravo.gov.ru portal. Publication in this system is not considered official: the date a document appears there is not the date of its official publication, and its text does not have the same legal status as the signed original.

## Corpus contents

Version `3.1` of the corpus consists of XML files containing laws of the Russian Federation, decrees of the President of the Russian Federation, resolutions of the Government and other acts published through July 2026; the data were last updated from the source on 2 August 2026. Each XML file contains the text of an act and the legal metadata extracted from the source.

The texts and metadata come from IPS Zakonodatelstvo Rossii ([pravo.gov.ru](http://pravo.gov.ru)). This database is state-owned but is not an official publication: it provides plain-text versions of the official gazettes in which the legislation was published.

#### Number of Legal Acts Adopted Annually, 1991–2025

<br>
<div align="center" width="60%">
    <img src="figures/doc_annually.png" alt="Number of Legal Acts Adopted Annually" />
</div>
<br>

## Schema

Data should be provided in a convenient and interoperable format. We follow the [Akoma Ntoso](http://www.akomantoso.org/) standard; however, the corpus is not yet fully compatible with it, since we do not yet mark up the internal structure of documents.

## XML structure

The XML structure is shown in the annotated example below. None of the fields is mandatory: an element is present in a document only if the source provides the corresponding information.

```xml
<act> <!-- Root element: a legal act as the type of document -->
  <meta> <!-- The two main sections are metadata and text -->
    <identification> <!-- See Limitations on the identification of legal acts in Russia -->
      <pravogovruNd val="000000000" /> <!-- Internal document number on the IPS Zakonodatelstvo
      website at the time of download. It may change -->
      <issuedByIPS val="Body that issued the act according to IPS Zakonodatelstvo" />
      <docdateIPS val="00.00.0000" /> <!-- Date of signature according to IPS Zakonodatelstvo,
      format dd.mm.yyyy -->
      <docNumberIPS val="000" /> <!-- Number assigned to the document at signature, according to IPS Zakonodatelstvo -->
      <headingIPS>Title of the document in IPS Zakonodatelstvo</headingIPS>
      <doc_typeIPS val="Document type as given in the source"/>
      <doc_author_normal_formIPS val="State body that adopted the act, in normalized form"/>
      <signedIPS val="______"/> <!-- Name of the person who signed the act, as given in the source -->
      <statusIPS val="Утратил силу"/> <!-- In force / No longer in force / In force with amendments: status at the time of scraping, as given in the source -->
      <actual_datetimeIPS val="1710792705.7460072"/> <!-- Date and time when the data were scraped from the source website (Unix time) -->
      <actual_datetime_humanIPS val="Mon Mar 18 23:11:45 2024"/> <!-- The same, in human-readable format -->
      <is_widely_used val="1"/> <!-- 1 = yes, 0 = no: whether the document is normative and widely used (see the preprint for details) -->
    </identification>
    <references>
      <classifierByIPS val="000.000.000.000.000" /> <!-- Classification code according to IPS Zakonodatelstvo -->
    </references>
    <keywords>
      <keywordByIPS val="KEYWORD" />
    </keywords>
  </meta>
  <body>
    <textIPS> <!-- Text parsed from IPS Zakonodatelstvo.
    It may contain hyperlinks to other acts, mostly amendments,
    like this: --> text <ref>linked text</ref> text
    </textIPS>
    <taggedTextIPS> <!-- Cleaned text with morphosyntactic tagging in CoNLL-U format -->
    </taggedTextIPS>
  </body>
</act>
```

## Limitations

The corpus does not cover the entirety of Russian legal acts; rather, it represents the universe of documents published electronically in the source.

Russia has no uniform identification number for legal acts: an act can be identified only by a combination of three attributes, namely its official number, its date of signature and the state body that adopted it. The pravo.gov.ru `nd` is an internal database ID; it is not official and may change.

Only the original versions of acts (as initially signed by the adopting body) are included. The corpus does not contain consolidated texts incorporating subsequent amendments up to the present date. Amended text may appear only where the initial publication (for pre-1990 acts) already incorporated amendments.

## Publications using the corpus

The authors have published several studies based on this and earlier versions of the corpus (listed in the original language):

- Савельев Д. А. (2018). О создании и перспективах использования корпуса текстов российских правовых актов как набора открытых данных. *Право. Журнал Высшей школы экономики*, 1, 26–44. [10.17323/2072-8166.2018.1.26.44](https://law-journal.hse.ru/article/view/20373)

- Кучаков Р. К., Савельев Д. А. (2018). Сложность правовых актов в России: лексическое и синтаксическое качество текстов. Под ред. Д. Скугаревского. Серия «Аналитические записки по проблемам правоприменения». СПб.: ИПП ЕУСПб. 20 с. [https://enforce.spb.ru/images/analit_zapiski/memo_readability_2018_web.pdf](https://enforce.spb.ru/images/analit_zapiski/memo_readability_2018_web.pdf)

- Савельев Д. А. (2020). Исследование сложности предложений, составляющих тексты правовых актов органов власти Российской Федерации. *Право. Журнал Высшей школы экономики*, 1, 50–74. [10.17323/2072-8166.2020.1.50.74](https://law-journal.hse.ru/article/view/20098)

- Кучаков Р. К., Савельев Д. А. (2025). Сложность правовых актов в России: лексическое и синтаксическое качество текстов 1991–2023 годов. *Вестник Санкт-Петербургского университета. Право*, 16(3), 796–823. [10.21638/spbu14.2025.313](https://lawjournal.spbu.ru/article/view/18768)

- Савельев Д. А. (2026). «Кто ясно мыслит, тот ясно излагает», или Зачем в законодательстве Российской Федерации словосочетание «Российская Федерация» упоминается 5 миллионов раз. *Закон*, 4. https://zakon.ru/publication/igzakon/11650

#### Readability Trends in Legal Acts: 1991–2023. Type-Token Ratio (TTR)

<br>
<div align="center" width="60%">
    <img src="figures/ttrplot.png" alt="Readability Trends in Legal Acts: 1991–2023. Type-Token Ratio (TTR)" />
</div>
<br>

#### Readability Trends in Legal Acts: 1991–2023. Dependency Length (maxDepLen)

<br>
<div align="center" width="60%">
    <img src="figures/maxplot.png" alt="Readability Trends in Legal Acts: 1991–2023. Dependency length (maxDepLen)" />
</div>
<br>

## License

Under Russian law, the texts of legal acts are not subject to copyright and may be freely distributed.

All other materials are licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0).

<a rel="license" href="https://creativecommons.org/licenses/by/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by/4.0/88x31.png" /></a>

## Citation

If you use this corpus in your research, please cite:

Saveliev, Kuchakov (2024). The Russian Legislative Corpus. [arXiv:2406.04855](https://arxiv.org/abs/2406.04855).

Other publications by the authors are listed under [Publications using the corpus](#publications-using-the-corpus).

```bibtex
@article{saveliev2024russian,
  title={The {R}ussian {L}egislative {C}orpus},
  author={Saveliev, Denis and Kuchakov, Ruslan},
  journal={arXiv preprint arXiv:2406.04855},
  year={2024}
}
```

## Media coverage

Listed in the original language (Russian):

- <a href="https://www.youtube.com/watch?v=SP18pPQci64" target="_blank"><img src="figures/youtube.png" alt="youtube" /></a> Публичная лекция «Открытый корпус текстов российского законодательства» (март 2018): https://www.youtube.com/watch?v=SP18pPQci64
- <a href="https://www.youtube.com/watch?v=gL5eUu8KUr4" target="_blank"><img src="figures/youtube.png" alt="youtube" /></a> Публичная лекция «Язык права — как родной или как иностранный?» (март 2019): https://www.youtube.com/watch?v=gL5eUu8KUr4
- <a href="https://www.vedomosti.ru/opinion/articles/2017/11/23/742777-zachem-na-29000-stranits" target="_blank"><img src="figures/vedomosti.jpg" alt="vedomosti" /></a> Ведомости, «Зачем нужны законы на 29000 страниц» (ноябрь 2017): https://www.vedomosti.ru/opinion/articles/2017/11/23/742777-zachem-na-29000-stranits
- <a href="https://www.vedomosti.ru/opinion/articles/2018/12/12/789168-sud-otlichaetsya-ot-tolstogo" target="_blank"><img src="figures/vedomosti.jpg" alt="vedomosti" /></a> Ведомости, «Чем Конституционный суд отличается от Льва Толстого» (декабрь 2018): https://www.vedomosti.ru/opinion/articles/2018/12/12/789168-sud-otlichaetsya-ot-tolstogo
- <a href="https://www.advgazeta.ru/novosti/uchenye-ukazali-na-tendentsiyu-ukhudsheniya-kachestva-zakonov/" target="_blank"><img src="figures/ag.jpeg" alt="ag" /></a> Адвокатская газета, «Ученые указали на тенденцию ухудшения качества законов» (декабрь 2018): https://www.advgazeta.ru/novosti/uchenye-ukazali-na-tendentsiyu-ukhudsheniya-kachestva-zakonov/
- <a href="https://www.vedomosti.ru/opinion/articles/2019/05/30/802835-yazik-sovetskogo-zakona" target="_blank"><img src="figures/vedomosti.jpg" alt="vedomosti" /></a> Ведомости, «Подходит ли язык советского закона для закона 2019 года» (май 2019): https://www.vedomosti.ru/opinion/articles/2019/05/30/802835-yazik-sovetskogo-zakona
- <a href="https://www.vedomosti.ru/opinion/articles/2020/05/27/831308-konstitutsionnoe-dlinnoti" target="_blank"><img src="figures/vedomosti.jpg" alt="vedomosti" /></a> Ведомости, «Конституционное многословие и длинноты» (май 2020): https://www.vedomosti.ru/opinion/articles/2020/05/27/831308-konstitutsionnoe-dlinnoti
- <a href="https://zakon.ru/blog/2021/11/16/bolezn_zlovrednoj_regulyatoriki" target="_blank"><img src="figures/zakon.jpg" alt="zakon" /></a> Закон.ру, «Болезнь зловредной регуляторики» (ноябрь 2021): https://zakon.ru/blog/2021/11/16/bolezn_zlovrednoj_regulyatoriki

## Funding

The corpus was published as part of scientific project No. 17-18-01618 funded by the Russian Science Foundation.

## Contact

Project author: Denis Saveliev ([@denissaveliev](https://github.com/denissaveliev)).
For inquiries, please contact Ruslan Kuchakov at [rkuchakov@eu.spb.ru](mailto:rkuchakov@eu.spb.ru).
