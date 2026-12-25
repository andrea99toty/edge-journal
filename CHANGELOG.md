# Versioni di Edge Journal

Ogni aggiornamento lascia una copia completa del journal nella cartella [`versioni/`](versioni/), così si può sempre tornare a una versione precedente.
I dati (trade, impostazioni, screenshot) stanno su Supabase e non cambiano quando si cambia versione del codice.

## v1.24 — 25 dicembre 2026 · [`versioni/index-v1.24.html`](versioni/index-v1.24.html)
- Trade chiusi sullo stop pieno (Live e Backtest): sotto ogni TP la domanda "Prima che una candela chiudesse con il corpo oltre il tuo livello di stop, il prezzo è arrivato a questo TP?" (Sì · No · Non lo so), nuovo campo `post` sui target. Sostituisce la vecchia domanda "Dopo lo stop, il prezzo è arrivato al TP finale?" quando il trade ha dei TP; le risposte già date restano valide
- Report: "Stop troppo stretto" e il riquadro "Dopo l'uscita" contano quanti stop arrivano poi al TP1 e quanti al TP finale; il giudizio si basa sul TP1 (con parziale al TP1 e breakeven quei trade sarebbero stati almeno in pari)
- Vista del trade: "dopo lo stop: arrivato / non arrivato / non so" accanto a ogni TP
- "E se gestivo diverso" non cambia: con lo stop originale preso, un TP raggiunto dopo non migliora nessuna gestione

## v1.23 — 17 dicembre 2026 · [`versioni/index-v1.23.html`](versioni/index-v1.23.html)
- "News della settimana" solo da lunedì a venerdì (sabato e domenica tolti); nel weekend mostra già la settimana dopo
- Feste USA e chiusure 2026–2027 (calendario CME e festività federali): mercato chiuso (Capodanno, Venerdì Santo, Natale), chiusura anticipata e liquidità bassa (MLK, Presidents Day, Memorial Day, Juneteenth, Indipendenza, Labor Day, Thanksgiving e giorno dopo, Vigilia di Natale), banche USA chiuse con mercati aperti (Columbus Day, Veterans Day). Righe a strisce nel calendario, avviso in Dashboard il giorno stesso (e nel form di un trade Live per chiusure e chiusure anticipate), "Prossima festa USA" sotto "In arrivo". Gli orari esatti li dà il broker

## v1.22 — 16 dicembre 2026 · [`versioni/index-v1.22.html`](versioni/index-v1.22.html)
- Form del trade riordinato come la vita del trade (e le domande del case study): stato → contesto, prima di entrare (trend superiore, fase di stallo, news) e pattern → griglia → operazione → TP → uscita e gestione → esecuzione (regole ed errori affiancati) → testa (emozioni, qualità, voto) → lezione e note → screenshot
- Sezioni numerate: il numero conta solo quelle visibili (cambia con stato e modalità Rapido)

## v1.21 — 16 dicembre 2026 · [`versioni/index-v1.21.html`](versioni/index-v1.21.html)
- Scheda della news: tocchi una news (avviso, calendario della settimana, "In arrivo") e si apre un pannello laterale con: cos'è, chi la pubblica, perché di solito muove l'oro (con le fonti: BLS, BEA, Fed, Banque de France) e quanto ha mosso lo strumento nelle uscite passate
- Impatto Alto / Medio / Basso calcolato dai tuoi dati: pips nell'ora dopo la news contro un giorno normale alla stessa ora
- Finestre a scelta: 15 min, 30 min, 1 h, 4 h, fine giornata (di partenza il timeframe di ingresso e quello superiore; la scelta resta salvata). Mediana e massimo, barre contro un giorno normale e contro il tuo stop tipico, le ultime 8 uscite, con l'etichetta Indizio/Probabile/Confermato
- Impostazioni → "Dati delle news": importi l'export "Barre" di MT5 (M5 o M1). Il journal trova da solo il fuso del server del broker, calcola le statistiche e salva solo i risultati (documento `nstats_<strumento>`), non le candele. Con altri strumenti basta importare il loro file

## v1.20 — 16 dicembre 2026 · [`versioni/index-v1.20.html`](versioni/index-v1.20.html)
- Dashboard, in alto: avviso delle news in base all'ora di adesso. Nessuna news oggi (blu, con la prossima) · più di 1 ora prima (giallo: "Oggi CPI alle 14:30, tra 2 h 25") · da 1 ora prima a 1 ora dopo (corallo, in evidenza) · più di 1 ora dopo (grigio). Si aggiorna da solo ogni minuto
- Nuova scheda "News della settimana": una riga per giorno su 24 ore con le news, la fascia da 1 ora prima a 1 ora dopo e la linea di adesso; frecce per le altre settimane; "In arrivo" con le prossime 4 news
- Form di un trade Live pianificato o aperto: lo stesso avviso in cima quando c'è una news oggi (avvisa, non blocca)
- Check pre-sessione: "News importanti oggi" già segnate dal calendario (si possono cambiare)

## v1.19 — 16 dicembre 2026 · [`versioni/index-v1.19.html`](versioni/index-v1.19.html)
- News automatiche: FOMC, CPI, NFP e PCE dalle date ufficiali di Fed, BLS e BEA (2025–2027, con i rinvii di fine 2025), convertite in ora italiana anche nelle settimane in cui Italia e USA cambiano l'ora legale in date diverse. Non serve più compilarle
- Nel form, sezione Contesto: "Mentre eri a mercato" (trade chiuso: dall'entrata all'uscita) o "Nelle 12 ore dopo l'entrata", e "Settimana con…". I chip restano solo per segnalare un'altra news
- Nuovo trade: la conferma "Assenza di evento macro entro 12 ore" si spunta da sola se non ci sono news, e si toglie se ce n'è una (cambia anche quando cambi l'ora di entrata)
- Vale anche per i trade passati e per il Backtest: filtri, Report e Confronto usano le news calcolate. Nuovo fattore "Settimana con news" (con FOMC, CPI o NFP / senza)
- Tolto il consiglio "Valuta di non operare nei giorni di news" dagli Insights (descrive, non prescrive)

## v1.18 — 16 dicembre 2026 · [`versioni/index-v1.18.html`](versioni/index-v1.18.html)
- Nuovi campi dalle lezioni con il coach. Nel contesto: "Rispetto al trend del timeframe superiore" (A favore · Contro · Non chiaro) e "Il prezzo era in una fase di stallo?" (Sì · No · Non lo so)
- Uscita in stop o chiusura manuale: domanda "Prima dello stop, c'è stato uno scambio di responsabilità contro?" (Sì · No · Non lo so)
- Tre errori nuovi: "Stop troppo stretto per usare più lotti", "Non sono uscito nonostante uno scambio di responsabilità contro", "Cercato il contrario prima che il prezzo arrivasse alla controparte"
- Trade mancato: nuovo motivo "Aspettavo un'altra conferma"; negli Insights il costo dell'attesa in R
- "Lezione del trade" in una frase, con il tipo (logica, tecnica, comportamentale). Report "Testa e pattern": nuova scheda "Le lezioni dei trade"; Review: le lezioni della settimana
- Review settimanale: "Il timeframe di ingresso è ancora quello giusto?" (Sì · Da rivedere) con le note sugli altri timeframe
- Filtri, Report e Confronto: "Timeframe di ingresso" (compare con trade su almeno 2 timeframe, per il test M30), "Trend superiore", "Fase di stallo", "Scambio contro prima dello stop"

## v1.17 — 14 dicembre 2026 · [`versioni/index-v1.17.html`](versioni/index-v1.17.html)
- Report, nuova scheda "E se gestivo diverso" (per Live e Backtest separati, dentro i filtri della barra): gli stessi trade rigiocati con altre gestioni dei TP, tutto in R
- Gestioni a confronto: la tua gestione reale, tutto al TP1, tutto al TP finale, 50% TP1 · 50% TP2 senza breakeven e con breakeven dopo TP1. Tocchi una gestione e la vedi in oro accanto alla tua (in blu) nel grafico cumulato, con una frase in parole e l'etichetta Indizio/Probabile/Confermato. La scelta resta salvata per ogni modalità
- Tabella con risultato a trade (barre "ti costa / ti aiuta"), totale, % vincenti e perdite di fila
- Ricostruzione onesta: contano solo i TP scritti nel trade; un TP è arrivato se preso, se l'MFE l'ha toccato, se "dopo l'uscita" lo dice o, in Backtest, con la risposta della v1.16. Se il dato manca il trade resta fuori, e il riquadro "Su quali trade è calcolato" dice quanti e perché (con l'elenco dei trade esclusi)
- Sul conto di un trade "gestito diverso" (v1.15) il trade resta fuori: la ricostruzione vale per il conto del form

## v1.16 — 14 dicembre 2026 · [`versioni/index-v1.16.html`](versioni/index-v1.16.html)
- Backtest, form del trade chiuso: sotto ogni TP non preso compare la domanda "Prima dello stop originale, il prezzo ci è arrivato?" (Sì · No · Non lo so). Toccando di nuovo la scelta la togli. Non compare quando la risposta è già ovvia: uscita sullo stop pieno o tutto sui TP
- La risposta resta nel TP del trade (campo `pre`) e si vede nella scheda del trade. Serve alla prossima scheda del Report, "E se gestivo diverso", per ricostruire i trade di backtest senza MFE

## v1.15 — 7 dicembre 2026 · [`versioni/index-v1.15.html`](versioni/index-v1.15.html)
- Più conti, stesso trade gestito in modo diverso: nella sezione "Su quali conti" ogni conto (oltre a quello del form) ha "Gestito uguale ✓", acceso di partenza: risultato calcolato da R × rischio del conto, come prima. Toccandolo diventa "Gestito diverso": scrivi il risultato in $ di quel conto e scegli come sei uscito (campo `adiff` del trade). Niente trade da duplicare
- La matita per correggere a mano è sostituita da "Gestito diverso"; i risultati già corretti a mano restano
- Report Live, nuova scheda "Conti" (con almeno due conti): confronto fianco a fianco con trade chiusi, risultato medio in R, vincenti, regole rispettate, trade con errori, emozione più frequente, voto medio e trade gestiti in modo diverso; trade in comune, con gestione diversa e solo su un conto; una frase di sintesi con l'affidabilità. Le viste "tutti i conti" e "un conto alla volta" restano nel selettore Conto

## v1.14 — 7 dicembre 2026 · [`versioni/index-v1.14.html`](versioni/index-v1.14.html)
- Report, nuova scheda "Testa e pattern" (tra Analisi e Confronto), separata per Live e Backtest e dentro i filtri della barra. Tutto in R, con l'etichetta Indizio/Probabile/Confermato
- Laboratorio delle conferme (idea presa dal "Confluence Lab" di Tradovera): tocchi le conferme da mettere insieme ("Tutte insieme" o "Almeno una") e vedi come rendono quei trade contro il resto, con la lettura in parole e l'affidabilità del lato più piccolo. La scelta resta salvata per ogni modalità
- Emozione prima del trade (barre "ti costa / ti aiuta") con una frase sulle ricorrenze; come esci dal trade (emozione dopo accanto al risultato)
- Griglia: setup valido contro sotto la soglia; voto all'esecuzione A, B, C e D
- Dopo l'uscita: quanti stop poi sono arrivati al TP e quante volte il breakeven ti ha protetto, con i trade senza risposta
- Distribuzione dei risultati in R (stop pieno, perdita parziale, a pari, 0–1R, 1–2R, oltre 2R)

## v1.13 — 7 dicembre 2026 · [`versioni/index-v1.13.html`](versioni/index-v1.13.html)
- Insights, nuova sezione in cima "Come compili", separata per Live e Backtest (vale la modalità aperta), su tutti i trade chiusi senza filtri
- Tre numeri: trade compilati per intero, campi che non cambiano mai, nomi da sistemare
- Un avviso per ogni campo che salti: in quanti trade manca, cosa perde il Report e se sta migliorando o se manca negli ultimi trade di fila. "Vedi i trade" apre l'elenco, un tocco apre il trade
- Campi che hanno sempre lo stesso valore (news, tipo di ingresso, emozione prima, da 8 trade in su): segnalati, perché così non distinguono i trade
- Trade in cui una regola collegata a un errore non è spuntata ma l'errore non è segnato; nomi doppi con il collegamento alle Impostazioni; elenco dei campi sempre compilati

## v1.12 — 7 dicembre 2026 · [`versioni/index-v1.12.html`](versioni/index-v1.12.html)
- Compilazione guidata: in fondo al form del trade chiuso una barra dice quanti campi utili al Report ci sono e quali mancano (Live completo: 11 campi; modulo Rapido: 4)
- Dashboard, nuovo riquadro "Da completare": i trade chiusi con campi mancanti, con l'elenco di cosa manca. Un tocco apre il trade. Non blocca niente
- Regole ed errori collegati: se hai spuntato almeno una regola e ne lasci senza spunta una che ha un errore corrispondente (inseguire il prezzo, chiusura della candela trigger, lotti), il form chiede se segnare anche l'errore. "No, è un altro motivo" nasconde la domanda per quel trade
- "Dopo l'uscita": quando serve (stop, breakeven, trailing, chiusura manuale) e non hai risposto, la domanda dice "serve al Report" invece di "facoltativo"
- Tipo di ingresso ricordato: il nuovo trade parte con lo stesso tipo di ingresso dell'ultimo trade compilato
- News: la domanda diventa "News nelle ore dopo l'entrata" (prima "News del giorno"). Le scelte e i trade salvati non cambiano

## v1.11 — 7 dicembre 2026 · [`versioni/index-v1.11.html`](versioni/index-v1.11.html)
- Nuovo selettore di data e ora per entrata e uscita, al posto di quello del browser: data con ‹ › (un giorno), ora con − + (un passo), un pulsante rapido e un piccolo calendario del mese (tocca l'icona accanto al giorno)
- Il passo dei pulsanti − + è il timeframe di ingresso: si imposta in Impostazioni → Playbook ("Timeframe di ingresso", H1 di partenza) e si può cambiare nel singolo trade ("passo"). Se un giorno entri su M15, i pulsanti si spostano di 15 minuti
- Si può anche scrivere: "12/2", "12/2/25", "12/2 14", "3/3 9:30" nella data; "14", "1430" o "14:30" nell'ora. L'anno, se manca, è quello già nel campo. Frecce ↑ ↓ = un passo, Pagina su e giù = un giorno
- Backtest: un trade nuovo parte dalla data e ora dell'ultimo trade compilato (nel replay si va avanti nel tempo); il pulsante rapido è "Come l'ultimo trade" per l'entrata e "Un passo dopo l'entrata" per l'uscita. Live: "Adesso"
- Accanto a "Uscita" si vede la durata del trade, o un avviso se l'uscita è prima dell'entrata

## v1.10 — 6 dicembre 2026 · [`versioni/index-v1.10.html`](versioni/index-v1.10.html)
- Nomi unici per pattern e tipi di target: stesso pattern scritto in due modi (es. "Fase 3" e "Contesto in Fase 3") veniva contato come due cose diverse nel Report
- Impostazioni → Playbook, nuovo riquadro "Nomi da sistemare": elenca i nomi presenti nei trade ma non più negli elenchi, con quanti trade li usano e il nome simile proposto. "Applica ai trade" (con doppio tocco) li trasforma, solo nella modalità aperta (Live o Backtest)
- Salvando le impostazioni gli spazi doppi nei nomi vengono tolti e, se due nomi dell'elenco sembrano lo stesso, compare un avviso
- Dati già sistemati il 6/12 (19 trade e le impostazioni): "Fase 1/2/3" → "Contesto in Fase 1/2/3", "Zona di interesse e VOL" → "Zona di interesse", "Fase precedente" tolta o sostituita con la fase giusta, "Liquidità responsabile" → "Liquidità responsabili". Copia dei dati di prima nel database (schema privato `backup`), non nel repository

## v1.9.1 — 4 dicembre 2026 · [`versioni/index-v1.9.1.html`](versioni/index-v1.9.1.html)
- Corretto: con un filtro attivo (es. "Questa settimana") il saldo ripartiva dal deposito e sommava solo i trade filtrati, quindi poteva risultare sotto i 2000 $ anche con il conto in positivo. Errore presente nella Dashboard, nel grafico dell'equity, nel sottotitolo "saldo" di tutte le pagine (Report compreso) e nel drawdown degli Insights
- Con il solo periodo (settimana, mese, 3 mesi, date) i calcoli partono dal saldo reale a inizio periodo: il riquadro diventa "Saldo a fine periodo" con il risultato del periodo; "Dal massimo" tiene conto anche del massimo raggiunto prima del periodo; il grafico parte da "Inizio periodo"
- Con altri filtri (sessione, direzione, griglia...) il riquadro diventa "Risultato dei trade filtrati": è la somma dei soli trade filtrati e non il saldo del conto; "Sotto il deposito" diventa "Sotto lo zero" e il grafico parte da zero
- Il sottotitolo di ogni pagina mostra sempre il saldo reale del conto, qualunque filtro sia attivo

## v1.9 — 4 dicembre 2026 · [`versioni/index-v1.9.html`](versioni/index-v1.9.html)
- Dashboard rifatta in tre gruppi (Il vantaggio · Il rischio · Tu), ogni riquadro con una frase in parole che spiega cosa significa il numero e, dove serve, l'affidabilità (Indizio, Probabile, Confermato)
- Il vantaggio: saldo, vantaggio a trade in R, "Solidità del sistema" (l'SQN spiegato con una barra da debole a eccellente)
- Il rischio: il drawdown è diviso in due. "Sotto il deposito" dice quanto sei sceso sotto il capitale iniziale; "Dal massimo" mostra il calo di adesso e il peggiore. Più "Perdite di fila" (ora e record)
- Tu: disciplina (trade senza errori e regole rispettate) e "Verso i 100 trade"
- In Backtest tutto è in R (anche il grafico dell'equity) e al posto della disciplina c'è "Setup validi" (quante volte la griglia era valida)
- Sul grafico dell'equity una linea tratteggiata segna il deposito. Profit factor, vincita/perdita media e R totali restano nel Report ("Tutti i dettagli")
- Pronto per più strumenti: in Impostazioni ogni strumento può avere contratto e pip (es. `EURUSD = 100000 · 0,0001`). Lotti e pips dei report usano quelli dello strumento del trade; il calcolatore mostra anche la distanza dello stop in pips
- Con almeno due strumenti compaiono il filtro "Strumento" e la riga "Strumento" nel Report e nel Confronto. Per le coppie non quotate in dollari (es. USDJPY) il calcolatore avvisa che i lotti sono indicativi

## v1.8 — 2 dicembre 2026 · [`versioni/index-v1.8.html`](versioni/index-v1.8.html)
- Più conti in Live: sotto lo switch Live/Backtest (in alto sul telefono) c'è il selettore "Conto". Dashboard, trade, report, insights e calcolatore mostrano solo il conto scelto; "Tutti i conti" somma i conti contando ogni trade una volta
- Impostazioni, nuova scheda "Conti": nome, prop o broker, capitale, rischio, fase (personale, prova gratuita, challenge, verifica, finanziato) e limiti facoltativi (perdita giornaliera, perdita massima, obiettivo). Fino a 10 conti attivi
- Archivia: il conto sparisce dalla scelta, i suoi trade restano (si vede ancora dal menu, sotto "Archiviati"). Elimina: il conto sparisce per sempre, i trade restano; quelli che erano solo su quel conto passano al conto principale con il risultato ricalcolato in R
- Nel trade, sezione "Su quali conti": un trade si salva una volta con l'elenco dei conti. Lotti e profitto del form valgono per il "conto del form"; per gli altri il risultato è R × rischio del conto, correggibile a mano con la matita
- Dashboard di un conto con limiti: riquadro "Distanza dai limiti" (quanto manca in $ e in R) e linee di obiettivo e limite massimo sul grafico dell'equity. Solo un riferimento: per le prop fa fede la loro dashboard
- Nuovo filtro "Conto" (Live, con più conti). I trade già salvati restano sul conto principale e i numeri non cambiano finché non aggiungi altri conti

## v1.7 — 26 novembre 2026 · [`versioni/index-v1.7.html`](versioni/index-v1.7.html)
- In Backtest il calendario della Dashboard diventa "Calendario del lavoro": segna in verde i giorni in cui hai compilato almeno un trade (più trade, verde più intenso), con il numero di trade; oggi resta tratteggiato finché non inserisci il primo
- Sopra il calendario: giorni di lavoro della settimana (su 7), serie di giorni di fila (weekend inclusi), record e giorni di lavoro nel mese
- Il giorno di lavoro viene dal momento in cui il trade è stato creato, quindi vale anche per i backtest già inseriti. Le date dei trade non cambiano: report, filtri e mese per mese continuano a usarle
- In Live il calendario resta quello del profitto e perdita per giorno

## v1.6 — 25 novembre 2026 · [`versioni/index-v1.6.html`](versioni/index-v1.6.html)
- Check pre-sessione obbligatorio: il primo "Nuovo trade" del giorno (Live o Backtest, anche da calcolatore e "Salva e nuovo") porta prima al check; appena salvato si apre il trade. Un solo check al giorno vale per entrambe le modalità. Se il giorno non è conforme il trade si può aprire comunque. Modificare o chiudere trade esistenti resta libero
- Il check ora compare anche in Backtest; ogni nuovo trade ricorda il giorno del check (`ckd`), così i Report confrontano giorni conformi e non anche in Backtest
- Mantra in cima a ogni pagina: una frase al giorno di trader professionisti (con autore e libro) alternata alle tue frasi; frecce per cambiare frase
- Impostazioni: nuova sezione "Le mie frasi" (una per riga, autore facoltativo con " — "), sincronizzata su tutti i dispositivi

## v1.5 — 25 novembre 2026 · [`versioni/index-v1.5.html`](versioni/index-v1.5.html)
- Nuova barra dei filtri sempre visibile su Dashboard, Trade, Report e Insights: periodo con un tocco (questa settimana, questo mese, ultimi 3 mesi, tutto, date a scelta), filtri attivi come etichette che si tolgono con la ×, numero di trade sempre in vista
- "+ Aggiungi filtro" con i filtri divisi per gruppo: Quando (giorno, sessione, ora), Setup (griglia, conferme, tipo di target, ingresso, direzione), Esecuzione (regole, errori, voto), Testa (check pre-sessione, emozione, news), Risultato, Versione. Più valori dello stesso filtro valgono come "oppure"
- Filtri salvati con un nome, sincronizzati su tutti i dispositivi; ogni dispositivo ricorda gli ultimi filtri usati, separati per Live e Backtest
- Report unificato al posto dei riquadri: Sintesi in parole, mappa "Dove rendi meglio e peggio" (verde/grigio/corallo rispetto alla tua media, più tenue se ci sono pochi trade, tocca per i dettagli e "Vedi questi trade"), barre "Le tue scelte di gestione e le regole" (a sinistra ti costa, a destra ti aiuta)
- Nuova scheda Confronto nei Report: scegli due casistiche (A e B, oppure A contro il resto dei trade) e vedi trade, win rate, risultato medio, R totali, profit factor, quote a breakeven, a stop e con errori, con un verdetto in parole e la sua affidabilità
- Clic su un giorno del calendario: apre i trade di quel giorno usando il filtro per date

## v1.4 — 25 novembre 2026 · [`versioni/index-v1.4.html`](versioni/index-v1.4.html)
- Nuova icona: "E" con una linea che sale (logo, icona della Home dell'iPhone e della scheda del browser). La vecchia icona è salvata in `versioni/icon-v1.3.png`
- Ottimizzato per il computer: usa tutta la larghezza fino a 2200 pixel; sopra i 1600 pixel gli 8 indicatori stanno su una riga e i grafici sono più alti
- Lista dei trade come tabella sugli schermi da 1000 pixel in su (lista attuale sul telefono)
- Form del trade più largo (fino a 1060 pixel) sopra i 1280 pixel, con la griglia su due colonne e le sezioni corte affiancate
- Telefono invariato

## v1.3 — 25 novembre 2026 · [`versioni/index-v1.3.html`](versioni/index-v1.3.html)
- Tolta l'azione della settimana dai Report
- Tolto il campo Regime (form, filtri, report, scheda del trade)
- Checklist diventata "Regole di esecuzione": 5 regole tecniche con casella, più 2 controlli automatici (rischio entro il limite, stop uguale al piano). Nei Report, regola per regola, se rispettarla ti fa rendere di più
- Errori ridotti a 8, in italiano semplice; i vecchi errori dei trade salvati vengono tradotti nei nuovi nomi
- Regole ed errori mostrati come righe con casella, leggibili anche con frasi lunghe

## v1.2 — 24 novembre 2026 · [`versioni/index-v1.2.html`](versioni/index-v1.2.html)
- Report a verdetti: il tuo vantaggio, cosa fare di più, cosa evitare, come gestisci il trade, la tua testa, azione della settimana. Ogni verdetto ha un'etichetta di affidabilità (Indizio, Probabile, Confermato); i numeri sono nei "Dettagli"
- Confronto con l'alternativa per breakeven dopo il TP1, chiusure manuali e trailing, parziali o tenere tutto, stop troppo stretto
- Tipo di target per ogni TP (struttura, liquidità responsabili, primo arrivo) e verdetto su quale viene raggiunto più spesso
- Tipo di ingresso (pendente sulla zona o a mercato sul trigger)
- Domanda facoltativa "dopo la tua uscita" con regola fissa: si guarda solo quale livello il prezzo tocca per primo
- Escursione dei trade in pips da MAE e MFE (valori tipici, cioè mediane), con il valore del pip nelle Impostazioni
- I vecchi report con i numeri restano in "Tutti i dettagli con i numeri"

## v1.1 — 23 novembre 2026 · [`versioni/index-v1.1.html`](versioni/index-v1.1.html)
- Bozze automatiche del form, con "Riprendi / Scarta"
- Modulo rapido per il backtest (risultato dai prezzi in R, "Salva e nuovo")
- Simulazione Monte Carlo nei Report, con rischio massimo consigliato
- Tabella mese per mese nei Report
- Check pre-sessione giornaliero collegato alla conferma "Stato personale conforme"

## v1.0 — 23 novembre 2026 · [`versioni/index-v1.0.html`](versioni/index-v1.0.html)
- Prima versione online con Supabase: login con email e password, database privato, screenshot privati
- Tutte le funzioni dell'artefatto fino alla griglia delle 8 conferme
