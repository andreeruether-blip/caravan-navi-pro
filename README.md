# Caravan Navi Pro

Navigation speziell für Wohnwagen und Anhänger - React Native + Expo Version

## Features

- 🗺️ **Live MapLibre Navigation** - GPS-basierte Navigation mit Echtzeit-Verkehrsinformationen
- 🚐 **Gespann-Routing** - Intelligente Routenberechnung für Wohnwagen und Anhänger
- ⚠️ **Hinderniserkennung**
  - Niedrige Brücken vermeiden
  - Enge Straßen vermeiden
  - Steile Passagen vermeiden
- ⛽ **Tankstellen-Finder** - Spezielle Tankstellen für Gespanne entlang der Route
- 🏕️ **Campingplatz-Integration** - Verfügbare Campingplätze mit Entfernung zur Route
- 📊 **Steigungsanalyse** - Warnungen bei kritischen Steigungen
- 📵 **Offline-Karten** - Navigation ohne Internetverbindung möglich

## Installation

### Voraussetzungen

- Node.js 16+
- npm oder yarn
- Expo CLI: `npm install -g expo-cli`
- EAS CLI für Builds: `npm install -g eas-cli`

### Setup

```bash
# Repository klonen
git clone https://github.com/andreeruether-blip/caravan-navi-pro.git
cd caravan-navi-pro

# Abhängigkeiten installieren
npm install

# Entwicklungsserver starten
npx expo start
```

## Build

### Android APK

```bash
eas build -p android
```

### iOS IPA

```bash
eas build -p ios
```

## Benötigte Pakete

```json
{
  "expo-location": "latest",
  "react-native-maps": "latest",
  "maplibre-react-native": "latest",
  "react-native-tts": "latest",
  "react-native-reanimated": "latest",
  "@react-navigation/native": "latest",
  "@react-navigation/native-stack": "latest"
}
```

## Projektstruktur

```
caravan-navi-pro/
├── src/
│   ├── components/
│   │   ├── CaravanNaviApp.jsx
│   │   ├── Map/
│   │   └── Navigation/
│   ├── screens/
│   ├── hooks/
│   └── utils/
├── assets/
├── app.json
├── eas.json
├── package.json
└── README.md
```

## Nutzung

1. **Modus wählen**: Zwischen PKW und PKW + Wohnwagen wechseln
2. **Route eingeben**: Distanz in km festlegen
3. **Geschwindigkeit anpassen**: Bei Wohnwagen-Modus zwischen 80 und 100 km/h wählen
4. **Routing-Optionen**: Hindernisse auswählen, die vermieden werden sollen
5. **Navigation starten**: Route mit live Verkehrsinformationen folgen

## Lizenz

MIT

## Autor

Caravan Navi Pro - 2026
