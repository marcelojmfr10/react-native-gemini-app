# expo-gemini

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

## Arquitectura

- pantalla → store Zustand → action (streaming) → `Nest/Gemini/gemini-backend`.
- UI con UI Kitten.
- Generación de imágenes: `usePlaygroundStore` añade el estilo elegido al prompt, puede reutilizar una imagen previa como entrada y genera la siguiente para el carrusel.

### Estructura

| Ruta | Contenido |
|---|---|
| `app/(chat)/` | basic-prompt, chat-history, image-generation |
| `actions/` | Llamadas al backend y selector de imágenes |
| `store/` | Zustand por funcionalidad |
| `components/` | chat, image-generation |
| `store/image-playground/` | Estado de generación de imágenes, estilo e imagen seleccionada |
| `actions/gemini/image-generation.action.ts` | Llamada de generación de imágenes |
| `actions/helpers/url-to-image-file.ts` | Convierte una URL generada en archivo para reenviarla |

## Puesta en marcha

```bash
pnpm install
cp .env.template .env   # completar valores
pnpm start
```

### Variables de entorno

Definidas a partir de `.env.template`:

- `EXPO_PUBLIC_GEMINI_API_URL`

## Scripts

| Comando | Ejecuta |
|---|---|
| `pnpm start` | `expo start` |
| `pnpm run reset-project` | `node ./scripts/reset-project.js` |
| `pnpm run android` | `expo start --android` |
| `pnpm run ios` | `expo start --ios` |
| `pnpm run web` | `expo start --web` |
| `pnpm run lint` | `expo lint` |
