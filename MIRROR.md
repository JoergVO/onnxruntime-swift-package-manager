# Craftbeees-Mirror von microsoft/onnxruntime-swift-package-manager

Dies ist ein **unveränderter Spiegel** von `microsoft/onnxruntime-swift-package-manager` (MIT, Lizenz in `LICENSE`),
Stand Tag **1.24.2** = Commit **`b7fb7f7dea8a2469e6335d95a61b8f36d0dc83b2`** ("Update ORT to 1.24.2 (#43)").
Die komplette Git-Historie des Originals ist enthalten; darauf liegt genau **ein** zusätzlicher Commit (Tag `1.24.2-cb.1`).

## Warum
Microsoft hat das Repository und `download.onnxruntime.ai` (Ziel der Binär-Zips) im November 2026 offline genommen.
Craftbeees braucht ONNX Runtime für das Wake Word "Hey Beea" und pinnt deshalb eine Kopie unter eigener Kontrolle.

## Was gegenüber dem Original geändert ist (nur `Package.swift`)
1. Die URL des Binär-Targets `onnxruntime` zeigt auf das Release-Asset dieses Repos (`1.24.2-cb.1`).
   Die **Prüfsumme ist die originale** aus Microsofts `Package.swift`: `f7100a992d2a8135168c8afd831e6a58b465349101982aa58b3e11d36e600b54`.
2. Das Produkt `onnxruntime_extensions` samt Targets und Tests wurde entfernt (wird nicht benutzt; Zip nicht verifiziert).
Alles andere (Wrapper-Quellcode in `objectivec/`) ist byte-identisch mit dem Original-Commit. Prüfen: `git diff 1.24.2 1.24.2-cb.1`.

## Herkunft der Prüfsumme (unabhängig bestätigt, 2026-12-09)
| Quelle | Ergebnis |
|---|---|
| Lokaler Original-Checkout (Xcode/SwiftPM, HEAD `b7fb7f7` = Tag 1.24.2), `Package.swift` | `f7100a99…600b54` |
| `workspace-state.json` von SwiftPM (Download von `download.onnxruntime.ai`, von SwiftPM gegen die Prüfsumme geprüft) | `f7100a99…600b54` |
| Fork `dominionapps/onnxruntime-swift-package-manager`, Tag 1.24.2 = `b7fb7f7…` | `f7100a99…600b54` |
| Zip aus dem Release von `botforge-pro/…` (heruntergeladen, `shasum -a 256`) | `f7100a99…600b54` |
| Dateiweiser Hash-Vergleich (43 Dateien) des entpackten Zips mit dem von SwiftPM ursprünglich geladenen `onnxruntime.xcframework` | identisch |
**Abweichend und NICHT zu verwenden:** `tarekgabarin/…` (Binär-Prüfsumme `2dcefe0f…`, Tag zeigt auf anderen Commit), `botforge-pro/…` (Tag zeigt auf anderen Commit; Zip ist aber byte-identisch).

## Release-Asset
`pod-archive-onnxruntime-c-1.24.2.zip` (52 138 597 Bytes), SHA256 siehe `SHA256SUMS` im Release.
Nach dem Hochladen prüfen: `curl -L <asset-url> | shasum -a 256` muss `f7100a99…600b54` liefern.
