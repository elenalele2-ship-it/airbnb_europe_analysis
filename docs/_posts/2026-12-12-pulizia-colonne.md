---
layout: post
title: "Pulizia, parte 1: quali colonne tenere"
date: 2026-12-12
categories: [airbnb, pulizia]
---

> **Il mio mentor è un'AI (ma il codice è mio).**
> Mi faccio affiancare da Claude: la mia idea è che possa essere un valido alleato per il mio obiettivo, imparare il più possibile lavorando. Le regole sono chiare: niente codice pronto. Io scrivo il Python, lancio il notebook e condivido gli output. Io lancio idee, Claude le ridimensiona e mi fa notare cose che non avevo visto. In poche parole, è un collega senior a cui rompere le p\*\*\*e: non si lamenta mai e sono sicura che non mi ucciderà.
> Una premessa: sono della scuola di San Tommaso. Se non vedo, non credo, quindi tutto quello che mi suggerisce lo verifico.

## Obiettivo

Ho scelto di analizzare i dati di Airbnb per allargare il mio portfolio a un tema nuovo.

Fonte: [Airbnb Global Listings](https://www.kaggle.com/datasets/joebeachcapital/airbnb) su Kaggle, con dati raccolti da [Inside Airbnb](http://insideairbnb.com/). Licenza: i dati originali di Inside Airbnb sono rilasciati sotto [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Il dataset ha 282.000 righe e 89 colonne: troppo pesante da gestire comodamente sul mio MacBook. Per questo lo divido e lavoro solo sui dati europei.

La prima domanda è stata: da dove comincio? L'obiettivo di questa fase è decidere quali colonne tenere.

## Cosa ho fatto

Ho caricato il dataset, controllato che i tipi di dato fossero coerenti con il contenuto delle colonne e contato i valori nulli. Sono emersi cinque problemi:

- colonne con nomi diversi che contengono lo stesso dato;
- dati personali;
- campi con testo molto lungo;
- URL e immagini;
- colonne quasi vuote.

**URL e immagini: eliminati.** Non servono alle domande di business. Claude mi ha preparato la lista delle 8 colonne da incollare nel codice. Prima di eliminarle ho verificato: il link all'annuncio è sempre `airbnb.com/rooms/` + ID, quindi non perdo nulla.

**Dati personali: eliminati** per privacy.

**Colonne quasi vuote: decido con i numeri.** Ho calcolato in Python la percentuale di valori presenti per ogni colonna e ho fissato due regole:

- **sotto il 5% si elimina.** Has Availability, License, Square Feet e Host Acceptance Rate sono quasi vuote: qualsiasi media calcolata su di loro sarebbe inaffidabile. Mi è dispiaciuto per Square Feet, i metri quadri sarebbero stati interessanti, ma con il 3% dei dati non si va lontano.
- **Fra il 5% e il 30% si tiene solo se serve alle domande.** Weekly e Monthly Price esistono solo quando l'host offre sconti: per l'analisi basta Price, presente al 98%. Jurisdiction Names è un dato amministrativo che non risponde a nessuna domanda. Neighbourhood Group Cleansed è compilata solo in alcune città, quindi non permette confronti; Neighbourhood Cleansed, presente al 100%, fa lo stesso lavoro.

## Un errore incontrato

L'idea della tabella delle percentuali era buona, ma da principiante non sapevo come costruirla in Python. Ho provato con ChatGPT, il codice era sbagliato e alla fine l'ho fatto correggere da Gemini.

**Cosa ho imparato: Python va allenato.** In SQL mi muovo bene, ma in Python mettere insieme anche una tabella semplice richiede più passaggi. Su questa parte ho ancora bisogno di una mano, e va bene così: è proprio quello che voglio imparare con questo progetto.

## Risultato

Da 89 a 72 colonne.

**Una sorpresa lungo la strada.** Per capire dove fosse compilata Neighbourhood Group ho raggruppato i dati per City. Risultato: quasi 3.000 "città" diverse, fra CAP, paesini e perfino nomi in coreano (파리 è Parigi!). City la scrivono gli host a mano. Lezione: mai fidarsi di un campo libero senza controllarlo. La sistemerò nella fase dedicata alle location.
