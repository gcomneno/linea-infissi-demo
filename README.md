# Linea Infissi — Demo

[![Linea Infissi: immagine della vetrina](assets/linea-infissi-cover.webp)](https://linea-infissi-anteprima.light-lark-5639.chatgpt.site/)

Vetrina dimostrativa interattiva per serramentisti, realizzata con [Atelier-Kit](https://github.com/gcomneno/atelier-kit).

**[Apri la demo online](https://linea-infissi-anteprima.light-lark-5639.chatgpt.site/)** · [Release 1.0.0](https://github.com/gcomneno/linea-infissi-demo/releases/tag/v1.0.0)

## Cosa puoi provare

- Esplora le schede Sostituzione infissi e Zanzariere e avvolgibili.
- Rispondi alle quattro domande e rivedi il riepilogo.
- Simula i canali di contatto: il popup mostra il messaggio, senza inviarlo.

La vetrina e le immagini sono dimostrative. Non vengono prenotati sopralluoghi né inviati messaggi.

## Distribuzione locale

La release allega lo snapshot statico per visitatori e il relativo `SHA256SUMS`. Non è il sorgente di Atelier-Kit né una distribuzione di Studio.

Estrai lo ZIP e, dalla cartella estratta, esegui:

```bash
python3 -m http.server 8000 --directory dist
```

Apri `http://127.0.0.1:8000/`. Per la verifica dell'archivio:

```bash
sha256sum -c SHA256SUMS
```

Lo ZIP della versione 1.0.0 ha SHA-256 `435014b03691a051b09ff5888248262e84eb6a94cf71496b852efef7bcb5b160`.
