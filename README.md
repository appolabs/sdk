# @appolabs/sdk

Your website runs inside the Appo app on iPhone and Android. This package lets
its JavaScript use the phone: push notifications, Face ID and fingerprint,
camera, location, haptics, storage, the share sheet, network status, device
information and NFC. No Swift or Kotlin.

Outside the app, in a normal browser, every call falls back to browser
behaviour or a safe default, so the same code serves both.

> To create the app and publish it, use the CLI,
> [`@appolabs/appo`](https://www.npmjs.com/package/@appolabs/appo), or connect
> your AI agent with `npx @appolabs/appo mcp`. Docs: <https://goappo.io/docs>.

## Installation

```bash
npm install @appolabs/sdk
```

```bash
pnpm add @appolabs/sdk
```

```bash
yarn add @appolabs/sdk
```

Or load the browser build with a script tag. It sets `window.appo` on load and
exposes the module exports as `window.Appo`:

```html
<script src="https://unpkg.com/@appolabs/sdk/dist/index.global.js"></script>
```

## Quick start

```typescript
import { getAppo } from '@appolabs/sdk';

const appo = getAppo();

if (appo.isNative) {
  const status = await appo.push.requestPermission();
  if (status === 'granted') {
    const token = await appo.push.getToken();
  }
}
```

## Initialization

Importing the package in a browser creates one instance and attaches it to
`window.appo`. `getAppo()` and `initAppo()` both return that instance and
create it if it is missing.

```typescript
import { getAppo, initAppo } from '@appolabs/sdk';

const appo = getAppo();   // the instance, created on first use
const same = initAppo();  // same instance; also attaches it to window.appo
```

Both throw when there is no `window`, as during server-side rendering. Call them
in code that runs in the browser.

`isNative` is `true` inside the Appo app and `false` in a browser:

```typescript
const appo = getAppo();
console.log(appo.isNative);  // true inside the Appo app, false in a browser
console.log(appo.version);   // SDK version string
```

## Native permissions

A new Appo app requests no optional native permissions, so it never ships a
capability it does not use. Turn on the ones your code needs, for example with
the CLI:

```bash
npx @appolabs/appo apps update <id> --permission camera=on --permission nfc=on
```

The permissions you can turn on are `camera`, `microphone`, `nfc` and
`tracking`.

## API reference

### Push notifications

```typescript
interface PushApi {
  requestPermission(): Promise<PermissionStatus>;
  getToken(): Promise<string | null>;
  onMessage(callback: (message: PushMessage) => void): () => void;
  onResponse(callback: (response: PushResponse) => void): () => void;
}
```

Request permission and read the push token:

```typescript
const status = await appo.push.requestPermission();
// status: 'granted' | 'denied' | 'undetermined'

if (status === 'granted') {
  const token = await appo.push.getToken();
  // token: string | null
}
```

Listen for notifications that arrive while the app is open:

```typescript
const unsubscribe = appo.push.onMessage((message) => {
  console.log(message.title, message.body, message.data);
});

// Later: stop listening
unsubscribe();
```

Listen for taps on a notification:

```typescript
const unsubscribe = appo.push.onResponse((response) => {
  console.log(response.title, response.body, response.actionIdentifier);
});
```

### Biometrics

```typescript
interface BiometricsApi {
  isAvailable(): Promise<boolean>;
  authenticate(reason: string): Promise<boolean>;
}
```

```typescript
const available = await appo.biometrics.isAvailable();
if (available) {
  const success = await appo.biometrics.authenticate('Confirm your identity');
}
```

### Camera

```typescript
interface CameraApi {
  requestPermission(): Promise<PermissionStatus>;
  takePicture(): Promise<CameraResult>;
}
```

```typescript
const status = await appo.camera.requestPermission();
if (status === 'granted') {
  const result = await appo.camera.takePicture();
  // result: { uri: string, base64?: string, width: number, height: number }
}
```

Needs the `camera` permission turned on for the app.

### Location

```typescript
interface LocationApi {
  requestPermission(): Promise<PermissionStatus>;
  getCurrentPosition(): Promise<Position>;
}
```

```typescript
const status = await appo.location.requestPermission();
if (status === 'granted') {
  const position = await appo.location.getCurrentPosition();
  // position: { latitude, longitude, altitude?, accuracy?, timestamp }
}
```

### Haptics

```typescript
interface HapticsApi {
  impact(style: HapticImpactStyle): void;
  notification(type: HapticNotificationType): void;
}
```

```typescript
appo.haptics.impact('light');         // 'light' | 'medium' | 'heavy'
appo.haptics.notification('success'); // 'success' | 'warning' | 'error'
```

Haptics calls return immediately and expect no answer from the app.

### Storage

```typescript
interface StorageApi {
  get(key: string): Promise<string | null>;
  set(key: string, value: string): Promise<void>;
  delete(key: string): Promise<void>;
}
```

```typescript
await appo.storage.set('auth_token', 'abc123');
const token = await appo.storage.get('auth_token');
await appo.storage.delete('auth_token');
```

### Share

```typescript
interface ShareApi {
  open(options: ShareOptions): Promise<ShareResult>;
}
```

```typescript
const result = await appo.share.open({
  title: 'Check this out',
  message: 'Content to share',
  url: 'https://example.com',
});
// result: { success: boolean, action?: string }
```

### Network

```typescript
interface NetworkApi {
  getStatus(): Promise<NetworkStatus>;
  onChange(callback: (status: NetworkStatus) => void): () => void;
}
```

```typescript
const status = await appo.network.getStatus();
// status: { isConnected: boolean, type: 'wifi' | 'cellular' | 'none' | 'unknown' }

const unsubscribe = appo.network.onChange((status) => {
  console.log('Network changed:', status.isConnected, status.type);
});
```

### Device

```typescript
interface DeviceApi {
  getInfo(): Promise<DeviceInfo>;
}
```

```typescript
const info = await appo.device.getInfo();
// info: { platform, osVersion, appVersion, deviceId, deviceName, isTablet }
```

### NFC

```typescript
interface NfcApi {
  isAvailable(): Promise<boolean>;
  readTag(options?: NfcReadOptions): Promise<NfcTag>;
  writeTag(records: NdefRecord[], options?: NfcWriteOptions): Promise<void>;
  onTag(callback: (tag: NfcTag) => void): () => void;
}
```

NFC needs a phone with NFC and the `nfc` permission turned on for the app.

Check support and read a tag:

```typescript
const available = await appo.nfc.isAvailable();
if (available) {
  const tag = await appo.nfc.readTag({ alertMessage: 'Hold your phone near the tag' });
  // tag: { id?: string, records: NdefRecord[], writable?: boolean }
  for (const record of tag.records) {
    if (record.kind === 'uri') console.log(record.uri);
    if (record.kind === 'text') console.log(record.text);
  }
}
```

`NfcReadOptions` takes `alertMessage` and `invalidateAfterFirstRead`;
`NfcWriteOptions` takes `alertMessage`.

Write NDEF records to a tag:

```typescript
await appo.nfc.writeTag([
  { kind: 'text', text: 'Hello NFC', languageCode: 'en' },
  { kind: 'uri', uri: 'https://example.com' },
  { kind: 'mime', mimeType: 'application/json', data: 'eyJvayI6dHJ1ZX0=' }, // data is base64
]);
```

Listen for tags the phone discovers on its own (Android only; iOS has no
background NFC):

```typescript
const unsubscribe = appo.nfc.onTag((tag) => {
  console.log('Tag discovered:', tag.id);
});

// Later: stop listening
unsubscribe();
```

## Error handling

Inside the app, a call that reaches the native layer and fails rejects with an
`AppoError`:

```typescript
import { AppoError, AppoErrorCode } from '@appolabs/sdk';

try {
  const token = await appo.push.getToken();
} catch (error) {
  if (error instanceof AppoError) {
    if (error.code === AppoErrorCode.TIMEOUT) {
      // The app did not answer within 30 seconds
    }
    if (error.code === AppoErrorCode.NATIVE_ERROR) {
      // The app answered with an error
    }
    console.log(error.message, error.detail); // detail: the message type, e.g. 'push.getToken'
  }
}
```

`AppoError` extends `Error`, so existing `catch` blocks keep working.

```typescript
class AppoError extends Error {
  readonly code: AppoErrorCode;
  readonly detail?: string;
}

enum AppoErrorCode {
  NOT_NATIVE = 'NOT_NATIVE',
  TIMEOUT = 'TIMEOUT',
  NATIVE_ERROR = 'NATIVE_ERROR',
  BRIDGE_UNAVAILABLE = 'BRIDGE_UNAVAILABLE',
}
```

In a browser, the feature APIs do not reach the bridge: they return the
fallbacks below, and four methods throw a plain `Error` instead
(`camera.takePicture`, `location.getCurrentPosition`, `nfc.readTag`,
`nfc.writeTag`). `NOT_NATIVE` and `BRIDGE_UNAVAILABLE` are defined in the enum,
but the feature APIs do not throw them.

## Logging

The SDK writes nothing to the console by default. Use `setLogger` to observe
bridge activity:

```typescript
import { setLogger } from '@appolabs/sdk';

setLogger((level, message, data) => {
  // level: 'debug' | 'warn' | 'error'
  console.log(`[appo:${level}]`, message, data);
});

// Turn logging off
setLogger(null);
```

The logger receives sent messages, responses, timeouts and parse failures. Log
data carries message types and ids, never payloads, so nothing sensitive leaks
into it.

## Browser fallbacks

Outside the Appo app:

| Feature | Method | Fallback |
|---------|--------|----------|
| Push | `requestPermission()` | Returns `'denied'` |
| Push | `getToken()` | Returns `null` |
| Push | `onMessage()` / `onResponse()` | Registers the listener; it never fires |
| Biometrics | `isAvailable()` | Returns `false` |
| Biometrics | `authenticate()` | Returns `false` |
| Camera | `requestPermission()` | Returns `'denied'` |
| Camera | `takePicture()` | Throws `Error('Camera not available outside native environment')` |
| Location | `requestPermission()` | Returns `'denied'` |
| Location | `getCurrentPosition()` | Throws `Error('Location not available outside native environment')` |
| Haptics | `impact()` / `notification()` | Does nothing |
| Storage | `get()` / `set()` / `delete()` | Uses `localStorage` |
| Share | `open()` | Uses `navigator.share` when available (`{ success: true }`, or `{ success: false }` if cancelled); otherwise `{ success: false }` |
| Network | `getStatus()` | Returns `{ isConnected: navigator.onLine, type: 'unknown' }` |
| Network | `onChange()` | Follows the browser `online` / `offline` events (`type: 'none'` when offline) |
| Device | `getInfo()` | Built from the user agent: `platform` is `'ios'` on iPhone, iPad and iPod and `'android'` otherwise, `osVersion: 'web'`, `deviceId: 'web-browser'` |
| NFC | `isAvailable()` | Returns `false` |
| NFC | `readTag()` / `writeTag()` | Throws `Error('NFC not available outside native environment')` |
| NFC | `onTag()` | Registers the listener; it never fires |

## TypeScript

All types are exported:

```typescript
import type {
  // Core
  Appo,
  PermissionStatus,

  // Push
  PushApi,
  PushMessage,
  PushResponse,

  // Camera
  CameraApi,
  CameraResult,

  // Location
  LocationApi,
  Position,

  // Haptics
  HapticsApi,
  HapticImpactStyle,
  HapticNotificationType,

  // Storage
  StorageApi,

  // Share
  ShareApi,
  ShareOptions,
  ShareResult,

  // Network
  NetworkApi,
  NetworkStatus,

  // Device
  DeviceApi,
  DeviceInfo,

  // Biometrics
  BiometricsApi,

  // NFC
  NfcApi,
  NfcTag,
  NdefRecord,
  NfcReadOptions,
  NfcWriteOptions,

  // Bridge
  BridgeResponse,
  BridgeEvent,

  // Logging
  AppoLogLevel,
  AppoLogger,
} from '@appolabs/sdk';

// Value exports
import {
  getAppo,
  initAppo,
  setLogger,
  AppoError,
  AppoErrorCode,
  isBridgeResponse,
  isBridgeEvent,
  VERSION,
} from '@appolabs/sdk';
```

## Bridge protocol

The SDK talks to the app through `window.ReactNativeWebView.postMessage()` and
listens for answers on the window `message` event. Each request carries an id
in the form `msg_{timestamp}_{counter}`, and the answer carries the same id.

Request, from the site to the app:

```json
{ "id": "msg_1234567890_1", "type": "push.requestPermission", "payload": {} }
```

Response, from the app to the site:

```json
{ "id": "msg_1234567890_1", "success": true, "data": "granted" }
```

Event, from the app to the site, with no id:

```json
{ "event": "push.message", "data": { "title": "Hello", "body": "World" } }
```

The events are `push.message` (`push.onMessage`), `push.response`
(`push.onResponse`), `network.change` (`network.onChange`) and `nfc.tag`
(`nfc.onTag`). A request without an answer rejects after 30 seconds with
`TIMEOUT`.

## Development

```bash
pnpm lint && pnpm typecheck && pnpm test && pnpm build
```

Every push to `master` publishes a new version to npm, with provenance; the
release workflow bumps the patch version when the current one is already
tagged. A push that changes only `website/`, the source of the docs at
<https://goappo.io/docs>, does not publish.

## License

MIT, see [LICENSE](LICENSE).
