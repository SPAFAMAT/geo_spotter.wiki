# Quali funzionalità offre geo_spotter?
GeoSpotter è una piattaforma che valorizza e digitalizza le varie località presenti nella penisola.
Questa valorizzazione e digitalizzazione viene fatta attraverso il **caricamento**, **management**, e **consultazione** da parte degli utenti di contenuti di diverso tipo.
In questa sezione verranno analizzate le **funzionalità offerte dal software**.

## Diversi livelli di dettaglio

Sotto verranno presentate le funzionalità, conosciute come **casi d'uso** che descrivono quali funzionalità GeoSpotter offre.
Queste funzionalità sono state presentate in due formati diversi:

* **Breve:**
Utile per capire che cosa fà il caso d'uso riportando solo la sequenza principale. Comprensione intuitiva e poco dettagliata.

* **Dattegliato:**
Utile per capire che cosa fà il caso d'uso riportando la sequenza di successo e tutte le sequenze alternative (eccezioni). Comprensione "meno" intuitiva del formato breve e più dettagliata.

Questa distinzione è stata fatta per dare la possibilità di suddividere la lettura in due livelli di approfondimento. 
### Per una lettura semplificata consulta il glossario
Indipendentemente da quale tipo di formato si sceglie di leggere consiglio di consultare nella lettura [glossario](Glossario), che permetterà di comprendere, disambiguare (qualora si presentassero delle ambiguità) e conoscere al meglio la funzionalità (caso d'uso) che si stà leggendo.

# Casi d'uso, formato breve
Riportare in un caso d'uso solamente la sequenza principale, è utile in determinati contesti per semplificare la documentazione e concentrarsi sugli aspetti fondamentali del comportamento del sistema. La sequenza principale rappresenta il flusso di eventi che si verificano tra l'attore e il sistema durante l'esecuzione del caso d'uso, senza includere dettagli o scenari alternativi.

## Interazione Contest di Contribuzione
**Creazione**

L' [animatore](ruoli#animatore) accede alla [piattaforma](Glossario#piattaforma) con la necessità di inserire un nuovo [contest di contribuzione](Glossario#contest-di-contribuzione). L'animatore inserisce le sue credenziali. Il sistema restituisce la sessione all' animatore. L'animatore accede alla [sezione di aggiornamento](Glossario#sezione-di-aggiornamento). Il sistema reindirizza l'animatore nella sezione di aggiornamento. L' animatore richiede al sistema la creazione di un contest di contribuzione. Il sistema presenta all'animatore un modulo contenente le informazioni per la creazione del contest richiesto. L'animatore riempe il modulo aggiungendo le informazioni richieste. Il sistema invia un messaggio di richiesta di adesione a tutti i soggetti coinvolti nel contest. L'animatore esce dalla piattaforma. I [contributors](ruoli#contributor) e/o [contributos autorizzati](ruoli#contributor-autorizzato) coinvolti ricevono la richiesta di adesione. I contributors e/o contributos autorizzati coinvolti accettano la richiesta di adesione. Il sistema riceve la risposta alla richiesta di adesione. Il sistema pubblica il contest di contribuzione nella piattaforma (alla prima risposta positiva).

**Consultazione**

L' [utente](ruoli#utente) accede alla piattaforma. L'utente accede alla [sezione di navigazione](Glossario#sezione-di-navigazione). Il sistema reindirizza l'utente nella sezione di navigazione. L'utente seleziona il contest di contribuzione. Il sistema reindirizza l'utente nella sezione di visualizzazione di dettaglio del contest di contribuzione. L'utente consulta le statistiche del contest e i vari materiali prodotti dell' iniziativa. Terminata la consultazione, l'utente esce dalla piattaforma.

**Conclusione e prodotti**

Il sistema, allo scadere del tempo, nasconde agli utenti il contest di contribuzione. Il sistema invia i contenuti prodotti dai contributor aderenti all'iniziativa ad un curatore. Il curatore riceve le richieste di aggiornarmento dei contenuti prodotti dai contributor. Il curatore accetta le [richieste di aggiornarmento](Glossario#richiesta-di-aggiornamento) dei contenuti prodotti dai contributor. Il sistema aggiunge i nuovi contenuti.

## Interazione itinerario
L'utente accede alla piattaforma con la necessità di visualizzare gli itinerari relativi a un certo comune. L'utente inserisce le sue credenziali. Il sistema restituisce la sessione all' utente. L'utente accede alla sezione di navigazione. 

Il sistema reindirizza l'utente nella sezione di navigazione. L'utente ricerca nel sistema il comune della quale vuole visualizzare gli itinerari desiderati. Il sistema restituisce all' utente  tutti i punti di interesse relativi al comune richiesto. L'utente inserisce la richiesta di visualizzazione degli itinerari. Il sistema mostra all' utente tutti itinerari relativi alla comune desiderato. L'utente seleziona uno degli itinerari suggeriti e lo visualizza. Il sistema apre una pagina di dettaglio dell' itinerario selezionato mostrando informazioni come **Punti di Interesse coinvolti, durata dell' Itinerario e numero di utenti GeoSpotter che l'hanno percorso.** L'utente comunica al sistema che intraprenderà il percorso definito dall' itinerario. L'utente ha anche la possibilità di inviare una segnalazione associata a quell' itinerario qualora riscontrasse delle informazioni incongrue. Il sistema aggiorna il suo contenuto, revisionando i dati dell' itinerario selezionato. L'utente, al termine della consultazione, chiude la finestra di dettaglio e intraprende il suo viaggio.

## Interazione Punto di Interesse
L' [utente](ruoli#utente) accede alla piattaforma con la necessità di visualizzare un [punto di interesse](Glossario#punto-di-interesse). L'utente accede alla sezione di navigazione. Il sistema reindirizza l'utente nella sezione di navigazione. L'utente inserisce nella barra di ricerca della sezione di navigazione il nome del punto di interesse che vuole visualizzare. Il sistema restituisce all' utente il punto di interesse richiesto. L'utente accede alla sezione di dettaglio del punto di interesse, visualizzandone il contenuto. Il sistema reindirizza l'utente nella sezione di visualizzazione di dettaglio del punto di interesse. L'utente, al termine della consultazione, chiude la pagina di dettaglio del punto di interesse ricercato. Terminata la consultazione, l'utente esce dalla piattaforma.

## Esecuzione aggiornamento
Il contributor autorizzato accede alla alla piattaforma con la necessità di eseguire un aggiornamento riguardo un certo contenuto. Il contributor autorizzato inserisce le sue credenziali. Il sistema restituisce la sessione al contributor autorizzato. Il contributor autorizzato accede alla sezione di inserimento. 

## Richiesta aggiornamento
_L'utente accede alla piattaforma.

L'utente inserisce le sue credenziali.
Il sistema restituisce la sessione all' utente.

L'utente ricerca nella piattaforma un contenuto.
Il sistema restituisce all' utente il contenuto desiderato.
L'utente consulta il contenuto e rileva delle inadeguatezze riguardo esso.
L'utente seleziona la sezione di aggiornamento relativa a quel dato contenuto.
Il sistema mostra le possibili richieste effettuabili sul contenuto selezionato.
L'utente sceglie una richiesta specifica.
L'utente compila il modulo della richiesta e la invia.
Il sistema inoltra la richiesta ad un curatore.
Il curatore accetta la richiesta.
Il sistema aggiorna il suo contenuto, apportando la modifica richiesta dall' utente._


## Effettua ricorso
_Un utente, dopo aver inviato una richiesta di aggiornamento, gli viene restituita da un Curatore una risposta negativa alla richiesta da lui fatta.
L'utente può quindi riformulare la richiesta di aggiornamento, in visione delle informazioni fornite dal curatore, e inviarla nuovamente.
Il Curatore si occupa di accettare o rifiutare la nuova richiesta di aggiornamento._

## Cambio livello utente
_Un utente esegue un azione di aiuto alla gestione del sistema. Il sistema incrementa il punteggio dell'utente.
L'utente ha punteggio a sufficienza per accedere al livello utente successivo._


# Casi d'uso, formato dettagliato
## Interagisci nodo
## Effettua ricorso
...
# Diagramma dei casi d'uso
... **HREF*** ...