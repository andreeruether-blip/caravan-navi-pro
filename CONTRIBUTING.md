# Contributing zu Caravan Navi Pro

Wir freuen uns über deine Beiträge! Hier sind die Richtlinien für die Teilnahme an diesem Projekt.

## Code of Conduct

- Respekt und Höflichkeit
- Konstruktives Feedback
- Offenheit für unterschiedliche Meinungen
- Keine Diskriminierung

## Wie man beiträgt

### 1. Issues erstellen

Bevor du Code schreibst, erstelle ein Issue für:
- Bug Reports
- Feature Requests
- Verbesserungsvorschläge

**Issue Template:**
```
## Beschreibung
[Kurze Beschreibung]

## Erwartetes Verhalten
[Was sollte passieren]

## Aktuelles Verhalten
[Was passiert derzeit]

## Schritte zum Reproduzieren
1. ...
2. ...
3. ...

## System
- OS: [z.B. macOS 13.0]
- Node: [z.B. 18.0.0]
- NPM: [z.B. 9.0.0]
```

### 2. Fork & Branch

```bash
# Repo forken
git clone https://github.com/dein-username/caravan-navi-pro.git
cd caravan-navi-pro

# Branch erstellen
git checkout -b feature/deine-funktion
# oder
git checkout -b fix/dein-bugfix
```

### 3. Code schreiben

- Folge dem bestehenden Code-Stil
- ESLint & Prettier verwenden
- Aussagekräftige Variablen- und Funktionsnamen
- Kommentare für komplexe Logik

```bash
# Formatieren
npm run format

# Linting
npm run lint
```

### 4. Commits

```bash
# Aussagekräftige Commit-Nachrichten
git commit -am "feat: Neue Navigationsfunktion hinzugefügt"
git commit -am "fix: Bug in Routenberechnung behoben"
git commit -am "docs: README aktualisiert"
```

**Commit-Typen:**
- `feat`: Neue Funktion
- `fix`: Bugfix
- `docs`: Dokumentation
- `style`: Code-Stil
- `refactor`: Code-Umstrukturierung
- `test`: Tests hinzufügen

### 5. Push & Pull Request

```bash
# Code pushen
git push origin feature/deine-funktion

# Pull Request erstellen auf GitHub
```

**PR-Template:**
```
## Beschreibung
[Was ändert sich?]

## Typ
- [ ] Feature
- [ ] Bugfix
- [ ] Dokumentation

## Related Issues
Fixes #123

## Testing
- [ ] Lokal getestet
- [ ] Neue Tests hinzugefügt
- [ ] Alle Tests bestehen

## Checkliste
- [ ] Code ist formatiert
- [ ] ESLint hat keine Fehler
- [ ] Commits sind aussagekräftig
```

## Code-Stil

### JavaScript/React

```javascript
// ✓ Gut
const calculateRoute = (distance, speed) => {
  const hours = Math.floor(distance / speed)
  return hours
}

// ✗ Schlecht
const calc = (d, s) => {
  return Math.floor(d / s)
}
```

### Component Naming

```javascript
// ✓ Gut
export default function NavigationScreen() {}

// ✗ Schlecht
export default function nav() {}
```

### Datei-Struktur

- Components: `PascalCase.jsx`
- Hooks: `useHookName.js`
- Utils: `utilName.js`
- Constants: `CONSTANT_NAME`

## Projekt-Setup für Contributer

```bash
# Abhängigkeiten
npm install

# Development Server
npx expo start

# Code formatieren & linten
npm run format
npm run lint

# Tests
npm test
```

## Hilfreiche Ressourcen

- [Expo Dokumentation](https://docs.expo.dev/)
- [React Native Doku](https://reactnative.dev/)
- [MapLibre Docs](https://maplibre.org/)
- [Git Workflow](https://guides.github.com/introduction/flow/)

## Fragen?

- Diskussionen: GitHub Discussions
- Issues: Stelle eine Frage in einem Issue
- Email: [Bei Bedarf hinzufügen]

Danke für deine Beiträge! 🚐
