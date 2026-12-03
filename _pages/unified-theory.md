---
permalink: /unified-theory/
title: A unified theory of community structure and function
layout: single
author_profile: true
---

<style>
  .project-language-nav {
    display: flex;
    justify-content: flex-end;
    margin-bottom: 1.25em;
  }

  .project-language-nav .pagination--pager {
    float: none;
    width: auto;
    padding: 0.35em 0.9em;
    font-size: 0.75em;
    line-height: 1.4;
    cursor: pointer;
  }

  .project-language-nav .pagination--pager:hover {
    text-decoration: none;
  }

  [data-project-language][hidden] {
    display: none;
  }

  .project-language-nav [aria-current="true"] {
    color: #fff;
    background-color: #7a8288;
    border-color: #7a8288;
  }

  /* Override --figure-width or --wrap-gap on individual figures as needed. */
  :is(.right-figure, .left-figure, .centered-figure) {
    display: block;
    width: var(--figure-width, 240px);
    max-width: 100%;
    margin: 0 auto 1em;
  }

  :is(.right-figure, .left-figure, .centered-figure) img {
    display: block;
  }

  :is(.right-figure, .left-figure, .centered-figure) > :is(img, .paired-graphics) {
    margin-bottom: 0.5em;
  }

  :is(.right-figure, .left-figure, .centered-figure) figcaption {
    margin: 0;
  }

  .centered-figure {
    float: none;
    clear: both;
  }

  .paired-figure {
    --image-width: 180px;
    --divider-width: 1px;
    --divider-gap: 1.5em;
    --figure-width: calc(2 * var(--image-width) + 2 * var(--divider-gap) + var(--divider-width));
  }

  .paired-figure .paired-graphics img {
    width: var(--image-width);
  }

  @media (min-width: 600px) {
    .right-figure {
      float: right;
      margin-inline: var(--wrap-gap, 1.5em) 0;
    }

    .left-figure {
      float: left;
      margin-inline: 0 var(--wrap-gap, 2em);
    }
  }

  .paired-graphics {
    display: flex;
    width: fit-content;
    max-width: 100%;
  }

  .paired-graphics--centered {
    align-items: center;
  }

  .paired-graphics img,
  .paired-graphics > a {
    display: block;
    min-width: 0;
    flex-shrink: 1;
    height: auto;
  }

  .paired-graphics__divider {
    align-self: stretch;
    flex-shrink: 0;
    width: var(--divider-width, 1px);
    margin-inline: var(--divider-gap, 1.5em);
    background-color: #f2f3f3;
  }

  .black-box-figure {
    --picture-width: 180px;
    --label-outset: 0.1;
    --figure-width: calc(var(--picture-width) * (1 + 2 * var(--label-outset)));
  }

  .black-box-picture {
    position: relative;
    container-type: inline-size;
    width: calc(100% / (1 + 2 * var(--label-outset)));
    aspect-ratio: 106.1348 / 102.17688;
    margin: 0 auto 0.5em;
  }

  /* Place the cropped diagram within the original species-label coordinates. */
  .black-box-picture > img {
    position: absolute;
    left: 8.65315%;
    top: 11.84886%;
    width: 85.12609%;
    height: auto;
    margin: 0;
  }

  .picture-text {
    position: absolute;
    transition: none;
    font-family: "TeX Gyre Pagella", Palatino, "Palatino Linotype", "Palatino LT Std", "Palatino Nova", "Book Antiqua", "P052", "URW Palladio L", "FPL Neu", Domitian, Georgia, serif;
    font-size: 7cqw;
    font-weight: normal;
    line-height: 1;
    color: #777a7d;
    white-space: nowrap;
  }

  .black-box-picture [data-species="1"] {
    right: calc(-100% * var(--label-outset));
    bottom: 4%;
  }

  .black-box-picture [data-species="2"] {
    top: 3%;
    left: 50%;
    transform: translateX(-50%);
  }

  .black-box-picture [data-species="3"] {
    left: calc(-100% * var(--label-outset));
    bottom: 4%;
  }
</style>

<nav class="project-language-nav" aria-label="Language">
  <a href="#en" class="pagination--pager" data-project-language-target="en" aria-controls="project-en" aria-current="true" lang="en">English</a>
  <a href="#de" class="pagination--pager" data-project-language-target="de" aria-controls="project-de" lang="de">Deutsch</a>
</nav>

<section id="project-en" lang="en" data-project-language="en" data-project-title="{{ page.title | escape }}" markdown="1">

&ldquo;A unified theory of community structure and function&rdquo; is a three-year project (2026&ndash;2029) made possible by the **Austrian Science Fund**'s ESPRIT program ([ESP4321625](https://www.fwf.ac.at/en/research-radar/10.55776/ESP4321625)).
The project is hosted by the [AG Biodiversity Sciences](https://biologie.uni-graz.at/en/unsere-forschung/ag-biodiversity-sciences-adam-clark) (Assoz. Prof. [**Adam T. Clark**](https://www.adamclarktheecologist.com/)) at the University of Graz, and led by principal
investigator Dr. [**Joe Wan**](https://joe-wan.github.io/).
Prof. [**Po-Ju Ke**](https://www.pojuke.com/) (National Taiwan University) is an international project partner.

<div class="paired-graphics paired-graphics--centered" role="group" aria-label="Project host and funder" style="margin: 0 auto 2em;">
  <a href="https://www.uni-graz.at/en/">
    <img src="{{ '/assets/images/uni-graz-logo-en.svg' | relative_url }}" alt="University of Graz" width="192">
  </a>
  <span class="paired-graphics__divider" aria-hidden="true"></span>
  <a href="https://www.fwf.ac.at/en/">
    <img src="{{ '/assets/images/fwf-logo-en.svg' | relative_url }}" alt="Austrian Science Fund (FWF)" width="240">
  </a>
</div>

## Project information

<figure class="right-figure black-box-figure">
  <div class="black-box-picture" role="img" aria-label="Black-box competition diagram: species 1 at lower right, species 2 at the top, and species 3 at lower left.">
    <img src="{{ '/assets/images/black-box.svg' | relative_url }}" alt="">
    <span class="picture-text" data-species="1" aria-hidden="true">species 1</span>
    <span class="picture-text" data-species="2" aria-hidden="true">species 2</span>
    <span class="picture-text" data-species="3" aria-hidden="true">species 3</span>
  </div>
  <figcaption><strong>Problem:</strong> current ways to predict the outcome of competition between species measure if a species avoids going extinct (<i>F<sub>1</sub></i>, <i>F<sub>2</sub></i>, <i>F<sub>3</sub></i>) but do not reveal how rare or common it will be. Our theory aims to open this <b>&ldquo;black box&rdquo;</b>.
  </figcaption>
</figure>

Ecological communities differ not only in the number of species they contain, but also in **how rare or common** these species are. For example, tropical forests contain many more species than temperate forests. At the same time, the majority of these species occur very rarely, in contrast to temperate forests, where all species are relatively common. Both aspects are important in order to understand how an ecological community functions. For example, to understand how a forest will grow under climate change, we need to know which species occur and how common or rare they will be, since the most abundant species will likely have the greatest impact on forest growth. Yet we currently understand the first aspect, the number of species, much better than the second, the abundance of species, or in other words, community structure. Mathematically, it is much more difficult to predict the structure of an ecological community than just to understand how many species it contains. This is because **complicated interactions within the entire community** determine how abundant its individual species are.

This project aims to develop a new, unified theory that predicts **how many species** occur in ecological communities, **how abundant** they are, and how they contribute to the **functioning** of the whole community. We will combine new mathematical approaches with data from real natural systems to achieve four main objectives:

<figure class="centered-figure paired-figure">
  <div class="paired-graphics paired-graphics--centered">
    <img src="{{ '/assets/images/community-classical.svg' | relative_url }}" alt="Classical community model diagram">
    <span class="paired-graphics__divider" aria-hidden="true"></span>
    <img src="{{ '/assets/images/community-cavity.svg' | relative_url }}" alt="Community cavity model diagram">
  </div>
  <figcaption><strong>Mathematical approach:</strong> instead of considering all possible ways species can interact (left), we apply methods from physics which consider average interactions (right).</figcaption>
</figure>
1. We will use **mathematical methods from physics** to model the relationships between species in ecological communities, in the same way that physicists describe the interactions between very many particles. This will allow us to develop a general theory that represents complicated ecological communities with many species in a simple and understandable way.

2. To test this theory, we will see whether it can **predict the results of large ecological experiments** in which plants (for example, from Central European grasslands) were grown together in different mixtures.

<figure class="left-figure">
  <img src="{{ '/assets/images/bodega.svg' | relative_url }}" alt="Aerial image of dunes at Bodega Bay, California, USA" width="80">
  <figcaption><strong>Example application:</strong> in collaboration with project partner Prof. Po-Ju Ke, we will predict how dune plants compete at <a href="https://nph.onlinelibrary.wiley.com/doi/10.1111/nph.17420">Bodega Bay, California, USA</a>.</figcaption>
</figure>

3. Next, we will use **aerial images of dunes** (for example, in California, USA) to see whether our theory also works for real natural communities that are constantly changing across space and time.

4. Finally, we will apply our theory to a pressing question: **How do forests respond to climate change?** Using data from forest inventories and our new methods, we will build a mathematical model that predicts how the abundance of different tree species changes under climate change and how this in turn affects forest growth.
{: start="3"}

Overall, this project will reveal fundamental rules that complete existing ecological theories in order to **better predict the structure and function of ecological communities**. This will help us to understand how ecosystems might look in a changing world and how we can better protect them.

</section>

<section id="project-de" lang="de" data-project-language="de" data-project-title="Vereinigte Theorie der Gemeinschaftsstruktur und -funktion" markdown="1">

Das dreijährige Projekt &bdquo;Vereinigte Theorie der Gemeinschaftsstruktur und -funktion&ldquo; (2026&ndash;2029) wird im Rahmen des ESPRIT-Programms ([ESP4321625](https://www.fwf.ac.at/forschungsradar/10.55776/ESP4321625)) des Österreichischen Wissenschaftsfonds (FWF) gefördert.
Das Projekt ist an der [Arbeitsgruppe Biodiversitätswissenschaften](https://biologie.uni-graz.at/en/unsere-forschung/ag-biodiversity-sciences-adam-clark) (Assoz. Prof. [Adam T. Clark](https://www.adamclarktheecologist.com/)) an der Universität Graz angesiedelt und wird von Dr. [Joe Wan](https://joe-wan.github.io/) geleitet.
Prof. [Po-Ju Ke](https://www.pojuke.com/) (National Taiwan University) ist internationaler Projektpartner.

<div class="paired-graphics paired-graphics--centered" role="group" aria-label="Projektträger und Fördergeber" style="margin: 0 auto 2em;">
  <a href="https://www.uni-graz.at/de/">
    <img src="{{ '/assets/images/uni-graz-logo-de.svg' | relative_url }}" alt="Universität Graz" width="192">
  </a>
  <span class="paired-graphics__divider" aria-hidden="true"></span>
  <a href="https://www.fwf.ac.at/">
    <img src="{{ '/assets/images/fwf-logo-de.svg' | relative_url }}" alt="Österreichischer Wissenschaftsfonds (FWF)" width="240">
  </a>
</div>

## Projektbeschreibung

<figure class="right-figure black-box-figure">
  <div class="black-box-picture" role="img" aria-label="Blackbox-Diagramm zur Konkurrenz: Art 1 unten rechts, Art 2 oben und Art 3 unten links.">
    <img src="{{ '/assets/images/black-box.svg' | relative_url }}" alt="">
    <span class="picture-text" data-species="1" aria-hidden="true">Art 1</span>
    <span class="picture-text" data-species="2" aria-hidden="true">Art 2</span>
    <span class="picture-text" data-species="3" aria-hidden="true">Art 3</span>
  </div>
  <figcaption><strong>Problem:</strong> Bisherige Methoden zur Vorhersage des Ausgangs der Konkurrenz zwischen Arten zeigen, ob eine Art überleben kann (<i>F<sub>1</sub></i>, <i>F<sub>2</sub></i>, <i>F<sub>3</sub></i>), aber nicht, wie häufig oder selten sie sein wird. Mit unserer Theorie wollen wir diese <b>&bdquo;Blackbox&ldquo;</b> öffnen.</figcaption>
</figure>

Ökologische Gemeinschaften unterscheiden sich nicht nur dahingehend, wie viele Arten in ihnen leben, sondern auch, **wie häufig oder selten** diese Arten sind. In tropischen Wäldern finden sich zum Beispiel mehr Baumarten als in Wäldern der gemäßigten Zonen. Gleichzeitig kommt der Großteil dieser tropischen Arten nur sehr selten vor, anders als in gemäßigten Wäldern, in denen jede Art relativ häufig vorkommt. Beide Aspekte sind notwendig, um zu verstehen, wie eine ökologische Gemeinschaft funktioniert. Um zum Beispiel zu verstehen, wie ein Wald unter den Bedingungen des Klimawandels wachsen wird, müssen wir wissen, welche Arten vorkommen und wie häufig oder selten sie sein werden, da die häufigsten Arten wahrscheinlich den größten Einfluss auf das Wachstum des Waldes haben werden. Leider kennen wir bisher vor allem den ersten Aspekt viel besser, also die Zahl der Arten, als den zweiten, nämlich die Häufigkeit der Arten, also die Gemeinschaftsstruktur. Mathematisch ist es viel schwieriger, die Struktur einer ökologischen Gemeinschaft vorherzusagen, als nur zu verstehen, wie viele Arten darin vorkommen. Dies liegt daran, dass **komplizierte Wechselwirkungen innerhalb der ganzen Gemeinschaft** bestimmen, wie häufig ihre einzelnen Arten sind.

Dieses Projekt hat das Ziel, eine neue, einheitliche Theorie zu entwickeln, die vorhersagt, **wie viele Arten** in ökologischen Gemeinschaften vorkommen, **wie häufig** sie sind und welche Rolle sie für die **Funktion** der ganzen Gemeinschaft spielen. Dabei verbinden wir neue mathematische Ansätze mit Daten aus der Natur, um vier Hauptziele zu erreichen:

<figure class="centered-figure paired-figure">
  <div class="paired-graphics paired-graphics--centered">
    <img src="{{ '/assets/images/community-classical.svg' | relative_url }}" alt="Diagramm des klassischen Gemeinschaftsmodells">
    <span class="paired-graphics__divider" aria-hidden="true"></span>
    <img src="{{ '/assets/images/community-cavity.svg' | relative_url }}" alt="Diagramm des Cavity-Modells">
  </div>
  <figcaption><strong>Mathematischer Ansatz:</strong> Anstatt alle möglichen Wechselwirkungen zwischen den Arten zu berücksichtigen (links), verwenden wir Methoden aus der Physik, die die durchschnittlichen Wechselwirkungen betrachten (rechts).</figcaption>
</figure>

1. Wir werden **mathematische Methoden aus der Physik** verwenden, um die Beziehungen zwischen Arten in ökologischen Gemeinschaften zu modellieren – auf die gleiche Weise, wie Physiker:innen die Wechselwirkungen zwischen sehr vielen Teilchen beschreiben. So können wir eine gemeinsame Theorie entwickeln, die komplizierte ökologische Gemeinschaften mit vielen Arten auf einfache und verständliche Weise darstellt.

2. Um diese Theorie zu verifizieren, wollen wir überprüfen, ob sie **die Ergebnisse von großen ökologischen Experimenten vorhersagen** kann, in denen Pflanzen (zum Beispiel aus mitteleuropäischen Wiesen) in unterschiedlichen Zusammensetzungen angepflanzt wurden.

<figure class="left-figure">
  <img src="{{ '/assets/images/bodega.svg' | relative_url }}" alt="Luftbild der Dünen von Bodega Bay (Kalifornien, USA)" width="80">
  <figcaption><strong>Anwendungsbeispiel:</strong> In Zusammenarbeit mit unserem Projektpartner Prof. Po-Ju Ke werden wir vorhersagen, wie Pflanzen in den Dünen von <a href="https://nph.onlinelibrary.wiley.com/doi/10.1111/nph.17420">Bodega Bay (Kalifornien, USA)</a> miteinander konkurrieren.</figcaption>
</figure>

3. Als Nächstes werden wir **Luftaufnahmen von Dünen** (zum Beispiel in Kalifornien, USA) verwenden, um zu sehen, ob unsere Theorie auch auf Gemeinschaften in der freien Natur anwendbar ist, die sich über Raum und Zeit ständig verändern.

4. Schließlich werden wir unsere Theorie auf eine ganz konkrete Frage anwenden: **Wie reagieren Wälder auf den Klimawandel?** Dafür nutzen wir Daten aus Waldinventuren und unsere Methoden, um ein mathematisches Modell zu erstellen. Dieses Modell sagt voraus, wie sich die Häufigkeit verschiedener Baumarten in Wäldern durch den Klimawandel verändert und wie sich das wiederum auf das Wachstum der Wälder auswirkt.
{: start="3"}

Insgesamt wird dieses Projekt Grundregeln aufzeigen, die die bisherigen ökologischen Theorien ergänzen, um **besser zu verstehen, wie ökologische Gemeinschaften strukturiert sind und funktionieren**. Das hilft uns einzuschätzen, wie Ökosysteme in einer sich verändernden Welt aussehen könnten und wie wir sie besser schützen können.

</section>

<script>
  (function () {
    const navigation = document.querySelector('.project-language-nav');
    const sections = Array.from(document.querySelectorAll('[data-project-language]'));
    const links = Array.from(navigation.querySelectorAll('[data-project-language-target]'));
    const page = navigation.closest('.page__inner-wrap');
    const header = page && page.querySelector('header');
    const title = header && header.querySelector('.page__title');
    const originalTitle = title && title.textContent.trim();
    const originalDocumentTitle = document.title;

    if (header) {
      header.before(navigation);
    }

    function showLanguage(language) {
      const selectedSection = sections.find(function (section) {
        return section.dataset.projectLanguage === language;
      });

      sections.forEach(function (section) {
        section.hidden = section.dataset.projectLanguage !== language;
      });

      links.forEach(function (link) {
        if (link.dataset.projectLanguageTarget === language) {
          link.setAttribute('aria-current', 'true');
        } else {
          link.removeAttribute('aria-current');
        }
      });

      if (title) {
        title.textContent = selectedSection.dataset.projectTitle;
        title.lang = language;
        document.title = originalDocumentTitle.replace(originalTitle, selectedSection.dataset.projectTitle);
      }
    }

    function preferredLanguage() {
      const languages = navigator.languages && navigator.languages.length
        ? navigator.languages
        : [navigator.language || 'en'];

      for (const locale of languages) {
        const language = locale.toLowerCase().split('-')[0];
        if (language === 'en' || language === 'de') {
          return language;
        }
      }
      return 'en';
    }

    function syncWithHash() {
      let hash = '';
      try {
        hash = decodeURIComponent(window.location.hash.slice(1));
      } catch (error) {
        // A malformed hash falls back to the browser's preferred language.
      }

      // Language hashes select content without creating a scroll destination.
      if (hash === 'en' || hash === 'de') {
        showLanguage(hash);
        return;
      }

      const target = document.getElementById(hash);
      const section = target && target.closest('[data-project-language]');
      showLanguage(section ? section.dataset.projectLanguage : preferredLanguage());
    }

    links.forEach(function (link) {
      link.addEventListener('click', function (event) {
        if (event.button !== 0 || event.ctrlKey || event.metaKey || event.shiftKey || event.altKey) {
          return;
        }

        event.preventDefault();
        // Bypass the theme's smooth-scroll handler for these state-only links.
        event.stopImmediatePropagation();
        const hash = link.getAttribute('href');
        if (window.location.hash !== hash) {
          window.history.pushState(null, '', hash);
        }
        syncWithHash();
      });
    });

    window.addEventListener('hashchange', syncWithHash);
    window.addEventListener('popstate', syncWithHash);
    window.addEventListener('languagechange', syncWithHash);
    syncWithHash();
  }());
</script>
