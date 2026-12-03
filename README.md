# Digital Communication Simulator

An interactive single-page web app for experimenting with Digital Communication Systems 1 course concepts. Everything runs in the browser - no installation needed.

**Live demo:** https://mm9036922-gif.github.io/digital-communication-simulator/

## What it does

- **Line coding:** visualize NRZ-L, RZ and Manchester encoding of a bit stream
- **Encryption:** optionally apply an XOR key cipher or a Caesar bit-shift cipher in the signal chain
- **Modulation & demodulation:** pass the signal through a digital modulator/demodulator stage
- **BER analysis:** plot bit-error rate against SNR on an interactive chart

## Screenshots

![XOR cipher with Manchester line coding and 15% channel noise](docs/01-xor-manchester-15pct.svg)

| Plain text, NRZ-L, no noise | Caesar shift, RZ, 30% noise |
| --- | --- |
| ![No encryption, NRZ-L coding, 0% noise](docs/02-plain-nrzl-no-noise.svg) | ![Caesar bit shift, RZ coding, 30% noise](docs/03-caesar-rz-30pct.svg) |

![XOR cipher with Manchester coding and 60% noise, showing bit errors](docs/04-xor-manchester-60pct.svg)

## How to use

Open `index.html` in any modern browser, or visit the live demo link above. Enter a message, pick your line coding, encryption and channel settings, and watch each stage of the communication chain visualized.

Built as a course project for Digital Communication Systems 1.
