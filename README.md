# anon-keygen

Single-page Bitcoin and Ethereum key-pair generator that runs entirely in your browser.

![Screenshot](screenshot.png)

## Features
- BTC (P2PKH address, compressed public key, WIF) and ETH (address, public key, private key)
- High error-correction QR codes with PNG download
- English / Persian (RTL), responsive, print or save as PDF
- Private keys hidden until you choose to show them

## Run
Open `index.html` (needs internet for two CDN scripts), or serve it: `python -m http.server`.
`offline.html` embeds everything and works on an air-gapped computer. I strongly suggest this one for non-educational purposes.
GitHub Pages: push these files and enable Pages for the branch.

## Security and disclaimer
Keys are generated locally in your browser. This site does not store, transmit, or have access to your keys. Use at your own risk. For production use, generate keys on an offline device.

- Randomness comes from `window.crypto.getRandomValues`.
- A Content Security Policy blocks network requests from scripts. Only the language choice is stored.
- Browser extensions, malware, clipboard history, printers and saved PDFs can expose keys.
- This code has not been independently audited.

## Tech stack
- Lalezar font (SIL OFL 1.1), embedded for the Persian interface
- buffer 6.0.3 (bundled, needed by a Bitcoin dependency)
- ethers 6.13.4 (CDN with SRI)
- qrcode-generator 1.4.4 (CDN with SRI)
- bitcoinjs-lib 7.0.0, ecpair 3.0.0, @bitcoinerlab/secp256k1 1.2.0 (bundled inline with esbuild, as no official browser build is published). @bitcoinerlab/secp256k1 is a pure-JS replacement for tiny-secp256k1, so no WebAssembly loader is needed.

All libraries are MIT licensed.
