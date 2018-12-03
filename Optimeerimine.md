# Optimeerimisele eelnev seis

QTY	SIZE#	TYPE	URL	COMMENTS

1	5762	CSS	http://ut-questionmark.herokuapp.com/css/style.css	Header size = 452 bytes 

1	2634	CSS IMG	ut-questionmark.herokuapp.com ... tity/sign-in/g-normal.png	Header size = 932 bytes  

1	2634	SCRIPT	ut-questionmark.herokuapp.com ... ipt/header_highlighter.js	Header size = 932 bytes 

1	1429	HTML	http://ut-questionmark.herokuapp.com	Header size = 384 bytes 

1	1428	CSS IMG	s3-us-west-2.amazonaws.com ... .io/14082/icon_google.png	Header size = 389 bytes  

1	1164	CSS IMG	s3-us-west-2.amazonaws.com ... o/14082/icon_facebook.png	Header size = 389 bytes  

6 ^	15051*	 	Total (^unique objects)

Maximum critical path latency: 370 ms

Speed Score: 100

## Optimeerimisvõtted

Võimalus: hädavajalik osa CSSist ja JSist lisada HTMLi dokumendile ja ülejäänu hiljem laadida.

Otsus: Ei võeta kasutusele, kuna see rikuks vormistusnõudeid ja lisaks keerukust hilisemale haldamisele.

Võimalus: lülitame sisse text compressioni et vähendada saadetava HTMLi, JSi ja CSSi mahtu.

Otsus: Võetakse kasutusele, kuna hetkel on nii öelda pudelikaelaks just seda sorti failide maht.

Võimalus: kombineerida erinevaid JSi skripte, et server saaks vähem requeste.

Otsus: Ei võeta kasutusele, kuna hetkel kasutusel olevad skriptid ei pruugi kõik alati samal lehel vajalikud olla.

Võimalus: optimiseerida pildifailide mahtu.

Otsus: Kaaluda tulevikus, kui kasutajal on võimalus pilte üles laadida.

Võimalus: eemaldada kasutamata CSSi, et see ei kulutaks mõttetult andmemahtu.

Otsus: Võetakse kasutusele, kuna nii mõnedki CSSi omadused on hetkel kasutud või mõne muu klassi poolt üle kirjutatud.

# Optimiseerimisele järgnev seis:

QTY	SIZE#	TYPE	URL	COMMENTS

1	1811	CSS	http://ut-questionmark.herokuapp.com/css/style.css	Header size = 459 bytes 

1	1428	CSS IMG	s3-us-west-2.amazonaws.com ... .io/14082/icon_google.png	Header size = 389 bytes  

1	1164	CSS IMG	s3-us-west-2.amazonaws.com ... o/14082/icon_facebook.png	Header size = 389 bytes  

1	765	CSS IMG	ut-questionmark.herokuapp.com ... tity/sign-in/g-normal.png	Header size = 871 bytes  

1	765	SCRIPT	ut-questionmark.herokuapp.com ... ipt/header_highlighter.js	Header size = 871 bytes 

1	481	HTML	http://ut-questionmark.herokuapp.com	Header size = 431 bytes 

6 ^	6414*	 	Total (^unique objects)

Maximum critical path latency: 280 ms

Speed Score: 100

# Kokkuvõte:

Kogumaht vähenes 15051 baidi pealt 6414 baidile, mis on üle poole väiksem, hoides kokku suhteliselt suure andmemahu.

Saidi kasutamiskiirus suurenes saja millisekundi võrra, mis on kasutajale siiski üldiselt märkamatu.