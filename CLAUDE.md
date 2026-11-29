# Callsign Ranking: Codebook Distance Design

## Project

`your_call.py` is a Python utility for ranking amateur-radio callsigns, particularly VE7 callsigns, by CW and voice characteristics.

The existing program uses weighted heuristics for Morse transmission time, number of elements, rhythm, prefix/suffix contrast, NATO phonetic syllable count, repeated characters, and memorability.

We are investigating a more mathematically principled distance-based ranking system.

## Proposed approach

### 0. Morse Code as Digital Communications Protocol

Treating Morse code as a digital communications protocol maps its
key-down/key-up states, timing rules, and character tables onto a layered
protocol stack. At its core, it is a variable-length, asynchronous serial
encoding scheme over a two-state physical channel.

#### Physical Layer (L1)

- Signaling: Two discrete states—mark (key down / carrier on / high) and space
  (key up / carrier off / low)—transmitted over wire, continuous-wave (CW)
  radio, optical pulses, or GPIO pins.

- Bit/Unit Timing: Standardized around a single unit duration T (one dit):
    - Dit: 1T mark
    - Dah: 3T mark
    - Intra-character gap: 1T space (between dits/dahs in one symbol)
    - Inter-character gap: 3T space (between characters)
    - Inter-word gap: 7T space (between words)
    - Clocking & Framing: Asynchronous with no dedicated clock line; the
      receiver synchronizes to edge transitions and measures silence durations
      to infer symbol boundaries.

#### Data Link & Encoding Layer (L2)

- Variable-Length Coding: Frequently used characters (like E = . and T = -)
  have shorter codewords than rarer characters, acting as a heuristic
  Huffman-like compression scheme.

- Delimiter-Based Framing: Unlike fixed-width UART frames (start bit + data
  bits + stop bit), Morse uses silent intervals (3T and 7T) as
  out-of-band/time-domain delimiters.

- Error Control: Minimal native parity or checksum support; relies on human
  context, repetition, or procedural signals (such as HH / eight dits for
  error/correction in telegraphy and amateur radio).

#### Transport, Session & Application Layers

- Application Payload: Maps alphanumeric characters, punctuation, and prosigns
  (procedural signals like SOS, AR, SK) to variable-length dit/dah sequences.

- Modern Encapsulation: In Morse over IP (MoIP) systems—such as CWCom or MOPP
  (Morse over Packet Protocol)—keying events or timing intervals are packetized
  and sent over UDP/IP networks rather than streaming raw audio.

#### Protocol Trade-Offs vs. Modern Digital Protocols

- Strengths: Extreme bandwidth efficiency, high noise resilience in narrow
  filters, minimal hardware/compute requirements (ideal for microcontrollers,
  emergency links, and assistive input).

- Limitations: Variable symbol lengths complicate automated boundary detection
  under jitter or fading, lack of built-in error detection/retransmission (ARQ),
  and lower throughput compared to packetized digital modulations.

### 1. Morse character codebook

- Represent each Morse character as a timed on-off keyed (OOK) waveform.
- Dot = 1 carrier-on unit; dash = 3 carrier-on units.
- Intra-element gap = 1 off unit; inter-character gap = 3 off units.
- Construct a distance matrix for A–Z and 0–9.
- Initially investigate aligned waveform distances, but explicitly document their limitations for variable-length Morse characters.
- Consider timing and character-boundary errors as a subsequent refinement.

### 2. NATO phonetic codebook

- Represent NATO phonetic words using curated IPA phoneme sequences.
- Investigate the Python PanPhon library for feature-weighted phonetic edit distance.
- Include the spoken digits used in callsign prefixes.
- Treat phonological distance as a proxy for intelligibility, not a validated probability of radio-copy errors.

### 3. Callsign scoring

Given a suffix `s` and the final prefix character `p`, form the sequence `p + s`.

For each modality, calculate:

- Mean distance between adjacent characters, including the prefix/suffix boundary.
- Minimum pairwise distance across character positions.
- Mean pairwise distance across character positions.

Evaluate these independently before deciding how to combine them.

Keep CW transmission duration and NATO phonetic syllable count as separate efficiency metrics.

### 4. Design constraints

- Scores should be intrinsic to a callsign, not dependent on the population of currently available callsigns.
- Avoid arbitrary scoring weights where possible.
- Preserve the existing ranking implementation for comparison.
- Use a reusable distance-matrix interface for CW and voice.
- Write regression tests for known character distances and scoring properties.
- Distinguish internal character diversity from full-codeword error probability.
- Do not assume that greater adjacent-character distance necessarily implies better human copyability.

## Next task

Inspect the existing Python implementation and propose a staged refactoring plan. Begin with a separate codebook-distance module and tests. Do not replace the existing scoring algorithm until the new metrics have been evaluated.

