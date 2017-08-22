
# Heading 1
## Heading 2
### Heading 3

==========================================================================================================

# Create Images

Images are referenced by an absolute URL `https://raw.githubusercontent.com/wiki/...`

<p align="center">
<img width="10%" src="https://raw.githubusercontent.com/wiki/mmig/mmir/images/image006.png">
<br>Figure 4: Basic directory structure for a MMIR application
</p>

==========================================================================================================

# Within Site References

References to other sections are done by an absolute URL `https://github.com/mmig/mmir/wiki/...`

* With markdown syntax
   ```
see section [Application State Definitions](https://github.com/mmig/mmir/wiki/3.4-Application-State-Definitions)
````
   ...renders to:<br>
   see section [Application State Definitions](https://github.com/mmig/mmir/wiki/3.4-Application-State-Definitions)

* With HTML syntax
   ```
cf. section <a href="https://github.com/mmig/mmir/wiki/4.3-Building-MMIR-StarterKit">Building MMIR StarterKit</a>
````
   ...renders to:<br>
   cf. section <a href="https://github.com/mmig/mmir/wiki/4.3-Building-MMIR-StarterKit">Building MMIR StarterKit</a>



==========================================================================================================

# Tables

   |Description|Example
---|---|---
**[controller name]**|the controller’s class name|`CalendarExample`
**\controllers\[controller name].js**|File name for controller implementation|`calendarExample.js`
**\views\[controller name]\[view name].ehtml**|A view definition for the controller|`calendarExample\main.ehtml`
**\views\layouts\[controller name].ehtml**|Layout definition for the controller’s views|`calendarExample.ehtml`
<p align="center">
TABLE 4: Basic directory structure for a MMIR application
</p>

==========================================================================================================

# WARNING-BOX:

<img align="left" width="10%" src="https://raw.githubusercontent.com/wiki/mmig/mmir/images/icon-note.png" alt="attention">

> WARNINGTEXT Row 1
>
> WARNINGTEXT Row 2
>
> WARNINGTEXT Row 3

==========================================================================================================

# LIST - indented sentence and code (3 x " ")

- `configuration.json`: This is a well-formatted JSON file, which contains the main configuration of MMIR application. For example to specify the default language of your  application as German add the following line to configuration.json :

   ```
"language": "de"
```

   By convention, languages should be referred to by their 2-letter language code [ [3] ](#fn3), e.g. use `en` for English.


==========================================================================================================

# Checkmark Symbols (yes | no)

---
Symbol | Unicode
---|---
&#x2713; yes| `&#x2713;`
&#x2717; no | `&#x2717;`

==========================================================================================================

# Footnotes

Footnotes use a symbol (see table below) and a within-page-link:
by convention the link starts with `fn-...` followed by a descriptive name (should be unique across the site!);
individual words within the name are separated by `-`. The _back-links_ have the same name, with the
 `-backlink` post-pended: `fn-the-name` &#8594; `fn-the-name-backlink`.


1. This is a Footnote <a name="fn-footnote-test-backlink">[ [&#8727;]](#fn-footnote-test)</a>
including "backlinking" from the footnote.
   
   ```html
This is a Footnote <a name="fn-footnote-test-backlink">[ [&#8727;]](#fn-footnote-test)</a>
including "backlinking" from the footnote.
```

2. This is one <a name="fn-html-footnote-backlink" href="#fn-html-footnote">[&#8224;]</a> inside a html block.
   
   ```html
This is one <a name="fn-html-footnote-backlink" href="#fn-html-footnote">[&#8224;]</a> inside a html block.
```
3. And another one <a name="fn-another-footnote-test-backlink">[ [&#8734;]](#fn3)</a>.
   
   ```html
And another one <a name="fn-another-footnote-test-backlink">[ [&#8734;]](#fn3)</a>.
```


... and these are the actual footnotes, placed at the very bottom of the text/page:
```html
----
_<a name="fn-footnote-test" href="#fn-footnote-test-backlink">[&#8727;]</a> 
  The Apache Cordova project was started off with the donation of code from PhoneGap.
  Now PhoneGap is a distribution using the Open Source code base of Cordova._
 
_<a name="fn-html-footnote" href="#fn-html-footnote-backlink">[&#8224;]</a>
  Source: http://phonegap.com/about/feature/_

_<a name="fn-another-footnote-test" href="#fn-another-footnote-test-backlink">[&#8734;]</a>
  see ISO 639-1 specifiaction_
```
renders to:

----
_<a name="fn-footnote-test" href="#fn-footnote-test-backlink">[&#8727;]</a> 
  The Apache Cordova project was started off with the donation of code from PhoneGap.
  Now PhoneGap is a distribution using the Open Source code base of Cordova._
 
_<a name="fn-html-footnote" href="#fn-html-footnote-backlink">[&#8224;]</a>
  Source: http://phonegap.com/about/feature/_

_<a name="fn-another-footnote-test" href="#fn-another-footnote-test-backlink">[&#8734;]</a>
  see ISO 639-1 specifiaction_

## Symbols

Symbol (HTML) | Symbol (Unicode)
--- | ---
&lowast; `&lowast;` | &#8727; `&#8727;`
&dagger; `&dagger;` | &#8224; `&#8224;`
&Dagger; `&Dagger;` | &#8225; `&#8225;`
&infin; `&infin;` | &#8734; `&#8734;`
&otimes; `&otimes;` | &#8855; `&#8855;`
&perp; `&perp;` | &#8869; `&#8869;`
&yen; `&yen;` | &#165; `&#165;`
&Theta; `&Theta;` | &#920; `&#920;`
&loz; `&loz;` | &#9674; `&#9674;`
&spades; `&spades;` | &#9824; `&#9824;`
&clubs; `&clubs;` | &#9827; `&#9827;`
&hearts; `&hearts;` | &#9829; `&#9829;`
&diams; `&diams;` | &#9830; `&#9830;`




==========================================================================================================
==========================================================================================================

# Footnotes (OLD STYLE)

This is a Footnote [ [&#8727;] ](#fn1).

This is one <a href="#fn2">[&#8224;]</a> inside a html block.

And another one [ [&#8734;] ](#fn3).

---
Footnote | Description
---|---
<a name="fn1" href="#fn1">[&#8727;]</a> | The Apache Cordova project was started off with the donation of code from PhoneGap. Now PhoneGap is a distribution using the Open Source code base of Cordova.
<a name="fn2" href="#fn2">[&#8224;]</a> | Source: http://phonegap.com/about/feature/
<a name="fn3" href="#fn3">[&#8734;]</a> | see ISO 639-1 specifiaction
==========================================================================================================