# Flappy Bird Style Game (React Native)

A Flappy Bird style 2D mobile game built with React Native, Expo and React Native Skia. It is a personal project to explore real-time game development in React Native.

![Gameplay screenshots](docs/preview.png)

## How to play

- Tap the screen to make the bird jump.
- Fly through the gap between the pipes to score a point.
- Hitting a pipe, the ground or the top of the screen ends the game.
- Tap again to restart.

## Features

- Gravity and jump physics
- Bird rotation based on its speed
- Moving pipes at random heights
- Collision detection for pipes and ground
- Live score and tap to restart

## Tech

- [React Native](https://reactnative.dev) 0.74 with [Expo](https://expo.dev) SDK 51 and Expo Router
- [React Native Skia](https://shopify.github.io/react-native-skia/) for drawing
- [Reanimated](https://docs.swmansion.com/react-native-reanimated/) for the game loop and animations
- [Gesture Handler](https://docs.swmansion.com/react-native-gesture-handler/) for touch input

The game code is in [`app/index.js`](app/index.js).

## Run it locally

You need Node.js, Yarn, and Android Studio or Xcode.

```bash
git clone https://github.com/wajahat9876/flappy-bird.git
cd flappy-bird
yarn install
npx expo run:android   # or: npx expo run:ios
```

## Note

This is a learning project inspired by the original Flappy Bird and is not affiliated with it.
