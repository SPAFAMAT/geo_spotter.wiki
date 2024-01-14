# Utenti e ruoli
In GeoSpotter sono presenti diversi ruoli (con diversi oneri e onori) che hanno la possibilità di compiere azioni differenti all' interno della piattaforma.
I ruoli sotto riportati sono emersi grazie alla specifica fornita: a quest'ultima però sono stati aggiunti diversi punti _personalizzati_.

### GeoSpotter e upranking a punteggio
GeoSpotter è da considerarsi come una piattaforma (in termini di privilegi) **meritocratica**: una volta registrati si otterrà un profilo con punteggio uguale a zero; utilizzando la piattaforma e compiendo azioni utili alla contribuzione della stessa, il sistema aggiungerà punteggio a quel profilo. Ad ogni certa azione viene aggiunto un certo punteggio. Ci sono quindi dei _threshold_ che, se superati, permettono di _salire di livello_, cambiando il ruolo dell' utente.

**Curatore, il ruolo esclusivo** <br/>
L'unico ruolo che è da considerarsi esclusivo (quindi non raggiungibile tramite upranking) è il ruolo di curatore. Si assume che i curatori (essendo un ruolo molto delicato) vengano incaricati direttamente dalla/dalle figure interne all' organizzazione. 

| |Punteggio|Visualizzazione|Inserire materiale|Richiedere inserimento contenuti|Richiedere eliminazione contenuti|Inserire contenuti|Eliminare contenuti|Creare CdC|Validare contenuti richiesti|
|:-------------------------------------------------:|:---:|:-------------:|:----------------:|:-----------------:|:--------:|:----------------:|-|-|-|
|[Utente](#utente)                                  |-|       👍      |      -           |         -         |    -     |         -        |-|-|-|
|[Utente Autenticato](#utente-autenticato)          |0-49|       👍      |      👍         |         -         |    -     |         -        |-|-|-|-|
|[Contributor](#contributor)                        |50-199|       👍      |      👍         |         👍         |   👍     |         -        |-|-|-|
|[Contributor Autorizzato](#contributor-autorizzato)|200-799|       👍      |      👍           |         👍         |    👍     |         👍        | 👍 |-|-|
|[Animatore](#animatore)                            |800+|       👍      |      👍           |         👍         |    👍     |         👍        |👍|👍|-|
|[Curatore](#curatore)                              |-|       👍      |      👍           |         👍         |    👍     |         👍        |👍|-|👍|

## Utente

Ruolo associato ad un utente base. Non è da cosiderarsi un vero e proprio ruolo, è un utente senza autenticazione.

## Utente Autenticato

Ruolo associato ad un utente autenticato. Ha la possibilità di aggiungere [materiali](Glossario#materiale) a vari [contenuti](Glossario#contenuto) presenti nella piattaforma.

## Contributor

Ruolo associato ad un utente autenticato possessore di un punteggio compreso tra 50 e 199.

Rispetto al ruolo discendente (Utente Autenticato), ha la possibilità di effettuare richieste di aggiornamento ed eliminazione di contenuti nella piattaforma. Le richieste dovranno poi essere accettate (o rifiutate) da un [Curatore](#curatore).

## Contributor Autorizzato

Ruolo associato ad un utente autenticato possessore di un punteggio compreso tra 200 e 799.

Rispetto al ruolo discendente (Contributor), ha la possibilità di inserire ed eliminare contenuti nella piattaforma. 
Non ha bisogno del consenso (o dissenzo) di un [Curatore](#curatore) per effettuare le sue operazioni.

Qualora questo ruolo, data la sua grande libertà, impieghi scorrettamente il suo potere nella piattaforma, può intervenire un Curatore ad eliminare e regolare i contenuti da esso aggiunti/eliminati.

## Animatore

Ruolo associato ad un utente autenticato possessore di un punteggio di 800 o più.

Rispetto al ruolo discendente(Contributor Autorizzato), ha la possibilità di organizzare e aggiungere alla piattaforma dei [contest di contribuzione](Glossario#contest-di-contribuzione).


## Curatore

Ruolo associato a quel colui che "cura" i contenuti del sito, accettando o respingendo proposte fatte da Contributor e moderando (nella sua interezza) il contenuto della piattaforma.
Il ruolo di Curatore è da intendersi come una sovrapposizione con il ruolo di Gestore della Piattaforma.

Non è possibile diventare Curatore: la piattaforma arruola _dietro le quinte_ dei Curatori (persone fidate) che si occuperanno delle loro manzioni.
 
# Altri attori

## Social Media Manager

## Sindaco

## Gestore Piattaforma

Noi programmatori.

# Permessi

## Legenda

\- -> uguale a precedente

## ACL

|                                                     |        Vedi Nodo        |      Vedi Contest       |        Crea Nodo        |      Crea Contest       |
| --------------------------------------------------: | :---------------------: | :---------------------: | :---------------------: | :---------------------: |
|                                   [Utente](#utente) | :ballot_box_with_check: | :ballot_box_with_check: |           :x:           |           :x:           |
|           [Utente Autenticato](#utente-autenticato) |            -            |            -            |            -            |            -            |
|                         [Contributor](#contributor) |            -            |            -            | :ballot_box_with_check: |            -            |
| [Contributor Autorizzato](#contributor-autorizzato) |            -            |            -            |            -            |            -            |
|       [Social Media Manager](#social-media-manager) |            -            |            -            |            -            |            -            |
|                             [Animatore](#animatore) |            -            |            -            |            -            | :ballot_box_with_check: |
|                                 [Sindaco](#sindaco) |            ?            |            ?            |            ?            |            ?            |
|         [Gestore Piattaforma](#gestore-piattaforma) |            -            |            -            |            -            |            -            |

:ballot_box_with_check: :white_check_mark: :heavy_check_mark: &check; :x: &#10060;
