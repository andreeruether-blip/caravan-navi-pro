# Development Guide

## Lokale Entwicklung

### Voraussetzungen

- Node.js 16+
- npm oder yarn
- Expo CLI: `npm install -g expo-cli`
- Ein Smartphone oder Emulator/Simulator

### Installation

```bash
# Repository klonen
git clone https://github.com/andreeruether-blip/caravan-navi-pro.git
cd caravan-navi-pro

# Abhängigkeiten installieren
npm install

# Expo starten
npx expo start
```

## Entwicklungs-Server

```bash
# Web-Version
npm run web

# Android Emulator
npm run android

# iOS Simulator (nur macOS)
npm run ios

# Physisches Gerät
# Expo App auf Smartphone installieren und QR-Code scannen
npx expo start
```

## Projektstruktur

```
caravan-navi-pro/
├── src/
│   ├── components/
│   │   ├── CaravanNaviApp.jsx          # Hauptkomponente
│   │   ├── Map/
│   │   │   └── MapContainer.jsx        # Kartenkomponente
│   │   └── Navigation/
│   │       └── RouteOptimizer.jsx      # Routing-Logik
│   ├── screens/
│   │   ├── HomeScreen.jsx
│   │   ├── NavigationScreen.jsx
│   │   └── SettingsScreen.jsx
│   ├── hooks/
│   │   ├── useLocation.js              # GPS-Hook
│   │   ├── useRoute.js                 # Routing-Hook
│   │   └── useNavigation.js            # Navigation-Hook
│   ├── utils/
│   │   ├── helpers.js
│   │   ├── constants.js
│   │   └── logger.js
│   └── assets/
│       ├── icons/
│       └── images/
├── app.json                             # Expo-Konfiguration
├── eas.json                             # EAS Build-Config
├── package.json
├── babel.config.js
└── README.md
```

## Code Style

### ESLint & Prettier

```bash
# Linting
npm run lint

# Auto-formatieren
npm run format
```

### Naming Conventions

- **Components**: `PascalCase.jsx` (z.B., `NavigationScreen.jsx`)
- **Hooks**: `useHookName.js` (z.B., `useLocation.js`)
- **Utils**: `camelCase.js` (z.B., `helpers.js`)
- **Constants**: `CONSTANT_NAME`

### React Best Practices

```javascript
// ✓ Gut: Funktionale Komponenten mit Hooks
import React, { useState, useEffect } from 'react'

export default function NavigationScreen() {
  const [location, setLocation] = useState(null)
  
  useEffect(() => {
    // Logik hier
  }, [])
  
  return <div>Navigation</div>
}

// ✗ Schlecht: Klassen-Komponenten (veraltet)
class NavigationScreen extends React.Component { ... }
```

## API Integration

### Location Service

```javascript
import * as Location from 'expo-location'

const getLocation = async () => {
  const { status } = await Location.requestForegroundPermissionsAsync()
  if (status !== 'granted') {
    return null
  }
  
  const location = await Location.getCurrentPositionAsync()
  return location
}
```

### Navigation Stack

```javascript
import { NavigationContainer } from '@react-navigation/native'
import { createNativeStackNavigator } from '@react-navigation/native-stack'

const Stack = createNativeStackNavigator()

export default function RootNavigator() {
  return (
    <NavigationContainer>
      <Stack.Navigator>
        <Stack.Screen name="Home" component={HomeScreen} />
        <Stack.Screen name="Navigation" component={NavigationScreen} />
      </Stack.Navigator>
    </NavigationContainer>
  )
}
```

## Debugging

### Console Logging

```javascript
// In Expo
console.log('Debug message')
console.warn('Warning message')
console.error('Error message')
```

### Expo DevTools

- Shake-Geste auf Gerät: Öffnet Expo Menu
- Remote Debugging verfügbar
- Network Inspector für API-Calls

## Testing

```bash
# Unit Tests
npm test

# Alle Tests
npm run test:all

# Coverage Report
npm run test:coverage
```

## Builds

### Local Preview

```bash
# Android APK Preview
eas build -p android --local

# iOS IPA Preview
eas build -p ios --local
```

### Production Build

```bash
# Android
npm run build:android

# iOS
npm run build:ios

# Status prüfen
eas build:list
```

## Troubleshooting

### Cache leeren

```bash
# Expo Cache
npx expo start -c

# npm Cache
npm cache clean --force
rm -rf node_modules
npm install
```

### Port bereits in Verwendung

```bash
# Anderen Port benutzen
npx expo start --port 8081
```

### Permissions Issues

```bash
# Android Permissions (in app.json)
"android": {
  "permissions": [
    "ACCESS_FINE_LOCATION",
    "ACCESS_COARSE_LOCATION"
  ]
}
```

## Ressourcen

- [Expo Dokumentation](https://docs.expo.dev/)
- [React Native Doku](https://reactnative.dev/)
- [MapLibre Docs](https://maplibre.org/)
- [React Navigation](https://reactnavigation.org/)

## Support

Fragen oder Probleme? 
- Issues auf GitHub erstellen
- GitHub Discussions nutzen
- PR-Reviews beitreten
