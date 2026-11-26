QUADRANTE - beta funzionante

Avvio locale: apri index.html in un browser moderno.
Per installazione PWA: pubblica tutti i file su un hosting HTTPS (es. GitHub Pages), poi usa Condividi > Aggiungi a schermata Home su iPhone.

Funzioni: quadrante senza ore, menu a tre puntini, eventi con promemoria, gestione sveglie e ripetizione settimanale, dati salvati localmente, esportazione JSON, indicazione visiva degli eventi sul quadrante.

Limite importante: i promemoria vengono controllati dal JavaScript mentre la pagina è attiva. Un service worker statico non può garantire sveglie o notifiche programmate quando iOS sospende/chiude la pagina. Per allarmi affidabili ad app chiusa occorre una vera app nativa con notifiche locali.
