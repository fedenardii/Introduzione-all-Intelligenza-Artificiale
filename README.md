# Introduzione all'Intelligenza Artificiale 6 CFU

Questa cartella raccoglie la mia dispensa personale per il corso di **Introduzione all'Intelligenza Artificiale** del Corso di Laurea Triennale in Informatica dell'Università di Pisa.

Il materiale è pensato come supporto di studio: riordina concetti, algoritmi, definizioni e formule fondamentali del corso, con l'obiettivo di rendere più chiaro il filo logico che collega la ricerca classica, la rappresentazione della conoscenza e il Machine Learning.

> Nota: questa dispensa non sostituisce il materiale ufficiale del corso. Per programma, modalità d'esame, aggiornamenti e materiali didattici ufficiali fanno sempre fede le fonti dei docenti e la piattaforma dell'Ateneo.

## Riferimento al corso

Il corso di Introduzione all'Intelligenza Artificiale introduce i concetti principali e i metodi alla base della progettazione e dello sviluppo di sistemi intelligenti. Il programma ufficiale ruota attorno a tre assi principali:

1. **Problem solving come ricerca in spazio di stati**;
2. **Rappresentazione della conoscenza e ragionamento automatico**;
3. **Metodi e modelli di base dell'apprendimento automatico**.

In termini pratici, il corso mira a sviluppare la capacità di formulare problemi come ricerca, rappresentare conoscenza tramite linguaggi logici, comprendere algoritmi di inferenza e scegliere correttamente algoritmi base di Machine Learning.

Fonti ufficiali utili:

- [Scheda Course Catalogue UniPi](https://unipi.coursecatalogue.cineca.it/corsi/2023/10298/insegnamenti/2025/50073_682662_72461/2016/50073?coorte=2023&schemaid=8561)
- [Pagina e-learning del corso IIA 2025](https://elearning.di.unipi.it/course/info.php?id=1026&lang=it)
- [Programma d'esame UniPi / Valutami](https://esami.unipi.it/esami2/programma.php?c=46930)

## Obiettivo della dispensa

L'obiettivo non è solo raccogliere definizioni, ma costruire una mappa mentale del corso.

Il percorso è questo:

```text
Agenti intelligenti
→ ricerca in spazio di stati
→ ricerca euristica
→ giochi e ambienti più realistici
→ vincoli e CSP
→ logica, conoscenza e inferenza
→ Machine Learning
→ modelli avanzati e applicazioni
```

La dispensa cerca quindi di rispondere a tre domande ricorrenti:

1. **Come può un agente scegliere razionalmente cosa fare?**
2. **Come può rappresentare e usare conoscenza sul mondo?**
3. **Come può imparare dai dati invece di essere programmato interamente a mano?**

## Struttura della dispensa

| Capitolo | Argomento | Spiegazione |
|---|---|---|
| 1 | Agenti Intelligenti | Introduce l'idea di agente intelligente: un sistema che percepisce l'ambiente tramite sensori e agisce tramite attuatori. I concetti centrali sono il ciclo percezione-azione, la funzione agente, il programma agente, la razionalità, l'autonomia e lo schema **PEAS**. |
| 2 | Problem Solving |Studia il paradigma della risoluzione di problemi come ricerca in uno spazio di stati. Un problema viene descritto tramite stato iniziale, azioni, modello di transizione, test obiettivo e costo del cammino. |
| 3 | Ricerca Euristica | Passa dalla ricerca cieca alla ricerca informata. L'idea centrale è usare una funzione euristica $h(n)$ per stimare la distanza dal goal e guidare l'esplorazione.|
| 4 | Algoritmi Evolutivi Basati su A* | Affronta il problema della memoria negli algoritmi euristici. $A^*$ è potente, ma può occupare molta memoria; per questo si introducono varianti a memoria limitata.|
| 5 | Oltre la Ricerca Classica | Estende il paradigma classico verso situazioni più realistiche, dove non sempre interessa il cammino completo oppure l'ambiente può essere non deterministico.|
| 6 | Giochi con Avversario | Introduce i problemi in cui l'ambiente contiene un avversario strategico. La ricerca non deve più considerare solo le nostre azioni, ma anche le risposte dell'altro giocatore. |
| 7 | Problemi di Soddisfacimento di Vincoli | Introduce i **CSP**, cioè problemi in cui bisogna assegnare valori a variabili rispettando vincoli. Qui la rappresentazione diventa fattorizzata. |
| 8 | Agenti Basati su Conoscenza | Passa dagli agenti che cercano nello spazio degli stati agli agenti che rappresentano esplicitamente fatti e regole tramite una **Knowledge Base**. |
| 9 | Strategie di Risoluzione | Approfondisce il tema della risoluzione e delle strategie per renderla più efficiente. |
| 10 | Machine Learning | Introduce il Machine Learning come apprendimento automatico da dati. L'apprendimento viene visto come approssimazione di una funzione target sconosciuta. |
| 11 | Vari Modelli | Offre una panoramica di modelli e paradigmi di apprendimento oltre quelli introdotti nel capitolo 10. |
| 12 | Applicazioni e oltre l'IA | Chiude la dispensa con una panoramica applicativa. L'IA viene vista come insieme di paradigmi integrati: ricerca, vincoli, logica, apprendimento automatico e rappresentazioni profonde. |

## Prerequisiti utili

Per seguire bene la dispensa conviene avere familiarità con:

- algoritmi e strutture dati;
- logica formale di base;
- funzioni e calcolo differenziale;
- notazione matriciale;
- elementi di probabilità e statistica;
- concetti base di complessità computazionale.

## Come usare questa cartella

Suggerimento di studio:

1. partire dai capitoli 1–3 per costruire il vocabolario base su agenti e ricerca;
2. studiare i capitoli 4–6 come estensioni del paradigma di ricerca;
3. passare al capitolo 7 per capire i problemi fattorizzati tramite vincoli;
4. affrontare i capitoli 8–9 come blocco unitario su conoscenza, logica e inferenza;
5. studiare i capitoli 10–11 come blocco di Machine Learning;
6. usare il capitolo 12 come sintesi applicativa finale.

Per ogni capitolo conviene distinguere:

- definizioni da sapere a memoria;
- formule e condizioni di validità;
- esempi tipici della dispensa;
- proprietà degli algoritmi;
- differenze tra metodi simili.

## Nota personale

Questa dispensa è stata costruita come materiale personale di ripasso e riorganizzazione. Il suo scopo è rendere più accessibili i concetti, non sostituire le lezioni, le slide o le indicazioni ufficiali dei docenti.

Eventuali errori, semplificazioni o imprecisioni sono miei. Per la preparazione dell'esame è sempre necessario confrontare questi appunti con il materiale ufficiale del corso.

