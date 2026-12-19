# GGuidotz/homebrew-tap

Tap Homebrew per le app di GGuidotz.

```
brew trust gguidotz/tap
brew install --cask gguidotz/tap/nod
```

La prima riga serve una volta sola: le versioni recenti di Homebrew caricano solo i tap segnati come fidati.

| Cask | App |
|---|---|
| `knock` | [Knock](https://github.com/GGuidotz/knock): il tavolo accanto al Mac diventa un pannello di 8 interruttori, con il microfono o i sensori di movimento |
| `lume` | [Lume](https://github.com/GGuidotz/lume): la luminosità della tastiera con un dito sul bordo basso del trackpad, a sinistra spenta, a destra al massimo |
| `nod` | [Nod](https://github.com/GGuidotz/nod): approvazioni a mani libere e presenza per Cocaine, con AirPods e Apple Watch |
| `spina` | [Spina](https://github.com/GGuidotz/spina): aggiorna le app di questo tap, e llama.cpp, sui Mac dove Homebrew non c'è più (Intel); si scarica dalla release e poi si aggiorna da sola |
| `smartmemo` | [SmartMemo](https://github.com/GGuidotz/smartmemo): to-do e riunioni in schede piccole, con progetti, persone e date riconosciuti mentre scrivi (macOS 26) |
| `tivu` | [Tivu](https://github.com/GGuidotz/tivu): la TV LG collegata al Mac si comanda dalla barra dei menu, con volume, ingressi e telecomando via rete |
| `typewithme` | [Type_w/Me](https://github.com/GGuidotz/typewithme): il seguito di ciò che scrivi, in grigio, in qualunque app, con modelli che girano sul Mac |
| `whats-going-on` | [What's Going On](https://github.com/GGuidotz/whats-going-on): un monitor di sistema nella barra dei menu che dice in una frase cosa succede, con attrezzi per liberare spazio |
| `eventi` | [Eventi](https://github.com/GGuidotz/eventi): gli eventi di un testo o di un documento (PDF, immagini, email) in un file .ics per Calendario, estratti sul Mac (macOS 26) |

Nod e What's Going On si appoggiano a [Cocaine](https://github.com/Mattiakart/cocaine), che sta in un tap di terzi (`mattiakart/tap/cocaine`): i cask lo ricordano all'installazione.

Le app non sono notarizzate da Apple: il cask toglie la quarantena all'installazione, così macOS non chiede "Apri comunque".
Aggiornare: `brew update && brew upgrade --cask nod`. Disinstallare: `brew uninstall --cask nod`.

Sui Mac Intel, dove Homebrew non si installa più, le stesse app si aggiornano con Spina, che legge questi cask.

Il cask viene aggiornato da `release.sh` del repo dell'app a ogni versione: non modificare `version` e `sha256` a mano.
