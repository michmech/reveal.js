340088-1 VO Sprachtechnologien, Informations- und Interfacedesign  
Interface design lecture 1
# User interfaces and software localisation

---
## We are here

<div style="font-size: 90%">

0. Introductory lecture <!--{.element class="grey"}-->

Foundational technologies

1. (LT1) How computers represent characters: ASCII, Unicode and everything in between <!--{.element class="grey"}-->
2. (LT2) Working with text: going above the level of character encoding <!--{.element class="grey"}-->
3. (LT2A) From spellcheckers to AI writing assistants <!--{.element class="grey"}-->
4. (IM1) Formats for structuring text: from plain text to XML <!--{.element class="grey"}-->
5. (IM2) Managing data: XML, JSON, YAML, databases and knowledge graphs <!--{.element class="grey"}-->

A dive into NLP and AI

6. (LT3) Introduction to Natural Language Processing (NLP): tagging, parsing and more <!--{.element class="grey"}-->
7. (LT4) Introduction to language modelling: n-grams, neural networks, embeddings <!--{.element class="grey"}-->
8. (LT5) Large Language Models (LLMs) <!--{.element class="grey"}-->

Multilingual software

9. <span class="hilite">**(UI1) User interfaces and software localisation**</span>
10. (UI2) The multilingual Internet

Finishing up

11. Revision of lectures 1 – 5: Foundational technologies
12. Revision of lectures 6 – 8: NLP and AI

</div>

---
## Agenda for today

- Understanding user interfaces
  - Principles of user interface design
  - Responsive design
  - User Experience (UX)
  - Accessibility
- Software localisation
  - Globalisation, internationalisation, localisation 
  - The concept of ‘locale’.
  - The challenges of translating on-screen text

---
## A short history of user interfaces
1. Command-line interfaces
2. Graphical user interfaces (GUI)
    - mouse, point-and-click
    - touch, gestures
3. Chat interfaces

---
## Metaphors and skeumorphism in user interface design
- **Skeumorphism**: making UI items look and behave like real-world physical objects
  - buttons
  - tabs
  - scoll bars

---
## Trends in UI design
- Away from skeumorphism
  - But is that always a good thing?
- Flat Design, Material Design, ...

---
## Agenda for today

- <span class="grey">Understanding user interfaces</span>
  - Principles of user interface design <!--{.element class="grey"}-->
  - Responsive design
  - User Experience (UX)
  - Accessibility
- Software localisation
  - Globalisation, internationalisation, localisation 
  - The concept of ‘locale’.
  - The challenges of translating on-screen text

---
## Responsive design
One UI for different screen sizes

![](logainm1.png) <!--{.element class="framed" style="height: 55vh"}-->

---
## Responsive design
One UI for different screen sizes

![](logainm2.png) <!--{.element class="framed" style="height: 55vh"}-->

---
## Agenda for today

- <span class="grey">Understanding user interfaces</span>
  - Principles of user interface design <!--{.element class="grey"}-->
  - Responsive design <!--{.element class="grey"}-->
  - User Experience (UX)
  - Accessibility
- Software localisation
  - Globalisation, internationalisation, localisation 
  - The concept of ‘locale’.
  - The challenges of translating on-screen text

---
## User Experience (UX)

<div class="column">

- Graphics design and interaction design for usability, ergonomics, ease of use, user-friendliness...
  - *Dark patterns*
- Starts from a mental model of the users
  - what they want/need, what they know, how much time/attention they have...
  - *personas*: fictional characters representing typical users
  - *use-cases*: scenarios representing the users’ typical goals, needs and processes

</div>
<div class="column">

![](citeal.png) <!--{.element style="height: 55vh"}-->

</div>

---
## Agenda for today

- <span class="grey">Understanding user interfaces</span>
  - Principles of user interface design <!--{.element class="grey"}-->
  - Responsive design <!--{.element class="grey"}-->
  - User Experience (UX) <!--{.element class="grey"}-->
  - Accessibility
- Software localisation
  - Globalisation, internationalisation, localisation 
  - The concept of ‘locale’.
  - The challenges of translating on-screen text

---
## Accessibility
- For blind/partially sighted users
  - Screenreader instead of GUI
  - Font sizes, colours, light-dark contrast...
- For mobility-impaired users
  - What if you can't use a mouse?
- Often a legal requirement
- W3C Web Content Accessibility Guidelines (WCAG)
  - https://www.w3.org/WAI/standards-guidelines/wcag/

---
## Agenda for today

- <span class="grey">Understanding user interfaces</span>
  - Principles of user interface design <!--{.element class="grey"}-->
  - Responsive design <!--{.element class="grey"}-->
  - User Experience (UX) <!--{.element class="grey"}-->
  - Accessibility <!--{.element class="grey"}-->
- Software localisation
  - Globalisation, internationalisation, localisation 
  - The concept of ‘locale’.
  - The challenges of translating on-screen text

---
## Side quest: interfaces for humans, interfaces for machines
- Interfaces for humans
  - UI, GUI...
- Interfaces for machines
  - API (Application Programming Interface)
  - MCP (Model Context Protocol)

---
## Agenda for today

- <span class="grey">Understanding user interfaces</span>
  - Principles of user interface design <!--{.element class="grey"}-->
  - Responsive design <!--{.element class="grey"}-->
  - User Experience (UX) <!--{.element class="grey"}-->
  - Accessibility <!--{.element class="grey"}-->
- Software localisation
  - Globalisation, internationalisation, localisation 
  - The concept of ‘locale’.
  - The challenges of translating on-screen text

---
## Software that travels
- **Software globalisation/internationalisation**
  - Preparing the software to handle content in multiple languages/local conventions
  - Date and time formats, units of measurement, currency symbols, character encoding, spellchecking language, placenames on maps, alphabetical sorting...
- **Software localisation/translation**
  - Translating the user interface into another language
  - May include locale-specific non-text items, eg. icon graphics

---
## "GILT"
- Globalisation (G11N)
  - Strategy for "going global", deciding which local markets to go into, legal compliance...
- Internationalisation (I18N)
  - Engineering a product so it can be locale-adapted without rewriting code
- Localisation (L10N)
  - Adapting a product to one specific locale
- Translation (T9N)
  - On-screen text from one language to another

---
## Internationalisation features in Microsoft Windows

![](windows.png) <!--{.element style="height: 75vh"}-->

---
## Internationalisation features in Ubuntu Linux

![](ubuntu.png) <!--{.element style="height: 75vh"}-->

---
## Internationalisation features in Libre Office

![](libre.png) <!--{.element style="height: 75vh"}-->

---
## Changing your UI language
- The "traditional" approach:
  - The localised software (eg. German version of Microsoft Word) is a separate product
- The "modern" approach:
  - Language switching is a feature of the (one, internationalised) product
  - May require downloading a "language pack" from the Internet
- The "invisible" approach:
  - App follows the language setting of the operating system
  - In practice, this results in a mix of languages on your screen

---
## Agenda for today

- <span class="grey">Understanding user interfaces</span>
  - Principles of user interface design <!--{.element class="grey"}-->
  - Responsive design <!--{.element class="grey"}-->
  - User Experience (UX) <!--{.element class="grey"}-->
  - Accessibility <!--{.element class="grey"}-->
- <span class="grey">Software localisation</span>
  - Globalisation, internationalisation, localisation <!--{.element class="grey"}-->
  - The concept of ‘locale’.
  - The challenges of translating on-screen text

---
## Locale
- Combination of language + country. Examples:
  - German (Austria)
  - German (Germany)
  - German (Switzerland)
  - English (United States)
  - English (Ireland)
  - Portuguese (Brasil)
  - Portuguese (Portugal)
- Sometimes the country name is (kind of) redundant
  - Czech (Czech Republic)
  - Irish (Ireland)

---
## IETF locale identifiers
- Composed from:
  - ISO 639 language code (lowercase)
  - ISO 3166 country code (uppercase)
- Examples:
  - `de-AT` German (Austria)
  - `de-DE` German (Germany)
  - `de-CH` German (Switzerland)
  - `en-US` English (United States)
  - `en-IE` English (Ireland)
  - `pt-BR` Portuguese (Brasil)
  - `pt-PT` Portuguese (Portugal)
  - `cs-CZ` Czech (Czech Republic)
  - `ga-IE` Irish (Ireland)

---
## Unicode CLDR (Common Locale Data Repository)
- Open source, machine-readable database of conventions/settings for various locales.
  - Date and time formats, units of measurement, currency symbols, alphabetical sorting...
- https://cldr.unicode.org/

---
## Agenda for today

- <span class="grey">Understanding user interfaces</span>
  - Principles of user interface design <!--{.element class="grey"}-->
  - Responsive design <!--{.element class="grey"}-->
  - User Experience (UX) <!--{.element class="grey"}-->
  - Accessibility <!--{.element class="grey"}-->
- <span class="grey">Software localisation</span>
  - Globalisation, internationalisation, localisation <!--{.element class="grey"}-->
  - The concept of ‘locale’. <!--{.element class="grey"}-->
  - The challenges of translating on-screen text

---
## Truncation and misalignment due to text length

![](12-01.gif) <!--{.element style="height: 65vh"}-->

---
## Text concatenation

<div class="column">

```
You have deleted 2 files.
You have deleted 6 files.
You have deleted 7 files.
```

```
You have deleted ___ files.
```

</div>
<div class="column">

- Czech:
  - 2, 3, 4 **soubory**
  - 5, 6... **souborů**
- Irish:
  - 2, 3, 4, 5, 6 **chomhad**
  - 7, 8, 9, 10 **gcomhad**

</div>

---
## Translating yes/no dialog boxes

![](12-03.gif) <!--{.element style="height: 35vh"}-->

---
## Agenda for today

- <span class="grey">Understanding user interfaces</span>
  - Principles of user interface design <!--{.element class="grey"}-->
  - Responsive design <!--{.element class="grey"}-->
  - User Experience (UX) <!--{.element class="grey"}-->
  - Accessibility <!--{.element class="grey"}-->
- <span class="grey">Software localisation</span>
  - Globalisation, internationalisation, localisation <!--{.element class="grey"}-->
  - The concept of ‘locale’. <!--{.element class="grey"}-->
  - The challenges of translating on-screen text <!--{.element class="grey"}-->

---
## Recommended reading
- ‘User Interface Design: Der Leitfaden für ein modernes UI Design’  
  https://www.webdesign-journal.de/user-interface-design/
- ‘Accessibility on the web’  
  https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility

---
## Recommended reading
Chapters 11, 12 of ‘An Ríomhaire Ilteangach’ [The Multilingual Computer]  
http://arit.lexiconista.com/arit/

![book cover](../lt1/arit.webp)

---
## That’s it, see you ~~next week~~ in January!
