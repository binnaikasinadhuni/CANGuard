# CANGuard

**A Protocol-Compliant Intruder Defense System for Vehicular Controller Area Networks (ISO 11898-1)**

## System Highlights
- **Heterogeneous Dual-Node Testbed:** 500 kbps physical CAN bus linking an **ESP32 DevKit V1** (CANGuard Defense Gateway via native TWAI + SN65HVD230) and an **Arduino Uno** (Simulated ECU / 5-Mode Threat Injector via MCP2515 + TJA1050)[cite: 6].
- **4-Rule Real-Time Anomaly Pipeline:** Evaluates Identifier Whitelisting ($R_1$), Inter-Arrival Timing ($R_2$), Kinematic Velocity Derivatives ($R_3$), and Multi-Step Ramp Drift ($R_4$) behind a multi-strike debouncer ($K_{\text{conf}} = 2$)[cite: 6].
- **ISO 11898-1 Fault Confinement:** Dynamically transitions to `TWAI_MODE_LISTEN_ONLY` to withhold physical ACK bits, escalating the attacker's Transmit Error Counter ($\Delta\text{TEC} = +8$) into permanent hardware **Bus-Off** ($\text{TEC} \ge 256$) within 32 retries[cite: 6].

## Repository Structure
- `firmware/canguard_esp32/` — ESP32 TWAI real-time monitor and active ACK-suppression IPS firmware
- `firmware/attacker_uno/` — Arduino Uno + MCP2515 telemetry generator and 5-mode adversarial test suite
- `docs/` — Full engineering manual, wiring matrices, and experimental benchmarks (`canguard_technical_handbook.md`)
