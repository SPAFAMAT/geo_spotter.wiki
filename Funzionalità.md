# Quali funzionalità offre geo_spotter?
GeoSpotter è una piattaforma che valorizza e digitalizza le varie località presenti nella penisola.
Questa valorizzazione e digitalizzazione viene fatta attraverso il **caricamento**, **management**, e **consultazione** da parte degli utenti di contenuti di diverso tipo.
In questa sezione verranno analizzate le **funzionalità offerte dal software**.

### Diversi livelli di dettaglio

Sotto verranno presentate le funzionalità, conosciute come **casi d'uso** che descrivono quali funzionalità GeoSpotter offre.
Queste funzionalità sono state presentate in due formati diversi:

* **Breve:**
Utile per capire che cosa fà il caso d'uso riportando solo la sequenza principale. Comprensione intuitiva e poco dettagliata.

* **Dettegliato:**
Utile per capire che cosa fà il caso d'uso riportando la sequenza di successo e tutte le sequenze alternative (eccezioni). Comprensione "meno" intuitiva del formato breve e più dettagliata.

Questa distinzione è stata fatta per dare la possibilità di suddividere la lettura in due livelli di approfondimento. 
Indipendentemente da quale tipo di formato si sceglie di leggere consiglio di consultare nella lettura [glossario](Glossario), che permetterà di comprendere, disambiguare (qualora si presentassero delle ambiguità) e conoscere al meglio la funzionalità (caso d'uso) che si stà leggendo.

# Casi d'uso, formato breve
Riportare in un caso d'uso solamente la sequenza principale, è utile in determinati contesti per semplificare la documentazione e concentrarsi sugli aspetti fondamentali del comportamento del sistema. La sequenza principale rappresenta il flusso di eventi che si verificano tra l'attore e il sistema durante l'esecuzione del caso d'uso, senza includere dettagli o scenari alternativi.

## Interazione Contest di Contribuzione
L'animatore accede alla piattaforma con la necessità di inserire un nuovo contest di contribuzione. L'animatore inserisce le sue credenziali. Il sistema restituisce la sessione all' animatore. L'animatore accede alla sezione di aggiornamento. 

L' animatore crea un contest di contribuzione.

Il sistema richiede all'animatore di compilare un modulo contenente le informazioni obbligatorie per la creazione del contest di contribuzione. L'animatore riempe il modulo aggiungendo le informazioni richieste quali: **contest aperto o chiuso, quali contributor e/o contributor autorizzati invitati, durata del contest, location del contest.** I contributors e/o contributos autorizzati ricevono un messaggio dove viene proposto loro di aderire al contest, qualora l'iniziativa fosse su invito. Il sistema pubblica il contest di contribuzione quando viene raggiunto un numero minimo di partecipanti, aggiungendo il contest di contribuzione alla piattaforma. Un utente visualizza un contest di contribuzione. L'utente consulta le statistiche del contest e i vari materiali prodotti dell' iniziativa. Al termine dell' iniziativa, il sistema nasconde agli utenti il contest di contribuzione. Il curatore validerà i contenuti "consoni" prodotti dall'iniziativa, pubblicandoli nella piattaforma, e eliminerà quelli inadatti.

## Interazione Punto di Interesse
L' utente accede alla piattaforma con la necessità di visualizzare un certo punto di interesse relativo ad un certo comune. L'utente inserisce le sue credenziali. Il sistema restituisce la sessione all' utente. L'utente accede alla sezione di navigazione.


L'utente ricerca nel il punto di interesse che vuole visualizzare. Il sistema restituisce all' utente il punto di interesse richiesto. L'utente accede alla sezione di dettaglio del punto di interesse ricercato, **visualizzandone il contenuto**. Il sistema mostra all' utente le informazioni relative a quel punto di interesse, illustrando contenuti di vario tipo, inseriti da altri utenti. L'utente può segnalare eventuali contenuti inadatti ad un Curatore se autenticato. L'utente, al termine della consultazione, chiude la pagina di dettaglio del punto di interesse ricercato.

## Interazione itinerario
L'utente accede alla piattaforma con la necessità di visualizzare gli itinerari relativi a un certo comune. L'utente inserisce le sue credenziali. Il sistema restituisce la sessione all' utente. L'utente accede alla sezione di navigazione. 

Il sistema reindirizza l'utente nella sezione di navigazione. L'utente ricerca nel sistema il comune della quale vuole visualizzare gli itinerari desiderati. Il sistema restituisce all' utente  tutti i punti di interesse relativi al comune richiesto. L'utente inserisce la richiesta di visualizzazione degli itinerari. Il sistema mostra all' utente tutti itinerari relativi alla comune desiderato. L'utente seleziona uno degli itinerari suggeriti e lo visualizza. Il sistema apre una pagina di dettaglio dell' itinerario selezionato mostrando informazioni come **Punti di Interesse coinvolti, durata dell' Itinerario e numero di utenti GeoSpotter che l'hanno percorso.** L'utente comunica al sistema che intraprenderà il percorso definito dall' itinerario. L'utente ha anche la possibilità di inviare una segnalazione associata a quell' itinerario qualora riscontrasse delle informazioni incongrue. Il sistema aggiorna il suo contenuto, revisionando i dati dell' itinerario selezionato. L'utente, al termine della consultazione, chiude la finestra di dettaglio e intraprende il suo viaggio.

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