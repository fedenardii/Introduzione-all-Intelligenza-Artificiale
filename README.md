# Introduzione all'Intelligenza Artificiale [6 CFU]

## Corso di Intelligenza Artificiale, Ricerca e Machine Learning 🤖

---

## Descrizione

Repository con la mia dispensa personale per il corso di **Introduzione all'Intelligenza Artificiale** del Corso di Laurea Triennale in Informatica dell'Università di Pisa.

Il materiale è pensato come supporto di studio e ripasso. Raccoglie e riorganizza:

- **definizioni fondamentali** sugli agenti intelligenti;
- **algoritmi di ricerca** classica, euristica e adversarial;
- **rappresentazione della conoscenza** tramite logica e basi di conoscenza;
- **strategie di inferenza e risoluzione**;
- **Machine Learning**, modelli lineari, SVM, KNN, clustering, reti neurali e applicazioni.

> ⚠️ Gli appunti sono solo a scopo didattico.  
> Questa dispensa non sostituisce il materiale ufficiale del corso, le slide, le lezioni o le indicazioni dei docenti.

---

## Riferimento al corso 🔗

Il corso introduce i concetti principali e i metodi alla base della progettazione di sistemi intelligenti.

Gli argomenti centrali sono:

- **problem solving come ricerca in spazio di stati**;
- **rappresentazione della conoscenza e ragionamento automatico**;
- **Machine Learning e modelli di apprendimento**.

Fonti ufficiali utili:

- [Scheda Course Catalogue UniPi](https://unipi.coursecatalogue.cineca.it/corsi/2023/10298/insegnamenti/2025/50073_682662_72461/2016/50073?coorte=2023&schemaid=8561)
- [Pagina e-learning del corso IIA 2025](https://elearning.di.unipi.it/course/info.php?id=1026&lang=it)
- [Programma d'esame UniPi / Valutami](https://esami.unipi.it/esami2/programma.php?c=46930)

---

## Obiettivo della dispensa 🎯

L'obiettivo della dispensa non è solo raccogliere nozioni, ma costruire una mappa mentale del corso.

Il percorso logico è:

```text
Agenti intelligenti
→ ricerca in spazio di stati
→ ricerca euristica
→ giochi con avversario
→ CSP e problemi a vincoli
→ conoscenza, logica e inferenza
→ Machine Learning
→ modelli avanzati e applicazioni
```

La dispensa cerca di rispondere a tre domande principali:

1. **Come può un agente scegliere razionalmente cosa fare?**
2. **Come può rappresentare e usare conoscenza sul mondo?**
3. **Come può imparare dai dati invece di essere programmato interamente a mano?**

---

## Argomenti 📚

### Agenti e ricerca

- Agenti intelligenti, razionalità, autonomia e schema **PEAS**
- Problem solving come ricerca in spazio di stati
- Ricerca non informata: BFS, DFS, UCS, iterative deepening
- Ricerca euristica: Greedy Best-First, A*, euristiche ammissibili e consistenti
- Varianti di A* a memoria limitata: Beam Search, IDA*, RBFS, SMA*
- Ricerca locale: Hill Climbing, Simulated Annealing, Local Beam Search
- Giochi con avversario: Minimax e potatura Alfa-Beta

### Vincoli, conoscenza e ragionamento

- Problemi di soddisfacimento di vincoli (**CSP**)
- Backtracking, MRV, forward checking, consistenza di arco
- Agenti basati su conoscenza e **Knowledge Base**
- Logica proposizionale, SAT, DPLL e WalkSAT
- Logica del primo ordine, unificazione e risoluzione
- Strategie di risoluzione, clausole di Horn, SLD, PROLOG
- Forward chaining e backward chaining

### Machine Learning

- Apprendimento supervisionato e non supervisionato
- Concept Learning, Find-S, Version Space, Candidate Elimination
- Bias induttivo e generalizzazione
- Modelli lineari, regressione, gradient descent e ridge regression
- Decision Tree, ID3, entropia e information gain
- Validazione, model selection, cross-validation e SLT
- SVM, massimo margine, soft margin e kernel
- K-Nearest Neighbors e metodi instance-based
- Clustering, K-means, PCA, reti neurali e Deep Learning

---

## Struttura della dispensa 🗂️

| Capitolo | Argomento | Spiegazione |
|---|---|---|
| 1 | Agenti Intelligenti | Introduce l'idea di agente intelligente: un sistema che percepisce l'ambiente tramite sensori e agisce tramite attuatori. I concetti centrali sono il ciclo percezione-azione, la funzione agente, il programma agente, la razionalità, l'autonomia e lo schema **PEAS**. |
| 2 | Problem Solving | Studia il paradigma della risoluzione di problemi come ricerca in uno spazio di stati. Un problema viene descritto tramite stato iniziale, azioni, modello di transizione, test obiettivo e costo del cammino. |
| 3 | Ricerca Euristica | Passa dalla ricerca cieca alla ricerca informata. L'idea centrale è usare una funzione euristica $h(n)$ per stimare la distanza dal goal e guidare l'esplorazione. |
| 4 | Algoritmi Evolutivi Basati su A* | Affronta il problema della memoria negli algoritmi euristici. $A^*$ è potente, ma può occupare molta memoria; per questo si introducono varianti a memoria limitata. |
| 5 | Oltre la Ricerca Classica | Estende il paradigma classico verso situazioni più realistiche, dove non sempre interessa il cammino completo oppure l'ambiente può essere non deterministico. |
| 6 | Giochi con Avversario | Introduce i problemi in cui l'ambiente contiene un avversario strategico. La ricerca non deve più considerare solo le nostre azioni, ma anche le risposte dell'altro giocatore. |
| 7 | Problemi di Soddisfacimento di Vincoli | Introduce i **CSP**, cioè problemi in cui bisogna assegnare valori a variabili rispettando vincoli. Qui la rappresentazione diventa fattorizzata. |
| 8 | Agenti Basati su Conoscenza | Passa dagli agenti che cercano nello spazio degli stati agli agenti che rappresentano esplicitamente fatti e regole tramite una **Knowledge Base**. |
| 9 | Strategie di Risoluzione | Approfondisce il tema della risoluzione e delle strategie per renderla più efficiente: cancellazione, restrizione, ordinamento, clausole di Horn, SLD e programmazione logica. |
| 10 | Machine Learning | Introduce il Machine Learning come apprendimento automatico da dati. L'apprendimento viene visto come approssimazione di una funzione target sconosciuta. |
| 11 | Vari Modelli | Offre una panoramica di modelli e paradigmi di apprendimento oltre quelli introdotti nel capitolo 10: clustering, K-means, reinforcement learning, reti neurali e deep learning. |
| 12 | Applicazioni e oltre l'IA | Chiude la dispensa con una panoramica applicativa. L'IA viene vista come insieme di paradigmi integrati: ricerca, vincoli, logica, apprendimento automatico e rappresentazioni profonde. |

---

## Percorso consigliato 🧭

1. Studiare i capitoli **1–3** per costruire il vocabolario base su agenti, ricerca e razionalità.
2. Passare ai capitoli **4–6** per vedere le estensioni della ricerca classica.
3. Usare il capitolo **7** per capire i problemi fattorizzati tramite vincoli.
4. Studiare i capitoli **8–9** come blocco unico su conoscenza, logica e inferenza.
5. Affrontare i capitoli **10–11** come blocco di Machine Learning.
6. Usare il capitolo **12** come sintesi applicativa finale.

---

## Prerequisiti utili 🧠

Per seguire bene la dispensa conviene avere familiarità con:

- algoritmi e strutture dati;
- logica formale di base;
- funzioni e calcolo differenziale;
- notazione matriciale;
- elementi di probabilità e statistica;
- concetti base di complessità computazionale.

---

## Metodo di studio consigliato ✍️

In particolare, è utile costruire confronti tra:

- BFS, DFS, UCS e A*;
- Greedy Best-First e A*;
- Minimax e Alfa-Beta;
- ricerca classica e ricerca locale;
- CSP e ricerca tradizionale;
- DPLL e WalkSAT;
- Forward Chaining e Backward Chaining;
- classificazione e regressione;
- SVM e KNN;
- supervised e unsupervised learning.

---

## Nota personale 📝

Questa dispensa è stata costruita come materiale personale di ripasso e riorganizzazione.

Lo scopo è rendere più accessibili i concetti e collegare tra loro le parti del corso, non sostituire il materiale ufficiale.

Eventuali errori, semplificazioni o imprecisioni sono miei. Per la preparazione dell'esame è sempre necessario confrontare questi appunti con il materiale ufficiale del corso.

---
