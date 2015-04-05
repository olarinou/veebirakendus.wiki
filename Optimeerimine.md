* Rakendatud Google PageSpeedis välja toodud leverage browser caching'ut, kuigi meie veebirakendus ei oma väga palju kraami, nii et selle headus pole tugevalt tunda, on ikkagi tore näha paremat skoori PageSpeedis :,) 
* Mitte rakendatud inline css'i, PageSpeed leiab, et meie eraldi olev stiilieeskiri on pudelikaelaks lehe kuvamise kiiruses, millisekundites kindlasti ongi, kuid enese tervise säilitamiseks stiili laiali pilduma iga lehe nurka ja äärde küll ei hakka, kaoks võimalus välimusele kooditervislikke muudatusi teha, hüvasti te millisekundid :( Mainimata et selline praktika kaotaks meile punkte

*******
**Optimeerimine enne muudatusi:**
***
Passed:
* Avoid landing page redirects
* Enable compression
* Minify CSS
* Minify HTML
* Minify JavaScript
* Optimize images
* Prioritize visible content
* Reduce server response time

Not passed:
* Eliminate render-blocking JavaScript and CSS in above-the-fold content
* Leverage browser caching

***
**Optimeerimine pärast muudatusi:**
***
Passed:
* Avoid landing page redirects
* Enable compression
* Leverage browser caching
* Minify CSS
* Minify HTML
* Minify JavaScript
* Optimize images
* Prioritize visible content
* Reduce server response time

Not passed:
* Eliminate render-blocking JavaScript and CSS in above-the-fold content
* Leverage browser caching