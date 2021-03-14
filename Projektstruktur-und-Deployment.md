## Projektstruktur

Die grundsätzliche Projektstruktur sieht wie folgt aus:

```bash
├───.github
│   └───workflows
├───android
│   ├───app
│   │   └───src
│   │       ├───debug
│   │       ├───main
│   │       │   ├───java
│   │       │   ├───kotlin
│   │       │   └───res
│   │       └───profile
│   └───gradle
│       └───wrapper
├───docs
│   └───design
├───ios
│   ├───Flutter
│   ├───Runner
│   ├───Runner.xcodeproj
│   └───Runner.xcworkspace
├───lib
│   ├───components
│   ├───models
│   ├───screens
│   ├───services
│   └───themes
├───test
└───web
    └───icons
```

Von Flutter als Quellen genutzt werden `lib/` und `test/` für Sourcecode und Tests. Die Ordnerstruktur innerhalb von `lib/` wird nach [diesem Prinzip](https://github.com/ConProgramming/flutter-example/tree/master/lib) aufgebaut und strukturiert.

## Deployment

Das Deployment wird für die verschiedenen Branches via Github Actions ausgeführt und unter [.github/workflows](https://github.com/astrutz/DartsDrill/tree/master/.github/workflows) definiert. 

### dev
Im Branch dev wird [subosito/flutter-action@v1](https://github.com/subosito/flutter-action) verwendet, um 
```yaml
- run: flutter config --enable-web
- run: flutter pub get
- run: flutter test
- run: flutter build web
``` 
auszuführen. Die Artefakte werden nicht gespeichert, es geht darum zu prüfen, dass bei jedem Commit ein stabiler Build entsteht.

### master
Im Branch master wird [subosito/flutter-action@v1](https://github.com/subosito/flutter-action) verwendet, um
```yaml
- run: flutter config --enable-web
- run: flutter pub get
- run: flutter test
- run: flutter build apk
- run: flutter build ios --release --no-codesign
- run: flutter build web
``` 
auszuführen. Daraufhin wird [crazy-max/ghaction-github-pages@v2](https://github.com/crazy-max/ghaction-github-pages) zum Deployment der Web-Version auf Github Pages in dem Repo [astrutz.github.io](https://github.com/astrutz/astrutz.github.io) im Branch gh-pages verwendet. Die Artefakte werden ansonsten nicht gespeichert. Die automatische Veröffentlichung eines neuen Release mit Artefakten beim PR in den master ist nicht umgesetzt, allerdings unter [Issue #67](../issues/67) eingeplant.