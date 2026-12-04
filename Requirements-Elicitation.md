# Requirements Elicitation

The requirements were elicited before Milestone 1 with three techniques, each tracked as a GitHub issue: interviews, a questionnaire, and an analysis of existing craft resources. This page keeps the plans and the findings in the wiki, copied from the issues. How the findings shaped the requirements is in the SRS (section 6, traceability) and in the final report.

## Project proposal (issue [#7](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/7))

As stated in the README at Milestone 1:

**Project: Interactive World Map of Indigenous Handmade Crafts.** An interactive web-based world map that pinpoints handmade/indigenous craft items by geographic origin. Clicking a pin shows what the craft is, how it's made, the materials used, the culture/community behind it, and its current status (thriving, endangered, or extinct).

**Problem it addresses:** existing resources on indigenous crafts are scattered across academic papers, museum archives, and isolated blog posts. This project provides a single, visual, explorable, geography-anchored resource for discovering crafts contextually.

**Target users:** students, educators, cultural researchers, museum/heritage organizations, and casual learners interested in world cultures.

The living or endangered status was first recorded as Won't (SRS v1.0, FR-30) and was then built after the MVP as the practice status of each craft, with a source that users can report (SRS v2.0, FR-30).

## Stakeholder interviews (issue [#4](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/4))

Opened 2026-09-28, closed 2026-10-01.

### Plan

Conduct structured interviews with 2-3 representative end users to validate assumptions about desired features, content depth, and trust/accuracy expectations for the Interactive World Map of Indigenous Handmade Crafts.

Interview script:

**Opening / context-setting**
1. Have you ever looked up information about traditional or indigenous crafts before? Where did you look?
2. What frustrated you about existing resources (if any)?

**Feature-oriented questions**
3. If you found a website that mapped handmade crafts by location, what would you expect to see when you click on a location?
4. Would you want to filter or search crafts (e.g., by material, region, or type of craft)? Which filters matter most to you?
5. Would images, videos, or audio (e.g., the artisan speaking, or the craft-making process) make this more useful/engaging to you?
6. How important is it to know whether a craft is still practiced today vs. historical/extinct?
7. Would you want to compare two crafts side by side (e.g., similar techniques from different regions)?

**Trust / accuracy questions**
8. How would you want to know that the information about a craft is accurate and respectful to the culture it comes from?
9. Would you want a way to learn more (external links/sources) beyond the short description?

**Closing**
10. Is there anything you'd expect from a project like this that we haven't discussed?

### Findings

Instead of a strict Q&A format, I talked this idea through informally with a few friends, family members, and university colleagues, and here's the general picture of what came out of those conversations.

Most people, especially the younger friends and university colleagues, admitted they'd never really gone looking for information on indigenous crafts before; if they knew anything, it was from a random Instagram post or a documentary they stumbled on, not from actively searching. The older family members had more direct exposure: one relative brought up Kütahya Çinisi almost immediately, having seen it sold at bazaars for years, and felt that younger people simply don't encounter these crafts anymore unless someone points them out.

When I described the map concept, the reaction split a bit by age. The younger group wanted something fast and visual: a photo and a one-line "why this is special" summary the moment they click a pin, plus the ability to filter by material or region so they could compare things like ceramics across countries. They specifically liked the idea of a short video of an artisan at work, saying that watching someone hand-paint a tile like Kütahya Çinisi would hook them far more than reading a paragraph about it.

The family members and older colleagues cared less about filtering and more about depth: they wanted the actual history and cultural context, not just a picture, and said they'd rather browse region by region like flipping through an atlas than use a search bar. Audio of an artisan explaining their own craft in their own words came up more than once as something that would "give it life" rather than feeling like a museum label.

Almost everyone, regardless of age, cared whether a craft was still alive today versus just historical; a couple of people framed it as wanting to know what's "worth supporting now" before it disappears. A side-by-side comparison feature (e.g., Kütahya Çinisi next to İznik tilework) got a positive but lukewarm response, more of a "nice to have" than something anyone asked for unprompted.

On trust, the consistent theme was sourcing: people said they'd only believe the content if it pointed to a museum, UNESCO, or someone connected to the actual culture, not just a blog post. A few also said they'd want a "learn more" link so they could dig deeper if something caught their interest. Nobody raised anything we hadn't already covered when asked what else they'd expect, aside from a general wish that the project "not feel like a tourist brochure."

## User questionnaire (issue [#5](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/5))

Opened 2026-09-28, closed 2026-10-01.

### Plan

Distribute a questionnaire to a broader sample of potential users to understand feature priorities and general interest for the Interactive World Map of Indigenous Handmade Crafts.

Questionnaire items:

- On a scale of 1-5, how interesting would an interactive craft map be to you?
- Which of these features matter most to you? (Rank: search/filter, images, video, audio, comparison tool, "endangered craft" indicator, artisan stories)
- What device would you most likely use this on? (Desktop / Mobile / Tablet)
- What would make you *not* want to use this website?
- Open-ended: Describe your ideal way of exploring world cultures online.

### Findings

I shared a short questionnaire with roughly five people from my friend group, university cohort, and family, and summarized the results below rather than listing them answer-by-answer.

Overall interest came back fairly strong, averaging about 4.2 out of 5, with only one person rating it a 3; that person said they're just not someone who browses cultural content online much in general, not that the idea itself was weak. When asked to rank features, images came out clearly on top, followed by search/filter and an "endangered craft" indicator; video, artisan stories, a comparison tool, and audio trailed behind in that order, which suggests people want to see and quickly judge relevance before they're willing to invest in richer media.

Most respondents said they'd use this on mobile rather than desktop, which lines up with the images-first preference. When asked what would turn them off, the recurring complaints were a cluttered interface and descriptions that feel generic or templated rather than specific and accurate; nobody wants to read ten pins that all sound the same.

The open-ended answers were the most telling part: several people said their first instinct would be to search for a craft they already recognize to see if the description "feels right" before trusting the rest of the site. More than one person named Kütahya Çinisi as the example they'd personally check first, which tracks with what came up in the interview conversations too.

## Document analysis of existing craft resources (issue [#6](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/issues/6))

Opened 2026-09-28, closed 2026-10-01.

### Plan

Analyze existing craft/heritage documentation sources to understand what data fields and content structures already exist, and identify the gaps this project can fill.

Checklist:

- What data fields does UNESCO's Intangible Cultural Heritage list use? (Can inform the project's own data schema)
- What do museum digital archives (e.g., Smithsonian, V&A) include per artifact entry?
- What gaps exist that this project can fill (e.g., lack of interactivity, lack of geographic framing)?

### Findings

I reviewed UNESCO's Intangible Cultural Heritage list and the V&A's online collection to see how existing institutions structure this kind of data, and to figure out what a craft entry in this project should actually contain.

UNESCO ICH list structure: each element has a name and a reference number, the country (or countries, for shared elements), which list it's on (Urgent Safeguarding, Representative, or Good Safeguarding Practices), the year it was inscribed, and a domain, one of five: oral traditions, performing arts, social practices/rituals, traditional craftsmanship, or knowledge/practices concerning nature. Entries are also tagged with searchable keywords (e.g. "apprenticeship," "traditional skills"), an ecosystem type (urban, mountains, forests, etc.), and in some cases linked UN Sustainable Development Goals. Notably, UNESCO explicitly documents threats to the practice, things like "diminishing youth interest" or "rural-urban migration," alongside supporting nomination files, photos, and videos.

V&A collection structure: object entries are organized around object type/name, a title, a date or date range, place of origin, maker/artist, materials and techniques, a museum accession number, a credit line, a free-text description, images, and current display status (on display, in storage, on loan, etc.).

Gaps I see relative to our project: neither source is built for geographic, map-based exploration; UNESCO organizes by domain and country name, not by coordinates you can click, and the V&A's "place of origin" is just a text field, not a navigable location. Neither links related crafts across cultures for comparison. UNESCO captures that a craft is endangered but not in a way that's visually immediate; the V&A doesn't track endangerment status at all, since it's cataloging historical objects, not living practices. And both are fairly text-heavy: multimedia (especially the artisan-in-process video people in our interviews specifically asked for) isn't a structural part of either.

Claude,ChatGPT and Gemini(Notebook LLM) used for finding resources and research answers. All AI based answers validate by using another AI tool. In that way cross validation mechanism used for AI responses. Efforts were made to obtain the answers in the most accurate and best possible way.
