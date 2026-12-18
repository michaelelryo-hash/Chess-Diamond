# Chess Diamond — Android starter project

This is an early offline Android WebView scaffold with a local chessboard UI and a custom-position editor.

## Important status
This is **not a finished chess app or APK**. The current prototype does not yet implement legal chess rules or a functioning chess bot. The ELO control is only a UI setting. Do not treat it as a playable chess engine.

## Build
Open this folder as a Gradle Android project in an Android IDE that supports Gradle builds. Build the `app` debug variant to produce an installable debug APK. The first Gradle build may need internet access to download Android Gradle Plugin components; gameplay assets are loaded locally from `app/src/main/assets`.

## Planned next implementation
1. Integrate a properly licensed offline chess rules library.
2. Integrate a locally bundled Stockfish Android/ WASM engine and verify offline operation.
3. Implement calibrated strength limiting for bot ELO settings.
4. Add move history, check/checkmate, castling, en passant, promotion, and save/load positions.
5. Add the character-bot profiles as original style presets, not official impersonations.
6. Test orientation, memory use, and engine performance on target Android devices.

## Licensing
Review and include the license notices for every third-party library and engine bundled in later versions. Stockfish is GPL-licensed; distribution must comply with its license and source-code obligations.
