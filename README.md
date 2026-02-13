# Simple TODO App con Widgets 📱

Una aplicación TODO desarrollada con [Expo](https://expo.dev) y React Native que incluye soporte para widgets nativos en iOS y Android.

## ✨ Características

- Aplicación TODO completamente funcional
- Widgets nativos para iOS y Android
- Interfaz moderna con Expo Router
- Soporte multiplataforma (iOS, Android, Web)
- Tipado con TypeScript

## 🚀 Instalación de Dependencias

### Requisitos previos
- Node.js 18+ instalado
- Bun package manager (se instala automáticamente si es necesario)

### Pasos de instalación

1. **Instala las dependencias del proyecto:**

   ```bash
   npm install
   ```

   O si prefieres usar Bun:

   ```bash
   bun install
   ```

2. **Genera los archivos nativos (Android e iOS):**

   ```bash
   bun prewidget
   ```

   Este comando crea los directorios nativos necesarios y configura los widgets.

## 🎯 Iniciar el Programa

Elige la plataforma donde quieres ejecutar la aplicación:

### iOS
```bash
npm run ios
```

O con Bun:
```bash
bun ios
```

### Android
```bash
npm run android
```

O con Bun:
```bash
bun android
```

### Web
```bash
npm run web
```

O con Bun:
```bash
bun web
```

### Desarrollo general
```bash
npx expo start
```

En la salida encontrarás opciones para:
- Abrir en un dispositivo físico
- Abrir en el emulador de Android
- Abrir en el simulador de iOS
- Abrir en Expo Go

## 📝 Desarrollo

Modifica los archivos dentro del directorio **app** para desarrollar tu aplicación. Este proyecto utiliza [file-based routing](https://docs.expo.dev/router/introduction).

## 🔄 Resetear el Proyecto

Si necesitas empezar de cero en la carpeta app:

```bash
npm run reset-project
```

## 📚 Recursos

- [Documentación de Expo](https://docs.expo.dev/)
- [Expo Router](https://docs.expo.dev/router/introduction/)
- [React Native](https://reactnative.dev/)
- [TypeScript](https://www.typescriptlang.org/)

## 🤝 Comunidad

- [Expo en GitHub](https://github.com/expo/expo)
- [Comunidad Discord de Expo](https://chat.expo.dev)
