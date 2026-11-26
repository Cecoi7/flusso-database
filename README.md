# 🗄️ Flusso — progetto di database (classe 5G Informatica)

Questo repository contiene **la parte di database** del progetto Flusso. L'app di streaming in stile Netflix è in un repository separato:
👉 **App Flusso:** https://cecoi7.github.io/flusso-streaming/ · codice: https://github.com/Cecoi7/flusso-streaming

👉 **Versione "database" online (SQL Lab, tabelle, diagramma E/R, statistiche):** https://cecoi7.github.io/flusso-database/

## Cosa c'è qui
| File | Contenuto |
|---|---|
| `docs/01-descrizione-tema.md` | Descrizione del tema (Tema B: piattaforma di streaming) |
| `docs/02-entita-attributi.md` | Entità, attributi, tipi e chiavi |
| `docs/er-diagram.svg` / `.png` | Diagramma E/R (13 entità, generalizzazione FILM / SERIE, entità debole PROFILO) |
| `docs/flusso.ers`, `docs/flusso-orbite.erschema` | Schema per buildER |
| `docs/schema.sql` | Schema MySQL: 17 tabelle con chiavi primarie, esterne e vincoli |
| `docs/Flusso-progetto.pdf` | Documento di progetto |
| `docs/copione-video.md`, `docs/log-settimanali.md` | Copione del video e diario di lavoro |
| `presentazione.html` | Presentazione del progetto |
| `index.html` + `js/` | Versione dell'app con le pagine didattiche: **Database** (ogni tabella), **SQL Lab** (motore SQL scritto da zero, 14 esempi), **Statistiche** (grafici calcolati con query), **Diagramma E/R** |

## Il modello
13 entità: UTENTE, PROFILO (debole), PIANO, ABBONAMENTO, PAGAMENTO, CONTENUTO con la generalizzazione FILM | SERIE, EPISODIO, GENERE, PERSONA, PLAYLIST, RIPRODUZIONE.
4 relazioni N:M diventano tabelle: CLASSIFICATO, PARTECIPA, CONTIENE, VALUTA → **17 tabelle** in `docs/schema.sql`.

I video sono veri e gratuiti (Internet Archive, pubblico dominio / Creative Commons); utenti, profili, voti e pagamenti sono inventati.