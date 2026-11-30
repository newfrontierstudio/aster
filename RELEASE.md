# Aster 0.3.28 — 音声処理の最適化

- プラグインチェーンのバッファ処理を見直し、毎ブロック行っていた初期化を必要な範囲だけに絞りました。
- アプリ音声の取り込みで、一時バッファへの往復をやめ、最初の音声は出力へ直接書き込むようにしました。

使い方と音声経路の設定は、同梱のREADMEをご覧ください。

---

# Aster 0.3.28 — Audio processing optimizations

- Streamlined buffer handling in the plug-in chain: the per-block initialisation is now limited to the range that actually needs it.
- Application audio capture now writes the first active stream directly to the output, without a round trip through a temporary buffer.

For setup and audio routing, see the included README.
