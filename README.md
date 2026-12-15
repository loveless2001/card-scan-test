# Card scan test

Recognises Pokémon TCG cards from a photo, entirely in the browser, using WebGPU where available. Photos stay on your device.

**Open it: https://loveless2001.github.io/card-scan-test/**

The first visit downloads about 100 MB of card data and the recognition model; later visits reuse it.

This repository holds the built page only. `db/` contains compact numeric fingerprints of card artwork, not the pictures. Card data comes from [TCGdex](https://tcgdex.dev); pictures in the results load from [pokemontcg.io](https://pokemontcg.io) and TCGdex. Recognition uses [DINOv2](https://github.com/facebookresearch/dinov2), [ONNX Runtime Web](https://onnxruntime.ai) and [OpenCV.js](https://opencv.org).

An unofficial fan project, not affiliated with or endorsed by Nintendo, The Pokémon Company, Creatures or GAME FREAK.
