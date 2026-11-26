# Prehľad kamier

Rýchly prehľad väčšieho počtu IP kamier a rekordérov na pomalej linke: mriežka periodicky obnovovaných snímok, živý obraz až po kliknutí.

Pre Windows 10 (2004+) a Windows 11, x64.

## Stiahnuť

[Stiahnuť CameraVideoViewer.exe](https://github.com/enthilza/CameraVideoViewer/releases/latest/download/CameraVideoViewer.exe) · [Všetky vydania](https://github.com/enthilza/CameraVideoViewer/releases)

Samostatné EXE obsahuje .NET runtime, nič sa neinštaluje. Ulož ho do priečinka, kde máš právo zapisovať, a spusti.

## Aktualizácie

Aplikácia pri štarte overí, či existuje novšie vydanie, a tlačidlom aktualizácie to môžeš skontrolovať aj ručne. Inštaluje sa až po tvojom potvrdení.

Každé vydanie obsahuje `CameraVideoViewer.exe`, `update.json` a `update.sig`. Aplikácia overí digitálny podpis popisu vydania (RSA/SHA-256) zabudovaným verejným kľúčom a potom veľkosť, kontrolný súčet SHA-256 a verziu stiahnutého EXE. Nové EXE sa pred výmenou skúšobne spustí; ak neprejde, pôvodné ostáva na mieste.

Nejde o Windows Authenticode podpis, preto môže Windows SmartScreen pri prvom spustení zobraziť upozornenie.

## Súkromie

Aplikácia sa pripája iba ku kamerám a rekordérom, ktoré si v nej sám nastavíš, a pri kontrole aktualizácií na GitHub. Konfigurácia kamier a nastavenia sú v registroch Windows tvojho účtu (`HKCU\Software\CameraVideoViewer`), heslá šifrovane.

Tento repozitár obsahuje iba distribučné súbory a informácie o vydaniach.
