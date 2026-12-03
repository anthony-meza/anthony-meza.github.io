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

# About me

Write your biography here. Tell the world about yourself. Link to your favorite [subreddit](https://www.reddit.com). You can put a picture in, too. The code is already in, just name your picture `prof_pic.jpg` and put it in the `img/` folder.

Put your address / P.O. box / other info right below your picture. You can also disable any of these elements by editing `profile` property of the YAML header of your `_pages/about.md`. Edit `_bibliography/papers.bib` and Jekyll will render your [publications page](/al-folio/publications/) automatically.

Link to your social media connections, too. This theme is set up to use [Font Awesome icons](https://fontawesome.com/) and [Academicons](https://jpswalsh.github.io/academicons/), like the ones below. Add your Facebook, Twitter, LinkedIn, Google Scholar, or just disable all of them.

  </div><!-- end bio -->
</div><!-- end about-grid -->
