Velkommen til LPOS wikien!

Dette er hvor alle LPOS undersystemerne er dokumenteret. Se [README.md](https://github.com/inuitviking/LPOS#readme) for et overblik.

Dette er et proof-of-concept projekt til et overvågningssystem, beregnet til en hospitalsafdeling, som hostes lokalt på selve afdelingen; dette er for at undgå at patienthelbred data kommer på internettet, selv om persondata ikke bliver brugt i projektet.

Trods brugen af et lokalt netværk, er forbindelsen mellem infoskærm og enheder stadig krypteret vha. TLSv1.3/TLSv1.2 og server certifikat.
Planen var originalt at der også skulle bruges klient certifikater, men dette viste sig at være for stor en udfordring på begrænset tid. Nogle værktøjer kunne ikke arbejde over TLS med klient certifikater. Disse værktøjer blev efterhånden fjernet igen, og klientcertifikater blev ikke re-implementeret, da tiden var kort.