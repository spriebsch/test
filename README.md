# Willkommen zum Training!

Schön, dass du dabei bist. Hier findest du die Beispiele und Aufgaben, an denen wir gemeinsam arbeiten. Vor dem Training habe ich schon eine kleine Aufgabe für dich. Bring PHP dazu, dich zu begrüßen.

Bis bald, Stefan

## So arbeiten wir in der Videokonferenz

Teste vorab, ob Kamera und Mikrofon funktionieren und du deinen Bildschirm teilen kannst.

- Schalte bitte deine Kamera ein. Ich sehe gerne, mit wem ich spreche.
- Schalte dein Mikrofon stumm, solange du zuhörst.
- Melde dich, wenn du etwas sagen möchtest. Frag nach, sobald dir etwas unklar ist.
- Links und kurze Hinweise gehören in den Chat. Diskutieren wollen wir miteinander in der Videokonferenz.

## Deine erste Aufgabe

Öffne ein Terminal und klone das Repository. Dafür brauchst du Git. Ein Konto bei GitHub kannst du dir sparen.

```sh
git clone https://github.com/spriebsch/test.git
cd test
php hello.php
```

Hast du mindestens PHP 8.5 installiert, sieht die Ausgabe ungefähr so aus.

```text
Hello, World!
Du verwendest PHP 8.5.4.
Alles bereit für das Training!
```

Wenn auch `composer --version` funktioniert, kannst du gleich [die Git-Hooks einrichten](#git-hooks-einrichten).

## Wann ist php-devbox sinnvoll?

Vielleicht braucht dein aktuelles Projekt noch ein älteres PHP. Mit [php-devbox](https://php-devbox.de/) kannst du deine Installation so lassen, wie sie ist. Auch wenn dir PHP oder Composer fehlt, ist die Devbox praktisch. Sie bringt PHP 8.5, Composer, PHPUnit und Git in einem Container mit.

Du brauchst Podman oder Docker. Öffne unter Linux ein zweites Terminal und installiere die Devbox außerhalb des Trainingsverzeichnisses.

```sh
cd ~
git clone https://github.com/spriebsch/php-devbox.git
cd php-devbox
./bin/install
```

Der Installer baut das Image und braucht für die Einrichtung unter `/usr/local/bin` einmalig `sudo`. Lass das Verzeichnis `php-devbox` anschließend stehen. Der Befehl verweist auf ein Skript darin.

Wechsle zurück ins erste Terminal. Starte die Devbox im Trainingsverzeichnis und führe deine erste Aufgabe darin aus.

```sh
php-devbox
php hello.php
```

Bleib für die nächsten Schritte in dieser Shell. Mit `exit` verlässt du die Devbox. Deine Dateien bleiben erhalten.

## Git-Hooks einrichten

Starte einmal pro Klon im Trainingsverzeichnis diesen Befehl. Unter Windows mit lokalem PHP und Composer verwendest du dafür Git Bash.

```sh
./bin/init
```

Das Skript richtet die [Git-Hooks](SETUP.md) ein und erzeugt die Autoloader für die vorhandenen Beispiele.

## Während des Trainings

Wenn ich ein neues Beispiel veröffentliche, holst du es dir mit

```sh
git pull
```

Die Hooks aktualisieren dann die Autoloader. Falls du die Devbox verwendest, führe auch `git pull` in der Devbox aus. Dort finden die Hooks PHP und Composer.

## Nach dem Training

- [Wie wir dich und dein Team beim Weiterlernen und in euren Projekten unterstützen (PDF)](weiterlernen.pdf)
- [Trainingsflatrate und Training Credits bei thePHP.academy (PDF)](flatrate-und-credits.pdf)
