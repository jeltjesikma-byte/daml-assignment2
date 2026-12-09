# daml-assignment2:

## Annotation of texts downloaded by web scraping

### Permission
The website used for this project is https://en.wikisource.org/wiki/. According to its robots.txt, ordinary article pages are allowed for general web crawlers (User-agent: *). The quotations are:

*User-agent:**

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
I scraped all individual text pages linked from the main page of ***A Child's Garden of Verses*** by ***Robert Louis Stevenson*** on English Wikisource. This includes all the poems in the collection as well as the six additional texts listed under *Envoys* at the end of the book.

The scraped texts still contain \n characters to indicate line breaks. These have intentionally been preserved because the line structure is an important characteristic of poetry and affects how the poems are read and interpreted. Therefore, the line breaks have not been removed during text cleaning.

### The annotation task
The annotation task is to identify the dominant value or belief expressed in each poem. Each poem receives exactly one of five labels: gratitude, obedience, freedom, curiosity or imagination.

This collection is interesting because the poems offer insight into the values and beliefs that were considered important in children's upbringing during the late nineteenth century. Annotating them makes it possible to explore which values are emphasised throughout the collection.

### The pilot
The pilot annotation was conducted on 20 poems with a classmate, to test the clarity and consistency of the guidelines. The agreement was 65%, with a Cohen's kappa of 0.544, indicating moderate agreement.

The main disagreements concerned the distinction between curiosity and imagination (three occurences where one labeled a poem as imagination, while the other labeled it as curiosity), as well as poems that could express multiple values. Based on these disagreements, the guidelines were refined by expanding the label definitions and clarifying their boundaries.

### The main round
The revised guidelines made the annotation process easier in some cases, as the intended label was immediately clear. For example,  ***Good and Bad Children*** was clearly about obedience, as it emphasises good behaviour, discipline and following expectations.

Good and Bad Children

"CHILDREN, you are very little, 

And your bones are very brittle; 

If you would grow great and stately, 

You must try to walk sedately.

---

You must still be bright and quiet, 

And content with simple diet; 

And remain, through all bewild'ring, 

Innocent and honest children.

---

Happy hearts and happy faces, 

Happy play in grassy places— 

That was how, in ancient ages, 

Children grew to kings and sages.

---

But the unkind and the unruly,

And the sort who eat unduly,

They must never hope for glory— 

Theirs is quite a different story!"

However, other poems remained difficult to classify, suggesting that the five categories might not cover all the themes in the collection. For example, ***Winter-Time*** was labelled as imagination because of its figurative language, such as describing the sun as a sleepy-head. However, the poem mainly describes everyday experiences during winter rather than expressing a clear underlying value. This suggests that additional categories might be needed to capture the full range of themes in the collection.

"LATE lies the wintry sun a-bed, 

A frosty, fiery sleepy-head; 

Blinks but an hour or two; and then, 

A blood-red orange, sets again.

---

Before the stars have left the skies, 

At morning in the dark I rise; 

And shivering in my nakedness, 

By the cold candle, bathe and dress.

---

Close by the jolly fire I sit 

To warm my frozen bones a bit; 

Or with a reindeer-sled, explore 

The colder countries round the door.

---

When to go out, my nurse doth wrap 

Me in my comforter and cap: 

The cold wind burns my face, and blows 

Its frosty pepper up my nose."

### Classmate information and AI use
The classmate that annotated my texts in pilot.csv (label_2) is Julia Top. 

ChatGPT (GPT-6) was used to generate a list of URLs from the poem titles I provided. Since the URLs followed a predictable structure based on each title, ChatGPT generated the links and formatted them as a Python list, including quotation marks and commas. It was also used to support the writing process by improving wording, checking grammar and spelling, and clarifying explanations. All scraping, data processing and annotation work was carried out by me.

