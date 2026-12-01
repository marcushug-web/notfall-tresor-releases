# Notfall-Tresor – Downloads

Hier stehen die veröffentlichten Fassungen des Notfall-Tresors. Die neueste Fassung steht rechts unter «Releases».

Jedes Release enthält die Programmdatei `notfall-tresor.html`, das Lese-Skript `ntresor_lesen.py`, die Formatbeschreibung `FORMAT.md`, den Lizenztext `LICENSE`, die Hinweise `NOTICE.md` sowie die Prüfsummen `SHA256SUMS` mit der Signatur `SHA256SUMS.minisig`.

## So bekommen Sie den Notfall-Tresor

Kostenlos, ohne Konto. Das Programm läuft auf einem Computer mit Windows oder macOS. Auf iPhone und iPad lässt es sich nicht ausführen.

1. **Öffnen Sie diese Seite am Computer.**
2. **Rechts auf «Releases» klicken**, dann bei der obersten Version unter «Assets» auf «notfall-tresor.html». Die Datei kommt in den Ordner «Downloads». Die neueste Version finden Sie immer unter https://github.com/marcushug-web/notfall-tresor-releases/releases/latest
3. **Die Datei doppelt anklicken.** Sie öffnet sich im Internet-Browser (Chrome, Edge oder Firefox, auf dem Mac auch Safari). Eine Installation ist nicht nötig.

**Echtheit:** Laden Sie die Datei nur von dieser Seite. Ob sie unverändert vom Herausgeber stammt, lässt sich prüfen. Den Schlüssel dafür veröffentlicht der Herausgeber in seinem Profil beim Berufsnetzwerk LinkedIn. Lesen kann ihn dort zurzeit nur, wer bei LinkedIn ein Konto hat und angemeldet ist. Sie erhalten ihn auch persönlich bei ihm oder über eine Vertrauensperson, die ihn schon geprüft hat. Die Anleitung steht unten unter «Echtheit prüfen». Wer das nicht selbst prüfen kann, lässt es eine Vertrauensperson mit Computerkenntnissen tun.

## Echtheit prüfen

Den öffentlichen Schlüssel nie aus der Programmdatei oder von dieser Seite übernehmen und dafür keinem Link und keiner Kontaktangabe von hier folgen. Der Herausgeber Marcus Hug (bei Erscheinen dieser Version beginnt seine Profilzeile mit «Leiter Informatik») veröffentlicht den Schlüssel in seinem LinkedIn-Profil, ganz unten im Abschnitt «Info» (allenfalls «mehr anzeigen» anklicken). LinkedIn zeigt die Profilzeile und den Schlüssel bei Erscheinen dieser Version nur angemeldeten Mitgliedern. Suchen Sie das Profil selbst über LinkedIn oder eine Suchmaschine. Diese Seite verlinkt es bewusst nicht, damit Sie es unabhängig von ihr finden. Kopieren Sie den ganzen Schlüssel (die Zeile, die mit «RW» beginnt), statt ihn abzutippen. Haben Sie kein LinkedIn-Konto, finden Sie mehrere Profile mit diesem Namen, zeigt LinkedIn den Abschnitt nicht an oder sind Sie unsicher: Den Schlüssel erhalten Sie auch persönlich beim Herausgeber oder über eine Vertrauensperson, die ihn schon geprüft hat.

Bewahren Sie den Schlüssel auf und verwenden Sie ihn für jede neue Version. Schauen Sie vorher im LinkedIn-Profil nach, ob er noch gilt: Ist er dort als ersetzt oder widerrufen vermerkt, gilt er nicht mehr. Ohne LinkedIn-Konto fragen Sie dort nach, wo Sie den Schlüssel erhalten haben. Passt die Signatur einer neuen Version nicht zu Ihrem Schlüssel: die Datei nicht verwenden und dort nachsehen oder nachfragen, wo Sie den Schlüssel erhalten haben. Die Prüfung zeigt, dass die Datei vom Herausgeber stammt und unverändert ist – nicht, dass sie fehlerfrei ist.

Laden Sie «notfall-tresor.html», «SHA256SUMS» und «SHA256SUMS.minisig» in denselben Ordner. Wer das nicht selbst prüfen kann, lässt es eine Vertrauensperson mit Computerkenntnissen tun.

```
minisign -Vm SHA256SUMS -P <öffentlicher Schlüssel>   # erwartet: «Signature and comment signature verified»
shasum -a 256 -c SHA256SUMS --ignore-missing   # macOS / Linux
certutil -hashfile notfall-tresor.html SHA256   # Windows, dann mit SHA256SUMS vergleichen
```

## Herausgeber

Marcus Hug\
Frostweg 4\
4124 Schönenbuch BL\
Schweiz\
E-Mail: marcus.hug@digital-base.net

Der Notfall-Tresor ist kostenlos. Der Herausgeber ist eine Privatperson.

## Datenschutz

Diese Seite wird von GitHub betrieben. Für Besuch und Herunterladen gilt die Datenschutzerklärung von GitHub: https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement

Das Programm verarbeitet Ihre Eingaben nur auf Ihrem Gerät.

Wenn Sie dem Herausgeber schreiben, verarbeitet er Ihre E-Mail-Adresse und Ihre Nachricht, um sie zu beantworten und das Programm zu verbessern. Er löscht sie nach höchstens 12 Monaten.

Die E-Mails liegen bei Microsoft (Microsoft 365) in Staaten der EU und der EFTA. In begrenztem Umfang kann Microsoft sie auch ausserhalb dieser Staaten bearbeiten oder von dort darauf zugreifen, namentlich aus den USA.

Die vollständige Datenschutzerklärung, auch zu freiwilligen Beiträgen und zu Ihren Rechten, steht im Programm unter «Datenschutz & Impressum».
