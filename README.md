# mcef-runtime

Runtime assets for the MCEF out-of-process browser engine.

This repo hosts the **forked CEF native bundle** (with the CefAudioHandler JNI symbols for
audio capture) that the engine downloads on first run, SHA-256 pinned. See the engine
`CefNativeProvisioner`. Not meant for manual use.
