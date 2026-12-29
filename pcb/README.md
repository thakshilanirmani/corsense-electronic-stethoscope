# Dual-Board SMD PCB Architecture

CorSense splits analog acquisition and audio amplification across **two compact SMD PCBs** to minimize cable-induced 50 Hz mains hum and EMI:

1. **Active Chest-Piece Node (Circular PCB):** Houses the electret condenser microphone and `TL072` 22x preamplifier directly inside the acoustic chest-piece, driving a shielded 4-pin (`532610471`) interconnect cable at high SNR.
2. **Handheld Processing & Audio Unit:** Houses the dual-rail `±9 V` battery power rails, `TL072` switchable Bell/Diaphragm Sallen-Key filters, SPDT mode switch, logarithmic volume potentiometer, `LM386` power amplifier, and `PJ-320D` 3.5 mm stereo headphone jack.
