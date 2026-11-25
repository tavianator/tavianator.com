<style>
@media only print {
    #mdbook-menu-bar, #mdbook-menu-bar-hover-placeholder, #mdbook-sidebar {
        display: none;
    }
    #mdbook-sidebar-toggle-anchor:checked ~ .page-wrapper {
        transform: none;
    }
    .page {
        margin: 0;
    }
    .content main a:link {
        text-decoration: none;
    }
    .content {
        font-size: smaller;
    }
    @page {
        margin: 0.5in;
    }
}
#bio {
    display: grid;
    grid-template-columns: 1fr auto;
    grid-template-areas:
        "name   contact"
        "skills contact";
    column-gap: 3em;
    /* The <h1>'s default top margin (0.67em at 2em), hoisted up here so
       #contact lines up with the top of the name */
    margin: 1.34em 0 1em 0;
    h1 {
        grid-area: name;
        margin-top: 0;
    }
    #contact {
        grid-area: contact;
        /* Line up the first line with the cap height of the <h1> */
        margin-top: 0.4em;
    }
    #skills {
        grid-area: skills;
        align-self: center;
    }
    @media (width < 540px) {
        grid-template-columns: 1fr;
        grid-template-areas:
            "name"
            "contact"
            "skills";
        #contact {
            margin-top: 0;
        }
        #skills {
            margin: 1em 0;
        }
    }
}
#contact {
    align-self: start;
    display: grid;
    grid-template-columns: min-content 1fr;
    place-items: baseline start;
    text-align: left;
    column-gap: 5px;
    p {
        display: contents;
    }
}
#skills ul {
    list-style-type: none;
    margin: 0;
    padding: 0;
    font-size: smaller;
    & + ul {
        /* 0.25em of the font-size: smaller parent */
        margin-top: calc(0.25em * 1.2);
    }
    /* Flow like text, so long items can wrap mid-item */
    li {
        display: inline;
    }
    /* The space after the bullet comes from the whitespace between
       <li>s; the one before it is non-breaking so lines never start
       with a bullet */
    li:not(:last-child)::after {
        content: '\a0•';
    }
    /* "and more": trailing separator dots that fade out */
    li:last-child::after {
        content: '\a0•';
        /* Room for the two fainter copies drawn by text-shadow */
        padding-right: 1.5em;
        text-shadow:
            0.75em 0 color-mix(in srgb, var(--fg) 50%, transparent),
            1.5em 0 color-mix(in srgb, var(--fg) 20%, transparent);
    }
}
.content h2 {
    margin-top: 0.5em;
}
.entries {
    /* Don't collapse the last .entry's margin into the next <h2>'s */
    display: flow-root;
}
.entry {
    padding-left: var(--indent, 0px);
    border-bottom: 1px dashed var(--icons);
    break-inside: avoid;
    &.current {
        @media not print {
            background-color: var(--quote-bg);
            padding-top: 1em;
            padding-right: 1em;
            /* The logo gutter already has room on the left */
            padding-left: max(var(--indent, 0px), 1em);
        }
    }
    &:not(:first-of-type) {
        /* Match the 1em margin of the font-size: smaller <p> above */
        padding-top: calc(1em / 1.2);
    }
    &:last-child {
        margin-bottom: 1em;
        @media only print {
            margin-bottom: 0;
        }
    }
    p {
        margin-top: 0;
        font-size: smaller;
    }
    .entry-head p {
        font-size: inherit;
        text-align: left;
        margin-bottom: 0.5em;
    }
    .entry-head:last-child p {
        /* Match the 1em margin of the font-size: smaller description <p>s */
        margin-bottom: calc(1em / 1.2);
    }
    /* Author lists look bad justified */
    .pubs & p {
        text-align: left;
    }
    /* Short separator between multiple roles at the same place */
    .entry-head ~ .entry-head::before {
        content: '';
        display: block;
        width: 1.25in;
        border-top: 2px dotted var(--icons);
        margin: 0 auto 0.5em auto;
    }
}
.entries:has(.logo) {
    --pad: 20px;
    /* As tall as the company + title lines (2 × mdbook's 1.45em <p>
       line-height), on screen and in print */
    --logo-h: 2.9em;
    --logo-w: calc(var(--logo-h) * 4 / 3);
    /* Inset everything by 1em to match the padding of .current */
    --indent: calc(1em + var(--logo-w) + var(--pad));
    /* On phones, only the header goes beside the logo */
    @media (width < 540px) {
        --indent: 0px;
        .logo {
            margin-left: 0;
            margin-right: var(--pad);
        }
        /* Wrap long titles beside the logo, not under it */
        .logo + .entry-head {
            display: flow-root;
        }
    }
}
.logo {
    /* Hang the logo in the left gutter */
    float: left;
    width: var(--logo-w);
    height: var(--logo-h);
    margin-left: calc(-1 * (var(--logo-w) + var(--pad)));
    mask: center/contain no-repeat luminance;
    background: currentColor;
    /* The masks are luminance-based, so light themes need inverted images */
    &.shop {
        mask-image: url(./resume/shop.svg);
        html:is(.light, .rust) & { mask-image: url(./resume/shop-light.svg); }
    }
    &.tahoma {
        mask-image: url(./resume/tahoma.png);
        html:is(.light, .rust) & { mask-image: url(./resume/tahoma-light.png); }
    }
    &.uw {
        mask-image: url(./resume/uw.png);
        html:is(.light, .rust) & { mask-image: url(./resume/uw-light.png); }
    }
    &.msft {
        mask-image: url(./resume/msft.svg);
        html:is(.light, .rust) & { mask-image: url(./resume/msft-light.svg); }
    }
    &.maluuba {
        mask-image: url(./resume/maluuba.png);
        html:is(.light, .rust) & { mask-image: url(./resume/maluuba-light.png); }
    }
    &.uofc {
        mask-image: url(./resume/uofc.webp);
        html:is(.light, .rust) & { mask-image: url(./resume/uofc-light.webp); }
    }
}
</style>

<div id="bio">
<div id="contact">

*fa-solid fa-envelope* <tavianator@tavianator.com>
*fa-solid fa-link* [tavianator.com](https://tavianator.com)
*fa-brands fa-linkedin* [linkedin.com/in/tavianator](https://www.linkedin.com/in/tavianator)
*fa-brands fa-github* [github.com/tavianator](https://github.com/tavianator/)
*fa-solid fa-earth-americas* Kitchener&ndash;Waterloo
*fa-solid fa-graduation-cap* BMath CS, UWaterloo

</div>

# Tavian Barnes

<div id="skills">

- AI Agents
- Machine Learning
- Cloud Infrastructure
- Performance Optimization
- Operating Systems
- Compilers
- Concurrency

<!-- -->

- C
- C++
- Rust
- Python
- Ruby
- Bash
- TypeScript
- Java
- C&sharp;
- Assembly

</div>

</div>

## Experience

<div class="entries">
<div class="entry current">

<div class="logo shop"></div>

<div class="entry-head">

**[Shopify](https://www.shopify.com/)**  
Staff Engineer *(2025&ndash;Present)*

</div>

Core contributor to Shopify's AI agent platform that powers [Sidekick](https://www.shopify.com/ca/magic) (Shopify's AI assistant for merchants) and other agentic experiences at Shopify.
I'm focused on improving the performance, quality, and capabilities of the platform, working at every layer from the language runtime itself to the web server, load balancer, and fine-tuned models, as well as collaborating directly with major LLM vendors.

</div>
<div class="entry current">

<div class="logo tahoma"></div>

<div class="entry-head">

**[Tahoma AI](https://www.tahoma.io/)**  
Strategic Advisor *(2026&ndash;Present)*

</div>

Advising Tahoma AI on how to adopt, adapt, and apply frontier AI research into a system that streamlines revenue cycle management.

</div>
<div class="entry">

<div class="logo uw"></div>

<div class="entry-head">

**[University of Waterloo](https://uwaterloo.ca/)**  
Sessional Lecturer *(2024)*

</div>

Taught a section of [CS 350 - Operating Systems](https://student.cs.uwaterloo.ca/~cs350/F24/), a required third-year Computer Science course, for the Fall 2024 term.
Devised lecture materials, assignments, and examinations in collaboration with the instructional team.

<div class="entry-head">

Graduate Researcher *(2020&ndash;2025)*

</div>

Conducted research in the [Reliable Computer Systems](https://rcs.uwaterloo.ca/) lab, contributing to the Aurora Single Level Store (SOSP '21) and AutoCPA, a system for continuous profiling, analysis, and optimization.

</div>
<div class="entry">

<div class="logo msft"></div>

<div class="entry-head">

**[Microsoft Research](https://www.microsoft.com/en-us/research/lab/microsoft-research-montreal/)**  
Senior Software Development Engineer *(2017&ndash;2019)*

</div>

Developed tools and infrastructure for our lab's research projects, and helped integrate our research into products.
Built the initial prototype of [SmartFind](https://techcommunity.microsoft.com/blog/microsoft365insiderblog/microsoft-search-search-your-document-like-you-search-the-web/4210662), which uses deep learning to improve the recall and question answering capabilities of the Microsoft Word search box.
Contributed to the [Hybrid Reward Architecture](https://www.microsoft.com/en-us/research/project/hybrid-reward-architecture/) paper&mdash;the first AI technique to beat the Atari 2600 game *Ms. Pac-Man*, and [TextWorld](https://www.microsoft.com/en-us/research/project/textworld/)&mdash;an RL environment for text-based games.

</div>
<div class="entry">

<div class="logo maluuba"></div>

<div class="entry-head">

**[Maluuba](https://en.wikipedia.org/wiki/Maluuba)**  
Senior Software Engineering Developer *(2013&ndash;2017)*

</div>

Led the development of our virtual personal assistant framework, using state-of-the-art natural language processing techniques.
This product was deployed to millions of customers through partnerships with leading smartphone and smart TV makers.
In 2017, Maluuba was acquired by Microsoft, and became a new Microsoft Research lab specializing in deep learning, language understanding, dialogue systems, and reinforcement learning.

<div class="entry-head">

Senior Android Developer *(2012&ndash;2013)*

</div>

</div>
<div class="entry">

<div class="logo uofc"></div>

<div class="entry-head">

**[University of Calgary](https://ucalgary.ca/)**  
Web Developer *(2008&ndash;2011)*

</div>
</div>
</div>

## Education

<div class="entries">
<div class="entry">

<div class="logo uw"></div>

<div class="entry-head">

**[University of Waterloo](https://uwaterloo.ca/)**  
BMath, Computer Science *(2009&ndash;2014)*  
<small>Combinatorics & Optimization Minor</small>

</div>
</div>
</div>

## Publications

<div class="entries pubs">
<div class="entry">

[**The Aurora Single Level Store Operating System**](https://dl.acm.org/doi/10.1145/3477132.3483563)  
Emil Tsalapatis, Ryan Hancock, **Tavian Barnes**, Ali José Mashtizadeh  
*[SOSP 2021](https://sosp2021.mpi-sws.org/)*

</div>
<div class="entry">

[**TextWorld: A Learning Environment for Text-based Games**](https://arxiv.org/abs/1806.11532)  
Marc-Alexandre Côté, Ákos Kádár, Xingdi Yuan, Ben Kybartas, **Tavian Barnes**, Emery Fine, Jasmine Moore, Ruo Yu Tao, Matthew Hausknecht, Layla El Asri, Mahmoud Adada, Wendy Tay, Adam Trischler  
*[CGW@IJCAI 2018](https://dblp.org/db/conf/ijcai/cgw2018.html)*

</div>
<div class="entry">

[**Hybrid Reward Architecture for Reinforcement Learning**](https://dl.acm.org/doi/10.5555/3295222.3295291)  
Harm van Seijen, Mehdi Fatemi, Joshua Romoff, Romain Laroche, **Tavian Barnes**, Jeffrey Tsang  
*[NeurIPS 2017](https://neurips.cc/Conferences/2017)*

</div>
</div>

## Patents

<div class="entries pubs">
<div class="entry">

[**Method and system for classifying queries**](https://patents.google.com/patent/US10467259B2/) (US10467259B2)  
Kaheer Suleman, Jing He, **Tavian Barnes**  
*2015*

</div>
</div>
