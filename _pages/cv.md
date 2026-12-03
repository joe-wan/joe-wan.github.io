---
permalink: /cv-test/
title: Curriculum Vitae
layout: single
author_profile: true
cv_updated: "2026-12-03"
cv_pdf: /assets/documents/wan-cv-20261203.pdf
tabs:
  - id: text
    label: Text
  - id: pdf
    label: PDF
---

<!--
Authoring:
  - Use ## for the main sections.
  - In each .cv-entries list, pair a <dt> date with a <dd> entry.
  - Use <p class="cv-line">Advisor: …</p> for a line with no space above.
  - Use <p class="cv-block">Thesis: <em>…</em></p> for a spaced block.
  - The same date-column width is shared by every section; see _sass/_cv.scss.
Content follows assets/documents/wan-cv-20261203.pdf.
-->

<p class="cv-updated">Last updated: <time datetime="{{ page.cv_updated | date: '%Y-%m-%d' }}">{{ page.cv_updated | date: '%B %-d, %Y' }}</time> (<a href="{{ page.cv_pdf | relative_url }}" download>download</a>)</p>

<div data-tabs markdown="1">

{% include tab-navigation.html id="cv" items=page.tabs default="text" label="CV format" before_title=true %}

<section id="cv-text" data-tab-panel="text" markdown="1">

<div class="cv" markdown="1">

## Employment and Education

<dl class="cv-entries">
  <dt>06/2026–</dt>
  <dd>
    <p><strong>Independent Postdoctoral Fellow, Institute of Biology, University of Graz</strong></p>
  </dd>

  <dt>10/2023–06/2026</dt>
  <dd>
    <p><strong>Postdoctoral Scholar, Institute of Ecology and Evolutionary Biology, National Taiwan University</strong></p>
    <p class="cv-line">Supervisor: Po-Ju Ke</p>
  </dd>

  <dt>09/2018–04/2023</dt>
  <dd>
    <p><strong>Doctorate, Department of Environmental Systems Science, ETH Zürich</strong></p>
    <p class="cv-line">Advisor: Thomas Crowther</p>
    <p class="cv-block">Thesis: <em><a href="https://www.research-collection.ethz.ch/handle/20.500.11850/625466">Uniting community and ecosystem ecology to understand the global carbon cycle</a></em></p>
  </dd>

  <dt>02/2018–08/2018</dt>
  <dd>
    <p><strong>Research Assistant</strong> <em>(plant pathogen ecology)</em></p>
    <p class="cv-line"><strong>Department of Biology, Stanford University</strong></p>
    <p class="cv-line">Supervisor: Erin Mordecai</p>
  </dd>

  <dt>07/2016–09/2017</dt>
  <dd>
    <p><strong>Lab Technician</strong> <em>(microbial ecology)</em></p>
    <p class="cv-line"><strong>Department of Biology, Stanford University</strong></p>
    <p class="cv-line">Supervisor: Kabir Peay</p>
  </dd>

  <dt>09/2012–06/2016</dt>
  <dd>
    <p><strong>Bachelor of Science in Computer Science and Biology, Stanford University</strong> <em>(with Honors in Computer Science; with Distinction)</em></p>
    <p class="cv-block">Honors Thesis: <em>Learning evolutionary and functional aspects of plant–fungal mutualism from public genomic data</em></p>
  </dd>
</dl>

## Fellowships and Competitive Funding

<dl class="cv-entries">
  <dt>2026–2029</dt>
  <dd>
    <p><strong>ESPRIT Postdoctoral Fellowship</strong>, Austrian Science Fund (FWF)</p>
    <p class="cv-line"><em>A unified theory of community structure and function (<a href="https://doi.org/10.55776/ESP4321625">10.55776/ESP4321625</a>)</em></p>
    <p class="cv-line">Award value: €346,505/3 years</p>
  </dd>

  <dt>2026</dt>
  <dd>
    <p><strong>Marie Skłodowska-Curie Postdoctoral Fellowship</strong>, European Commission [declined in favor of ESPRIT]</p>
    <p class="cv-line"><em>COMMSTRUCT: A unified theory of community structure (<a href="https://circabc.europa.eu/ui/group/9a4230a6-2769-4067-b136-3e238ae65fa6/library/775b3131-8f5d-400c-91aa-79996c205a3e/details">101281892</a>)</em></p>
    <p class="cv-line">Award value: ∼€214,345/2 years [declined; no funds received]</p>
    <p class="cv-line">Call success rate: 9.6%</p>
  </dd>

  <dt>2025</dt>
  <dd>
    <p><strong>Climate Change Graz Postdoctoral Fellowship</strong>, University of Graz [declined in favor of ESPRIT]</p>
    <p class="cv-line"><em>Harnessing coexistence theory to predict dune ecosystem resilience</em></p>
    <p class="cv-line">Award value: €8,000/3 months [declined; no funds received]</p>
  </dd>

  <dt>2025</dt>
  <dd>
    <p><strong>Postdoctoral Subsidy</strong>, NTU Office of Research and Development</p>
    <p class="cv-line"><em>Beyond coexistence: how do soil legacy effects shape plant community structure? (114L4000-1)</em></p>
    <p class="cv-line">Award value: NT$1.04 million/1 year [total ≈€28k; 7.5 mo. used]</p>
  </dd>

  <dt>2024</dt>
  <dd>
    <p><strong>NSTC Postdoctoral Fellowship</strong>, National Science and Technology Council, Taiwan</p>
    <p class="cv-line"><em>Nonlinear and multispecies dynamics in the plant–soil feedback system (113-2811-B-002-118)</em></p>
    <p class="cv-line">Award value: NT$1.00 million/1 year [total ≈€27k; 6 mo. used]</p>
  </dd>

  <dt>2023</dt>
  <dd>
    <p><strong>Postdoctoral Subsidy</strong>, NTU Office of Research and Development</p>
    <p class="cv-line"><em>Understanding frequency dependence in temporal plant–soil feedback (112L4000-1)</em></p>
    <p class="cv-line">Award value: NT$0.93 million/1 year [total ≈€25k; 10.5 mo. used]</p>
  </dd>
</dl>

## Publications

<div class="cv-publications" markdown="1">

<div class="cv-publication-heading" markdown="1">

### As first or co-first author:

<p class="cv-publication-key">(* equal contribution; § mentored trainees)</p>

</div>

**J. Wan**, H.-C. Lo<sup>§</sup>, G.-Y. Chen<sup>§</sup>, S.-C. Huang<sup>§</sup>, J.-Z. Liu<sup>§</sup>, C.-T. Tsai<sup>§</sup>, and P.-J. Ke (2026). “Invasion analysis for structured populations: analytical principles and numerical workflows”. _bioRxiv_. DOI: <a class="cv-doi" href="https://doi.org/10.64898/2026.11.04.763670">10.64898/2026.11.04.763670</a>. preprint.

C.-L. Huang<sup>*§</sup>, **J. Wan**<sup>*</sup>, S. Wei, C.-H. Chang-Yang, and P.-J. Ke (2026). “Plant–soil feedback persists beyond host death to shape density-dependent plant competition”. _Plant and Soil_. DOI: <a class="cv-doi" href="https://doi.org/10.1007/s11104-026-08731-0">10.1007/s11104-026-08731-0</a>.

**J. Wan**, P.-J. Ke, I. Hordijk, L. Bialic-Murphy, and T. W. Crowther (2025). “Functional coexistence theory: Identifying mechanisms linking biodiversity and ecosystem function”. _Ecological Monographs_ 95.3. DOI: <a class="cv-doi" href="https://doi.org/10.1002/ecm.70033">10.1002/ecm.70033</a>.

P.-J. Ke<sup>*</sup> and **J. Wan**<sup>*</sup> (2023). “A general approach for quantifying microbial effects on plant competition”. _Plant and Soil_ 485.1. DOI: <a class="cv-doi" href="https://doi.org/10.1007/s11104-022-05744-3">10.1007/s11104-022-05744-3</a>.

**J. Wan** and T. W. Crowther (2022). “Uniting the scales of microbial biogeochemistry with trait-based modelling”. _Functional Ecology_ 36.6. DOI: <a class="cv-doi" href="https://doi.org/10.1111/1365-2435.14035">10.1111/1365-2435.14035</a>.

P.-J. Ke<sup>*</sup> and **J. Wan**<sup>*</sup> (2020). “Effects of soil microbes on plant competition: a perspective from modern coexistence theory”. _Ecological Monographs_ 90.1. DOI: <a class="cv-doi" href="https://doi.org/10.1002/ecm.1391">10.1002/ecm.1391</a>.

G. R. Smith<sup>*</sup> and **J. Wan**<sup>*</sup> (2019). “Resource-ratio theory predicts mycorrhizal control of litter decomposition”. _New Phytologist_ 223.3. DOI: <a class="cv-doi" href="https://doi.org/10.1111/nph.15884">10.1111/nph.15884</a>.

**J. Wan**, M. Qu, X. Hao, R. Motha, and J. Qu (2015). “Assessing the impact of year 2012 drought on corn yield in the US Corn Belt using precipitation data”. _Journal of Earth Science and Engineering_ 5. DOI: <a class="cv-doi" href="https://doi.org/10.17265/2159-581X/2015.06.001">10.17265/2159-581X/2015.06.001</a>.

### Other publications:

Y. Zou, G. R. Smith, T. Lauber, **J. Wan**, H. Ma, N. Gorelick, C. M. Zohner, and T. W. Crowther (2026). “Larger forest patches have greater per-area productivity”. _Nature Ecology & Evolution_ 10.7. DOI: <a class="cv-doi" href="https://doi.org/10.1038/s41559-026-03075-5">10.1038/s41559-026-03075-5</a>.

P.-J. Ke, G. S. Kandlikar, S. X. Ou, G.-C. Hsu, **J. Wan**, and M. Krishnadas (2025). “Time will tell: The temporal and demographic contexts of plant–soil microbe interactions”. _Ecological Monographs_ 95.3. DOI: <a class="cv-doi" href="https://doi.org/10.1002/ecm.70032">10.1002/ecm.70032</a>.

C. E. Willing, **J. Wan**, J. J. Yeam, A. M. Cessna, and K. G. Peay (2024). “Arbuscular mycorrhizal fungi equalize differences in plant fitness and facilitate plant species coexistence through niche differentiation”. _Nature Ecology & Evolution_ 8.11. DOI: <a class="cv-doi" href="https://doi.org/10.1038/s41559-024-02526-1">10.1038/s41559-024-02526-1</a>.

M. E. Van Nuland, P.-J. Ke, **J. Wan**, and K. G. Peay (2023). “Mycorrhizal nutrient acquisition strategies shape tree competition and coexistence dynamics”. _Journal of Ecology_ 111.3. DOI: <a class="cv-doi" href="https://doi.org/10.1111/1365-2745.14040">10.1111/1365-2745.14040</a>.

J. Maschler, L. Bialic-Murphy, **J. Wan**, L. C. Andresen, C. M. Zohner, P. B. Reich, A. Lüscher, M. K. Schneider, C. Müller, G. Moser, J. S. Dukes, I. K. Schmidt, M. C. Bilton, K. Zhu, and T. W. Crowther (2022). “Links across ecological scales: Plant biomass responses to elevated CO<sub>2</sub>”. _Global Change Biology_ 28.21. DOI: <a class="cv-doi" href="https://doi.org/10.1111/gcb.16351">10.1111/gcb.16351</a>.

T. Větrovský, P. Kohout, M. Kopecký, A. Machac, M. Man, B. D. Bahnmann, V. Brabcová, J. Choi, L. Meszárošová, Z. R. Human, C. Lepinay, S. Lladó, R. López-Mondéjar, T. Martinović, T. Mašínová, D. Morais, D. Navrátilová, I. Odriozola, M. Štursová, K. Švec, V. Tláskal, M. Urbanová, **J. Wan**, L. Žifčáková, A. Howe, J. Ladau, K. G. Peay, D. Storch, J. Wild, and P. Baldrian (2019). “A meta-analysis of global fungal distribution reveals climate-driven patterns”. _Nature Communications_ 10.1. DOI: <a class="cv-doi" href="https://doi.org/10.1038/s41467-019-13164-8">10.1038/s41467-019-13164-8</a>.

T. W. Crowther, J. van den Hoogen, **J. Wan**, M. A. Mayes, A. D. Keiser, L. Mo, C. Averill, and D. S. Maynard (2019). “The global soil community and its influence on biogeochemistry”. _Science_ 365.6455. DOI: <a class="cv-doi" href="https://doi.org/10.1126/science.aav0550">10.1126/science.aav0550</a>.

M. Duhamel, **J. Wan**, L. M. Bogar, R. M. Segnitz, N. C. Duncritts, and K. G. Peay (2019). “Plant selection initiates alternative successional trajectories in the soil microbial community after disturbance”. _Ecological Monographs_ 89.3. DOI: <a class="cv-doi" href="https://doi.org/10.1002/ecm.1367">10.1002/ecm.1367</a>.

N. Weber, D. Liou, J. Dommer, P. MacMenamin, M. Quiñones, I. Misner, A. J. Oler, **J. Wan**, L. Kim, M. Coakley McCarthy, S. Ezeji, K. Noble, and D. E. Hurt (2018). “Nephele: a cloud platform for simplified, standardized and reproducible microbiome data analysis”. _Bioinformatics_ 34.8. DOI: <a class="cv-doi" href="https://doi.org/10.1093/bioinformatics/btx617">10.1093/bioinformatics/btx617</a>.

A. Schuler, V. Liu, **J. Wan**, A. Callahan, M. Udell, D. E. Stark, and N. H. Shah (2016). “Discovering patient phenotypes using generalized low rank models”. _Biocomputing 2016: Proceedings of the Pacific Symposium_. World Scientific. DOI: <a class="cv-doi" href="https://doi.org/10.1142/9789814749411_0014">10.1142/9789814749411_0014</a>.

M. Qu, **J. Wan**, and X. Hao (2014). “Analysis of diurnal air temperature range change in the continental United States”. _Weather and Climate Extremes_ 4. DOI: <a class="cv-doi" href="https://doi.org/10.1016/j.wace.2014.05.002">10.1016/j.wace.2014.05.002</a>.

</div>

## Teaching, Mentorship, and Service

<dl class="cv-entries">
  <dt>2024</dt>
  <dd>
    <p><strong>Community Ecology</strong> (National Taiwan University, EEB5103)</p>
    <p class="cv-block">Guest Lecture: <em>Biodiversity–Ecosystem Function</em></p>
  </dd>

  <dt class="cv-years">2018, 2019, 2020</dt>
  <dd>
    <p><strong>Ecology and Evolution: Term Paper</strong> (ETH Zürich, 701-1460-00L)</p>
    <p class="cv-line"><strong>Ecology and Evolution: Seminar</strong> (ETH Zürich, 701-1460-00L)</p>
    <p class="cv-block">Mentored Papers and Presentations: <em>Do plants share resources through networks of mutualist fungi?; Do more diverse natural communities protect people from disease?; A new ecology of positive species interactions</em></p>
  </dd>

  <dt>2019–2020</dt>
  <dd>
    <p><strong>M.Sc. Research Project</strong> (ETH Zürich, 551-1801-00L)</p>
    <p class="cv-block">Student: Simon Hepner (<em>Volatile production mediates higher-order interactions in wood decay fungi</em>)</p>
  </dd>

  <dt>2020</dt>
  <dd>
    <p><strong>Architectural Design V–IX</strong> (ETH Zürich, 052-1120-20L)</p>
    <p class="cv-block">Guest Lecture: <em>How to think like an ecologist</em></p>
  </dd>

  <dt>2018–2019</dt>
  <dd>
    <p><strong>Organizer, Zurich Interaction Seminar</strong>, ETH Zürich &amp; UZH</p>
  </dd>

  <dt>2018</dt>
  <dd>
    <p><strong>Committee on Doctoral Supervision</strong>, ETH Zürich</p>
  </dd>

  <dt>2017</dt>
  <dd>
    <p><strong>Bioinformatics Seminars</strong>, Stanford Ecology &amp; Evolution</p>
    <p class="cv-block">Topics: <em><a href="{% post_url 2024-09-09-git-tutorial %}">Basic Git for Versioning Scientific Analyses</a>, <a href="{% post_url 2017-01-13-unix-command-line %}">Unix Command Line for the Molecular Ecologist</a>, Introduction to Metabarcoding, Introduction to Genome Assembly</em></p>
  </dd>
</dl>

<div class="cv-section-heading" markdown="1">

## Peer Review

<p class="cv-publication-key">(see verified reviews on <a href="https://www.webofscience.com/wos/author/record/QWC-7565-2026">Web of Science</a>)</p>

</div>

_American Naturalist_ (2×; editor recognition for “exceptional peer review” in 2020), _Ecology Letters_ (4×), _PNAS_, _Nature Communications_, _New Phytologist_, _Journal of Ecology_ (2×), _Ecology_ (2×), _Proceedings of the Royal Society B_, _ISME Communications_, _Oikos_ (2×), _Theoretical Ecology_, _Communications Earth & Environment_, _Environmental Microbiology_

## Invited Talks

<dl class="cv-entries">
  <dt>07/2025</dt>
  <dd>
    <p><strong>Asian Conference for Mathematical Biology/Japan Society for Mathematical Biology</strong>, Special Symposium: “Emerging Mathematical and Modeling Approaches in Community and Ecosystem Ecology” (Kyoto, Japan)</p>
    <p class="cv-block">Invited Contribution: <em><a href="https://pub.confit.atlas.jp/en/event/acmbjsmb2025/presentation/SS08-01">Coexistence theory for species pools: tractable insight from the cavity method</a></em></p>
  </dd>

  <dt>07/2025</dt>
  <dd>
    <p><strong>PopBio on the Dark Side</strong> [Pan-Asia/Pacific Virtual Speaker Series]</p>
    <p class="cv-block">Virtual Seminar: <em><a href="https://www.youtube.com/watch?v=xAu3gBy1BNI">A unified theory of community structure</a></em></p>
  </dd>
</dl>

## Language Proficiency

<dl class="cv-entries">
  <dt>English</dt>
  <dd><em>native language</em></dd>
  <dt>German</dt>
  <dd><em>fluent</em></dd>
  <dt>Chinese</dt>
  <dd><em>fluent</em></dd>
</dl>

</div>

</section>

<section id="cv-pdf" data-tab-panel="pdf" markdown="1">

<embed class="cv-pdf__document fitvidsignore" src="{{ page.cv_pdf | relative_url }}" type="application/pdf" title="Curriculum Vitae PDF" width="100%" height="800">

</section>

</div>
