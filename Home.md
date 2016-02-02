# Running ...
     $ git clone git@github.com:womak24/womak24.github.io.git
     $ cd womak24.github.io
     $ jekyll build
     $ jekyll serve

# Installationsanleitungen und Links
* jekyll + bootstrap - [http://kvurd.com/blog/my-jekyll-blog-setup-bootstrap-sass-pygments/](http://kvurd.com/blog/my-jekyll-blog-setup-bootstrap-sass-pygments/)
* bootstrap + bootswatch - [http://stackoverflow.com/questions/13581620/bootstrap-theme-variables-less-bootswatch](http://stackoverflow.com/questions/13581620/bootstrap-theme-variables-less-bootswatch)

# PHP Anleitung

Das Kontakt Formular sollte auf jedem Server laufen, der PHP unterstützt.
Folgende Einstellungen können in Zeile 115 geändert werden:

     $from = 'kontakt@Womak24.de'; 
     $to = 'hackberd@gmail.com'; 
 
Um es auch offline ansehen zu können verwendest du am besten XAMPP und änderst den Ordner aus dem Apache served auf den _site Ordner.
Dazu änderst du "DocumentRoot" in httpd.conf auf "derWegHierhin/womak/womak24.github.io/_site" (Über Configure in XAMPP)

# Hilfreiche Links
* [http://glyphsearch.com/](http://glyphsearch.com/)
* [Breakpoints](https://responsivedesign.is/articles/why-you-dont-need-device-specific-breakpoints)
* [Media query breakpoints](https://responsivedesign.is/develop/browser-feature-support/media-queries-for-common-device-breakpoints)
* [H1](http://webdesign.tutsplus.com/articles/the-truth-about-multiple-h1-tags-in-the-html5-era--webdesign-16824)
* [Position Menu on Phones](http://www.lukew.com/ff/entry.asp?1927)
* [Bootstrap Cheat Sheet](http://www.cheatography.com/masonjo/cheat-sheets/bootstrap/)