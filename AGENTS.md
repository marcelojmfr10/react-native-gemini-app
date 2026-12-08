# Expo HAS CHANGED

Read the exact versioned docs at https://docs.expo.dev/versions/v54.0.0/ before writing any code.

<!-- docs:arquitectura -->

# AGENTS.md — expo-gemini

Cliente móvil de Gemini: prompts, chat con historial e imágenes.

## Stack

- React 19.1.0
- React Native 0.81.5
- Expo 54.0.36
- TypeScript 5.9.2
- Zustand 5.0.15
- Expo Router 6.0.24
- Axios 1.20.0
- React Native Reanimated Carousel

## Comandos

Gestor de paquetes: `pnpm`.

| Comando | Ejecuta |
|---|---|
| `pnpm start` | `expo start` |
| `pnpm run reset-project` | `node ./scripts/reset-project.js` |
| `pnpm run android` | `expo start --android` |
| `pnpm run ios` | `expo start --ios` |
| `pnpm run web` | `expo start --web` |
| `pnpm run lint` | `expo lint` |

## Estructura

| Ruta | Contenido |
|---|---|
| `app/(chat)/` | basic-prompt, chat-history, image-generation |
| `actions/` | Llamadas al backend y selector de imágenes |
| `store/` | Zustand por funcionalidad |
| `components/` | chat, image-generation |
| `store/image-playground/` | Estado de generación de imágenes, estilo e imagen seleccionada |
| `actions/gemini/image-generation.action.ts` | Llamada de generación de imágenes |
| `actions/helpers/url-to-image-file.ts` | Convierte una URL generada en archivo para reenviarla |

## Arquitectura

- pantalla → store Zustand → action (streaming) → `Nest/Gemini/gemini-backend`.
- UI con UI Kitten.
- Generación de imágenes: `usePlaygroundStore` añade el estilo elegido al prompt, puede reutilizar una imagen previa como entrada y genera la siguiente para el carrusel.

## Convenciones

- Expo Router: rutas por archivos en `app/`, layouts en `_layout.tsx`.
- TypeScript; componentes funcionales.

## Precauciones

- Variables de entorno: `EXPO_PUBLIC_GEMINI_API_URL`. No versionar valores reales.

Más detalle en [README.md](./README.md).
