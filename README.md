# Car Rental Driver Verification sample for React Native TypeScript

> Confirm the driver's identity at handover against the booking.

**Engine:** React Native module, on device  
**Deployment:** Offline on device  
**Language:** TypeScript  
**SDK repo:** [Face-Recognition-SDK-ReactNative](https://github.com/FaceOnLive/Face-Recognition-SDK-ReactNative)

## Run it

1. Run `npm install`.
2. Link the `face-recognition-sdk` module as described in its README.
3. Run `npx react-native run-android` or `run-ios`.

## Troubleshooting

- **Activation fails.** Licenses are bound to the app ID or bundle ID. Check that the key was issued for this app.
- **UI freezes.** Run engine calls on a background thread, never the main thread.

## How it works

```
Camera  ->  App (TypeScript)  ->  FaceOnLive engine on device  ->  decision
```

The SDK does the biometric work on-premise. This project only moves data between the screen and the SDK and turns the result into a decision.

## Files

- `App.tsx`
- `src/useVerification.ts`
- `package.json`

## About the use case

Handover desks need a short check that matches the driver to the licence and booking photo before keys are released.

Released as-is for learning and integration testing. Version history for the engine lives in [Face-Recognition-SDK-ReactNative](https://github.com/FaceOnLive/Face-Recognition-SDK-ReactNative).
