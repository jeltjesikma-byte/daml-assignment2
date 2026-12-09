# daml-assignment2:

## Annotation of texts downloaded by web scraping

### Permission
The website used for this project is https://en.wikisource.org/wiki/. According to its robots.txt, ordinary article pages are allowed for general web crawlers (User-agent: *). The quotations are:

*User-agent: "**

- *Disallow: /w/*
- *Disallow: /api/*
- *Disallow: /trap/*
- *Disallow: /wiki/Special:*

The pages scraped in this project use the /wiki/ path and do not fall under these disallowed paths.

Furthermore, Wikimedia's Terms of Use, Section 4 prohibit automated activities that are abusive or disruptive, or that place an undue burden on the website. The relevant statements are:

- *Engaging in automated uses of the Project Websites that are abusive or disruptive of the services...*
- *Disrupting the services by placing an undue burden on an API, Project Website or the networks or servers connected with a particular Project Website.*

Section 1 also acknowledges that Wikimedia provides infrastructure that allows users to programmatically interact with and reuse content through APIs.

Therefore, scraping the selected Wikisource pages is allowed, provided that requests are made responsibly and do not disrupt or overload the website.

### Scraping
I scraped all individual text pages linked from the main page of A Child's Garden of Verses by Robert Louis Stevenson on English Wikisource. This includes all the poems in the collection as well as the six additional texts listed under Envoys at the end of the book.

The scraped texts still contain \n characters to indicate line breaks. These have intentionally been preserved because the line structure is an important characteristic of poetry and affects how the poems are read and interpreted. Therefore, the line breaks have not been removed during text cleaning.

### The annotation task
All paintings displayed in the Gallery of Honour were included, except for *De Gouden Leeuw op het IJ voor Amsterdam* by Willem van de Velde (II), dating from 1686, because no digital image was available.

### The pilot
The records and images were collected from the Rijksmuseum's online collection catalogue. The paintings were identified through the 'On Display in Gallery of Honour' label on the collection pages.

### The main round
The downloaded images were resized because the original files were too large to work with efficiently.

### Classmate information and AI use
The classmate that annotated my texts is Julia Top.

