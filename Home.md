# Documentació

## Contextualització

**Llenguatges de marcat**

Markdown és una sintaxi de formatejat
És també una eina de conversió de text-a-HTML
És fàcil de llegir per persones i per màquines
Els fitxers de text pla simples es converteixen en fitxers HTML
Official website: http://daringfireball.net/projects/markdown/

reStructuredText (Sphinx)
Markdown (Doxygen, MkDocs, Rust Standard Library)

**Host documentation**
Readthedocs també accepta Markdown

**StackEdit**

**Més simple: Començar per aquí:**
http://www.mkdocs.org/

##Comparació llenguatges de marcatge

##Generar documentació des del codi font

http://blog.liveedu.tv/code-documentation-tools/
https://www.phpdoc.org/
http://www.stack.nl/~dimitri/doxygen/
http://phpdox.de/


##Mkdocs
Mkdocs és un generador de pàgines estàtiques enfocades a la construcció de la documentació d'un projecte. És una forma ràpida, fàcil i al mateix temps atractiva de generar la documentació.

MkDocs is a static site generator that builds modern webpages based on your Markdown documents and configures with a simple YAML file.

Crear projecte:
`mkdocs new my-project`
`cd my-project`

Vista prèvia de la documentació. MDocs disposa d'un mini servidor web:
`mkdocs serve`

La pàgina web s'actualiza automàticament si es fa qualsevol canvi en els fitxers

Construir la pàgina de documentació
`mkdocs build`

New terminal tab
Ctrl + shift + Tcd 

Gedit index.md

Configurar els idiomes

!!! Nota
    això és una nota

Qui ho fa servir?
openstack
saltstack
ansible (demostració ideal)



##Instal·lació

**Ubuntu**
Actualitzar
`sudo apt-get update`

Solucionar l'error *unable to lock the administration directory (/var/lib/dpkg/) is another process using it*
`sudo lsof /var/lib/dpkg/lock`

Instal·lar 
`sudo apt-get install mkdocs`
`mkdocs --version`

## Host the files to GitHub (GitHub pages)




MkDocs makes it so easy, you don't even need to know how it works
But in case you are curious, it works like this:

- if you create a branch called gh-pages in your repository
- and if you put some static HTML files into that branch
- then GitHub will see that and create an URL like this:
http://username.github.io/repo-name


El procés és:
  new        Create a new MkDocs project
  build      Build the MkDocs documentation
  serve      Run the built-in development server
  gh-deploy  Deploy your documentation to GitHub Pages
In that order! Well, you need to flesh a configuration file out after new, and gh-deploy works only if you are hosting your page as a GitHub project page ;-)

Crear la documentació i pujar-la al GitHub
`mkdocs gh-deploy`

```
INFO - Building documentation to directory: /home/robert/my-project/site
INFO - Copying '/home/robert/my-project/site' to 'gh-pages' branch and pushing to GitHub
INFO - Your documentation should be available shortly
```

Crear desde GitHub un repositori nou anomentat *documentacioUPC*
https://github.com/rmoix/documentacioUPC

No crear fitxer de readme

Crear clau SSH

Provar SSH
ssh -T git@github.com




**Configussrar el repositori remot**
HTTP: `git remote add remote https://github.com/rmoix/documentacioUPC.git`

SSH: `git remote add origin git@github.com:rmoix/documentacioUPC`

**Mostrar els repositoris remots**
`git remote -v`

**Pujar fitxers**
HTTP: git push remote master (demana usr i psw)
SSH; `git push -u origin master`


mkdocs gh-deploy

Crea la branca gh-branch i copia
Però no la puja a Github malgrat que no dóna msg error

git add .
git commit

Em poso a la branca gh-pages
git checkout gh-pages

Veure les branques que hi ha:
git branch

git push remote gh-pages

Ara si que l'ha pujat i el github ho ha detectat i l'ha publicat al github pages automàticament





## Make 








documentation from code

4/12/2017 Eduardo Nuñez em respon:

> Hola Robert,

> Està prevista una modificació RLT que donarà extensió a  la teva vinculació amb la UPC. Es més aquesta et reconeixerà com a TIC n.1 . És una bona notícia.
Per tant, jo esperaria a la resolució del conclicte col·lectiu. Pensa que si inicies un procediment de demanda individual, la seva tramitació quedarà, igualment, aturat fins que el conflicte col·lectiu es resolgui.





##Fonts:
[Cómo crear documentación con Sphinx y Read the Docs](https://github.com/AeroPython/PyFME/wiki/C%C3%B3mo-crear-documentaci%C3%B3n-con-Sphinx-y-Read-the-Docs)

[Youtube - Sphinx Read the Docs](https://www.youtube.com/watch?feature=player_embedded&v=oJsUvBQyHBs)

[Read the docs](http://docs.readthedocs.io/en/latest/getting_started.html)

[Markdown vs reStructuredText](http://ericholscher.com/blog/2016/mar/15/dont-use-markdown-for-technical-docs/)

[Sphinx isn’t just for Python](http://ericholscher.com/blog/2014/feb/11/sphinx-isnt-just-for-python/)

[reStructuredText vs Markdown for documentation (contextualització)](http://zverovich.net/2016/06/16/rst-vs-markdown.html)

[Comparació exhaustiva Markdown](https://gist.github.com/dupuy/1855764)

[editor GitHub flavoured markdown online](https://jbt.github.io/markdown-editor)

[Perquè cal documentar](http://www.writethedocs.org/guide/writing/beginners-guide-to-docs/)

https://mbrochh.github.io/mkdocs-introduction/#/5/1

https://vinta.ws/code/using-mkdocs-to-deploy-your-markdown-documents-on-github-pages.html

https://edgarroman.github.io/techtalk-mkdocs/

[Opcions de configuració de MKDocs](https://github.com/squidfunk/mkdocs-material/blob/master/docs/getting-started.md)

[Material for markdown](https://squidfunk.github.io/mkdocs-material/extensions/admonition/)

[Guia GitHub-flavoured Markdown](https://guides.github.com/features/mastering-markdown/)













