# reu-ui

[![CI](https://github.com/your-org/reu-ui/actions/workflows/ci.yml/badge.svg)](https://github.com/your-org/reu-ui/actions/workflows/ci.yml)
[![npm version](https://badge.fury.io/js/%40reu-ui%2Fcomponents.svg)](https://badge.fury.io/js/%40reu-ui%2Fcomponents)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**Beautiful, cross-platform animation components for React Native & the Web.**  
Built with [React Native Reanimated](https://docs.swmansion.com/react-native-reanimated/) and compatible with Expo, bare React Native, and Next.js (via `react-native-web`).

---

## Animations Included

| Component | Description |
|-----------|-------------|
| `FadeIn` | Fade an element in on mount |
| `SlideUp` | Slide + fade element up on mount |
| `Bounce` | Elastic scale-in on mount |
| `Shake` | Horizontal shake triggered by a prop |
| `Pulse` | Continuous opacity + scale pulse |
| `Parallax` | Scroll-linked parallax offset |

---

## Installation

### Expo (managed or bare workflow)

```bash
npx expo install @reu-ui/components react-native-reanimated
```

Add `react-native-reanimated/plugin` to your `babel.config.js`:

```js
module.exports = function(api) {
  api.cache(true);
  return {
    presets: ['babel-preset-expo'],
    plugins: ['react-native-reanimated/plugin'],
  };
};
```

### Bare React Native

```bash
npm install @reu-ui/components react-native-reanimated
# or
yarn add @reu-ui/components react-native-reanimated
```

Follow the [Reanimated installation guide](https://docs.swmansion.com/react-native-reanimated/docs/fundamentals/getting-started/) for iOS/Android linking.

### Next.js (via react-native-web)

```bash
npm install @reu-ui/components react-native-web react-native-reanimated
```

In `next.config.js`:

```js
const nextConfig = {
  transpilePackages: ['react-native', 'react-native-web', 'react-native-reanimated', '@reu-ui/components'],
  webpack(config) {
    config.resolve.alias['react-native$'] = 'react-native-web';
    return config;
  },
};
module.exports = nextConfig;
```

In `babel.config.js`:

```js
module.exports = {
  presets: ['next/babel'],
  plugins: ['react-native-reanimated/plugin'],
};
```

---

## Usage

### FadeIn

```tsx
import { FadeIn } from '@reu-ui/components';

export default function App() {
  return (
    <FadeIn duration={600} delay={200}>
      <Text>Hello, world!</Text>
    </FadeIn>
  );
}
```

### SlideUp

```tsx
import { SlideUp } from '@reu-ui/components';

<SlideUp distance={80} duration={500} delay={100}>
  <View style={styles.card}>
    <Text>Slides up on mount</Text>
  </View>
</SlideUp>
```

### Bounce

```tsx
import { Bounce } from '@reu-ui/components';

<Bounce delay={150}>
  <Image source={{ uri: '...' }} style={{ width: 100, height: 100 }} />
</Bounce>
```

### Shake

```tsx
import { Shake } from '@reu-ui/components';
import { useState } from 'react';

function LoginForm() {
  const [hasError, setHasError] = useState(false);

  return (
    <Shake trigger={hasError} intensity={10} duration={60}>
      <TextInput style={styles.input} />
    </Shake>
  );
}
```

### Pulse

```tsx
import { Pulse } from '@reu-ui/components';

<Pulse minOpacity={0.4} minScale={0.92} duration={900}>
  <View style={styles.badge}>
    <Text>Live</Text>
  </View>
</Pulse>
```

### Parallax

```tsx
import { Parallax } from '@reu-ui/components';
import Animated, { useSharedValue } from 'react-native-reanimated';

function HeroScreen() {
  const scrollOffset = useSharedValue(0);

  return (
    <Animated.ScrollView
      onScroll={(e) => { scrollOffset.value = e.nativeEvent.contentOffset.y; }}
      scrollEventThrottle={16}
    >
      <Parallax scrollOffset={scrollOffset} height={300} speed={0.4}>
        <Image source={heroImage} style={{ width: '100%', height: '100%' }} />
      </Parallax>
      <View style={styles.content}>
        <Text>Content below parallax</Text>
      </View>
    </Animated.ScrollView>
  );
}
```

---

## Props Reference

### FadeIn

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `children` | `ReactNode` | — | Content to animate |
| `duration` | `number` | `500` | Animation duration in ms |
| `delay` | `number` | `0` | Delay before animating in ms |
| `style` | `ViewStyle` | — | Additional styles |

### SlideUp

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `children` | `ReactNode` | — | Content to animate |
| `distance` | `number` | `60` | Starting offset in pixels |
| `duration` | `number` | `500` | Animation duration in ms |
| `delay` | `number` | `0` | Delay before animating in ms |
| `style` | `ViewStyle` | — | Additional styles |

### Bounce

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `children` | `ReactNode` | — | Content to animate |
| `delay` | `number` | `0` | Delay before animating in ms |
| `style` | `ViewStyle` | — | Additional styles |

### Shake

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `children` | `ReactNode` | — | Content to animate |
| `trigger` | `boolean` | `false` | Set to `true` to trigger shake |
| `intensity` | `number` | `8` | Shake distance in pixels |
| `duration` | `number` | `60` | Per-step duration in ms |
| `style` | `ViewStyle` | — | Additional styles |

### Pulse

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `children` | `ReactNode` | — | Content to animate |
| `minOpacity` | `number` | `0.5` | Minimum opacity in the pulse cycle |
| `minScale` | `number` | `0.95` | Minimum scale in the pulse cycle |
| `duration` | `number` | `800` | Half-cycle duration in ms |
| `style` | `ViewStyle` | — | Additional styles |

### Parallax

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `children` | `ReactNode` | — | Content to show with parallax |
| `scrollOffset` | `SharedValue<number>` | — | Reanimated shared value from scroll |
| `height` | `number` | `300` | Container height in pixels |
| `speed` | `number` | `0.4` | Parallax speed factor (0–1) |
| `style` | `ViewStyle` | — | Additional styles |

---

## Development

This is a [Turborepo](https://turbo.build) monorepo.

```bash
# Clone the repo
git clone https://github.com/your-org/reu-ui.git
cd reu-ui

# Install dependencies
pnpm install

# Start the web showcase
pnpm dev

# Build the component library
pnpm build --filter=@reu-ui/components

# Type-check everything
pnpm typecheck
```

### Project Structure

```
reu-ui/
├── apps/
│   └── web/               # Next.js 14 docs/showcase site
├── packages/
│   └── components/        # @reu-ui/components (publishable)
├── .changeset/
├── .github/workflows/
├── turbo.json
└── package.json
```

### Publishing

This project uses [Changesets](https://github.com/changesets/changesets) for versioning and publishing.

```bash
# Create a changeset
pnpm changeset

# Version packages
pnpm changeset version

# Publish (CI does this automatically on merge to main)
pnpm release
```

---

## License

MIT © reu-ui contributors
