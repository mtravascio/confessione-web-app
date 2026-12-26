# La Confessione — IVE a Torino (PWA)

Questo repository contiene **solo l'output compilato** della PWA
«La Confessione: un cammino in sette passi» (IVE a Torino, Parrocchia
Maria Madre della Chiesa) ed è servito da GitHub Pages su
**https://confessione.regeomaria.net**.

- Sorgenti Flutter: repository privato `mtravascio/confessione-webapp-sources`.
- La cartella non va modificata a mano: si rigenera con `./build.sh --publish`.
- `404.html` è la copia di `index.html`: serve a far funzionare le rotte
  `/passi`, `/esame`, `/rito`, `/comunita` anche al primo accesso (QR code).
