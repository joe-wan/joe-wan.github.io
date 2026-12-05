---
layout: blog-post
title: "New paper: *Invasion analysis for structured populations*"
date: 2026-11-06
---

<div class="post-note">Also posted as a <a href="https://bsky.app/profile/joe-wan.bsky.social/post/3n3uu6sr7ik2x">Bluesky thread&nbsp;<span class="social-icon social-icon--bluesky" style="width: 1em; background-color: currentColor;" aria-hidden="true"></span></a>.</div>

<figure style="display: block; float: right; width: 220px; max-width: 45%; margin: 0 0 1em 1.5em;">
  <img src="{{ '/assets/images/structured-invasion-toy-model.svg' | relative_url }}" alt="A structured plant population with juveniles maturing into adults, adults producing juveniles, and competition from another species." style="margin-bottom: 0.5em;">
  <figcaption>A toy model with stage structure: a plant with two stages, which are impacted by a competitor.</figcaption>
</figure>

Ever worked with an ecological model where individuals differ within species—for instance, by age class? Our new preprint, [*Invasion analysis for structured populations: analytical principles and numerical workflows*](https://doi.org/10.64898/2026.11.04.763670), shows how to correctly analyze these models to determine who will persist.

Turns out, the answer is surprisingly simple!

Depending on which stages dominate, an invading population can initially grow or shrink. But after these differences fade, population growth rate converges on a value that correctly tells us if the species persists.

The key: find this stable stage structure using simulations or math.

<figure style="display: block; clear: both; width: 320px; max-width: 100%; margin: 1.5em auto;">
  <img src="{{ '/assets/images/structured-invasion-growth-rate.svg' | relative_url }}" alt="Initially different per-capita growth rates converge to the same invasion growth rate at stable age structure, before declining toward zero as the population establishes." style="margin-bottom: 0.5em;">
  <figcaption>Simulating invasion in a structured population: initially, how a species introduced strongly affects its ability to grow. Naive simulations would give the wrong answer. But waiting for stable age structure to be reached, we find the correct invasion growth rate (bracket).</figcaption>
</figure>

<figure style="display: block; float: right; width: 360px; max-width: 50%; margin: 0 0 1em 1.5em;">
  <img src="{{ '/assets/images/structured-invasion-floquet-theory.svg' | relative_url }}" alt="Floquet theory separates full population dynamics into exponential growth and periodic variation in population components." style="margin-bottom: 0.5em;">
  <figcaption>My favorite: the beautiful results of Floquet theory, long used in engineering and physics but sadly still infrequently applied in ecology (but please read <a href="https://doi.org/10.1007/s12080-008-0016-2">Klausmeier's excellent 2008 introduction</a>!)</figcaption>
</figure>

There are many ways to get the right answer. We show how to apply theories from population biology and beyond, which are still underused in community ecology.

For example, a mathematical technique known as Floquet theory provides the perfect tool to analyze invasion under periodically fluctuating conditions.

Many thanks to [Po-Ju Ke](https://pojuke.com/) and Hsiang-Chih Lo, with whom I had a lot of fun developing this story, and to the brilliant students in the [Ke Lab](https://pojuke.com/people) at National Taiwan University—Guan-Yu Chen, Shiang-Chi Huang, Jia-Zhen Liu, and Chin-Te Tsai—who contributed case studies from their own research.

<figure style="display: block; clear: both; width: 460px; max-width: 100%; margin: 1.5em auto;">
  <img src="{{ '/assets/images/structured-invasion-model-diagrams.svg' | relative_url }}" alt="Case-study model diagrams showing cannibalism, plant–pest–parasite interactions, and plant–soil feedback." style="margin-bottom: 0.5em;">
  <figcaption>Stage structure takes diverse forms. Classically, we can consider organism age—as in a model of intraguild predation and <a href="https://en.wikipedia.org/wiki/Fall_armyworm#Cannibalism">cannibalism</a> (Hsiang-Chih Lo). In epidemiology, we might have infection status—as in a model of plant-eating nematodes and their bacterial <a href="https://en.wikipedia.org/wiki/Pasteuria">parasites</a> (Guan-Yu Chen). Beyond the organisms themselves, we can consider environmental state—as in a model of plant–soil feedback (Shiang-Chi Huang, Jia-Zhen Liu, and Chin-Te Tsai).</figcaption>
</figure>

Serendipitously, there are two other great preprints on population structure this year! First, [Ryo Iritani](https://lambtani.github.io/website/)&nbsp;<a href="https://bsky.app/profile/ryosukeiritani.bsky.social" aria-label="Ryo Iritani on Bluesky" title="Ryo Iritani on Bluesky"><span class="social-icon social-icon--bluesky" style="width: 1em; background-color: currentColor;" aria-hidden="true"></span></a> and Troy Day prove why this works, and reveal its deep connection to classic population biology metrics ([*Evolutionary invasion analysis for structured populations: a synthesis*](https://doi.org/10.64898/2026.03.23.713828)). And [Joe Brennan](https://biologyjoe87.github.io/)&nbsp;<a href="https://bsky.app/profile/biologyjoe87.bsky.social" aria-label="Joe Brennan on Bluesky" title="Joe Brennan on Bluesky"><span class="social-icon social-icon--bluesky" style="width: 1em; background-color: currentColor;" aria-hidden="true"></span></a> shows how to use these growth rates to untangle coexistence mechanisms ([*A unifying framework for structured population dynamics in modern coexistence theory*](https://doi.org/10.64898/2026.11.13.766574)).

Great to see how much ecological theory is being preprinted—and looking forward to seeing this new theory applied to different real-world systems!
