---
layout: about
title: about me # also used as the navbar menu label for this page
permalink: /
#subtitle: <a href='#'>Affiliations</a>. Address. Contacts. Motto. Etc.

# Theme's photo block is off; replaced by the sidebar in the page body below.
profile: false

selected_papers: false # includes a list of papers marked as "selected={true}"
social: false # includes social icons at the bottom of the page

announcements:
  enabled: false # includes a list of news items
  scrollable: false # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: false # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

<!--
  Two columns: sidebar (left) and bio (right). On phones the sidebar sits on top.
  All about-* classes are styled in _sass/_custom-theme.scss ("ABOUT PAGE SIDEBAR"),
  which also hides the theme's name heading on this page.
  Navbar name on this page: see _includes/header.liquid.
-->
<div class="about-grid"> <!-- two-column layout: see .about-grid in _sass/_custom-theme.scss -->

  <!-- LEFT COLUMN: sidebar (see .about-sidebar in _sass/_custom-theme.scss) -->
  <aside class="about-sidebar">
    <!-- Photo. "relative_url" turns the path into the site's full URL; to swap photos, just change the file name. -->
    <img class="about-photo img-fluid z-depth-1 rounded-circle" src="{{ '/assets/img/headshot.jpeg' | relative_url }}" alt="Anthony P. Meza">

    <!-- Name and affiliation (<br> = line break) -->
    <div class="about-id">
      <h2 class="about-name">Anthony P. Meza</h2>
      <p class="about-affiliation">
        <strong>PhD Candidate</strong><br>
        Department of Physical Oceanography<br>
        MIT-WHOI Joint Program in Oceanography/<br>
        Applied Ocean Science and Engineering
      </p>
    </div>
    <!-- Location, then icon links. TODO: fill in "City, State". -->
    <div class="about-links">
      <p class="about-location"><i class="fa-solid fa-location-dot"></i> Cambridge, MA</p>
      <!-- social_links (jekyll-socials plugin) builds the icons from _data/socials.yml; edit that file to add/remove links. -->
      <div class="about-social">{% social_links %}</div>
    </div>

  </aside>

  <!-- RIGHT COLUMN: bio. markdown="1" lets you write normal Markdown inside; keep the blank lines. -->
  <div class="about-main" markdown="1">

## About Me

I am a Physical Oceanography PhD candidate in the MIT–WHOI Joint Program. My research focuses on how global ocean circulation and its drivers influence the distribution of heat and other tracers. I am particularly interested in identifying, quantifying, and understanding abyssal circulation variability over the modern era through numerical simulations and observations.

Before starting my PhD, I earned an A.S. in Mathematics from Fullerton College and a B.S. in Mathematics from the University of California, Irvine.

## Publications
- Meza, A., & Gebbie, G. (2025). Wind-driven mid-depth Pacific cooling in a dynamically consistent ocean state estimate. Journal of Geophysical Research. Oceans, 130(10), e2025JC022462. https://doi.org/10.1029/2025JC022462

## Invited Talks 
- <a href="/assets/pdf/AOML_Job_Presenatation.pdf">"How the Ocean Redistributes Heat"</a>, Atlantic Oceanographic and Meteorological Laboratory, Virtual, May 2026.

## Software 
- [autocorrstats](https://github.com/anthony-meza/autocorrstats.git): power spectrum-based correlation significance testing for autocorrelated time series
- [xndbc](https://github.com/anthony-meza/xndbc): (in development) xarray-based interface for pulling data from the National Data Buoy Center (NDBC)
- [xharmonics](https://github.com/anthony-meza/xharmonics): (in development) xarray toolkit for harmonic analysis of ocean and climate datasets

## Summer Schools & Workshops Attended
- [ECCO Summer School 2025](https://ecco-summer-school.github.io/ecco-2025/), Asilomar Conference Grounds, Pacific Grove, CA, USA — May 19–30, 2025
- [Tracer Mixing in Fluids Across Planetary Scales Summer School](https://brinmrc.umd.edu/sum24-tmfaps/), Brin Mathematics Research Center, University of Maryland, College Park, MD, USA — July 8–19, 2024

## Outreach and Leadership
  - Student Member of the American Meteorological Society Committee on Climate Variability and Change (2025 - 2026) 
  - Co-organizer of High Performance Data Analysis in Physical Oceanography Workshop (2024, [workshop repository can be found here](https://github.com/anthony-meza/WHOI-PO-HPC)) 
  - JP ASK Graduate Application Mentor (2021 - Present)
  - MIT-WHOI Joint Program Student Representative and Vice President (2022 - 2024)
  - MIT-WHOI Summer Math Refresher Instructor (2023 - 2024)
  - Co-organizer of the Graduate Climate Conference (2023)

  </div><!-- end bio -->
</div><!-- end about-grid -->
