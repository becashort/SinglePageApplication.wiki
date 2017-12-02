## Rebecca Short's E-Portfolio

This project demonstrates a single page application using Node/Express. The index/homepage allows you pull in data using JQUERY AJAX. I have set it up to have multiple HTTP API get requests which locates files and other resources and displays them between div tags on the page. 



This allows a steady flow of information being passed to the user without time delays etc. On first arrival on the site, a JavaScript alert box displays some text. 


[[https://i.imgur.com/inRSKlC.png]]


The navigation bar uses AJAX to pull in three other html files between the div tags - past work, grades and interests. 


[[https://i.imgur.com/gBL2ZDk.png]]


The '_Basic Profile_' and '_Personal Details_' allow details to be shown via JQUERY toggle().


[[https://i.imgur.com/p7u5mIL.png]]

[[https://i.imgur.com/3JFAZeo.png]]

The information displayed at the bottom is done so through JavaScript. 

[[https://i.imgur.com/vzMd5H1.png]]

all route points that are set up are as follows:

app.get('/'
***

app.get('/home' - redirect to '/'
***

app.get('/grades'
***

app.get('/interests'
***

app.get('/pastWork'
***

app.get('/hello/_:name_'
***

app.get('/enter'
***


