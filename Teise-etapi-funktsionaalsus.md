# Teine Etapp

* CDN failide test (1,4p) - blokeeri _maxcdn.bootstrapcdn.com_, kustuta vahemälu ning reloadi leht. Siis peaksid GET päringutega tulema _bootstrap.min.css_ ja _bootstrap.min.js_ _kondekas.herokuapp.com_ aadressilt.
* Automaatteavitus (1,4p) - Registreeri uus kasutaja. Oluline oleks, et registreeritav email oleks gmail.
* Faililaadimisevorm (1,4p)
* Agregeeritud andmete esitamine (1,4p) - [commit](https://github.com/sander96/kondekas/commit/4f10014563c28445e2243899a43caf46bb299717#diff-d6b43c47e510113670b63e8fe111005fR36)
* Mitmekeelne kasutajaliides (4,2p) - vaheta navigeerimis ribalt keelt ja kontrolli, et lehel olev tekst muutub
* Meldimise (i.k. log in) järel näidatakse lehte, millele kasutaja soovis minna (st. millele viidati) (1,4p) - Proovi ilma sisselogimata minna lehele /admin suunatakse sisselogimise lehele, logi sisse kontrolli kas suunati /admin lehele. **Adminina sisselogimiseks tuleb sisestada emailiks "admin@kondekas.com" ning parooliks "Parool123"**.
* Autoriseerimine (st. ainult meldinutele kättesaadav funktsionaalsus ja sisu) (4,2p) - sisene lehele töötajana, vajuta nupule "halda", seal ei ole kasutajate muutmise võimalust, sisene admin kasutajaga, nüüd peaks ka kasutajate muutmise võimalus nähtav olema, proovi "halda" lehele siseneda tavakasutajana, pärast sisse logimist suunatakse pealehele
* Vahetulemuse puhul kontrollitavad tingimused (12p)