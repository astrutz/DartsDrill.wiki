## Technologien

Als übergreifende Sprache wird [Flutter](https://flutter.dev/) verwendet. Flutter bietet die Möglichkeit cross-plattform zu entwickeln anhand der selben Codebasis. Der Build selbst wird durch [Dart](https://dart.dev/) realisiert, welches zwischen Dev-Builds und Production-Builds unterscheidet.

### Frontend-Framework
Basis für das Design ist [Material](https://material.io/develop/flutter), welches voll mit Flutter integriert werden kann. Theming erfolgt in Meilenstein 3.

### Server
Die Sprache des Servers ist Node.js, wahrscheinlich auf einem Lightsail-Server oder innerhalb einer anderen AWS/Firebase/Azure Umgebung. Da der Server erst in Meilenstein 5 kommt, wird die Entscheidung dann (mit mehr Flutter-Erfahrung) getroffen.

## Infrastruktur

### Branch-Struktur
Solange das Projekt allein entwickelt wird, ist der [vollständige Gitflow](https://www.gitflow.com/) zu umfangreich. Daher wird er vereinfacht, sodass der Master-Branch den aktuellen Abschluss eines Meilensteins (stable) beinhaltet und der Dev-Branch als Standard-Branch für die Entwicklung gilt. Wenn nötig wird noch ein Hotfix-Branch hinzugenommen, der dann nachträglich in den dev und den master gemerged wird. Ein Merge wird nur per PR erlaubt.

### Continous Build

### Testing

### Continous Deployment
