# SCA-Guard

**A Preliminary Concept for Non-Wrist Collapse Detection in Amateur Futsal and Running**

Status: `Pre-MVP / Research Concept Note` | Type: `Non-Diagnostic Engineering Prototype`

SCA-Guard explores whether a low-cost (~USD 11 in prototype parts), soft medial upper-arm wearable can help coaches, bystanders, and solo runners recognize unexpected collapses faster without triggering excessive false alarms during intense play. Inspired by the Beyond-Accuracy and human-centered AI philosophy of the AIx{} Project (Uraki & Takahashi Lab, Musashino University), the concept prioritizes practical reliability and human-in-the-loop judgment over raw laboratory accuracy.

## Full Concept Note

- [Read the full PDF Concept Note (docs/Robin_Hermanto_AIx_SCA-Guard_Proposal_2026.pdf)](docs/Robin_Hermanto_AIx_SCA-Guard_Proposal_2026.pdf)

## System Architecture

![SCA-Guard End-to-End Data Flow and Triage Architecture](docs/assets/fig1_system_architecture.png)

## Key Focus Areas

1. **Context-aware fall filtering:** Lightweight ESP32-C3 IMU features (impact signature, posture angle, and >5 s immobility check) to separate tactical falls from passive limp collapses, starting with a Tier 1 wellness-check prompt before escalating.
2. **Motion-artifact-resilient PPG gating:** Pause optical cardiac checks during explosive sprints and evaluate signal quality (SQI) only during natural pauses (10 to 15 s) and longer breaks (60 to 120 s), abstaining when noise is too high.
3. **Cloud-independent edge autonomy:** On-device inference paired with connectionless BLE Advertising packets to scale beyond typical smartphone GATT connection limits and operate without stable internet.

## Estimated Prototype BOM (~USD 11.00)

| Component | Qty | Role | Est. Cost (USD) |
| :--- | :---: | :--- | :---: |
| ESP32-C3 SuperMini | 1 | RISC-V MCU, BLE 5.0 advertising & TinyML host | $2.50 |
| MAX30102 Breakout | 1 | Optical PPG sensor (red/IR) for SQI & HR trend | $1.80 |
| MPU6050 (GY-521) | 1 | 6-axis IMU for kinematics & posture | $1.20 |
| LiPo 3.7 V (200 to 300 mAh) + TP4056 | 1 set | Power supply & charging protection | $2.80 |
| Soft Elastic Sleeve + Silicone/3D Case | 1 set | Medial upper-arm mount & padding | $2.00 |
| Wires, Slide Switch & Consumables | 1 lot | Assembly consumables | $0.70 |
| **Total Estimate** | | Retail maker modules (excl. shipping/taxes) | **$11.00** |

## Planned 12-Week Roadmap

- [ ] Phase 1 (Weeks 1 to 3): Prototype assembly & BLE advertising logger to Flutter
- [ ] Phase 2 (Weeks 4 to 6): Informed-consent padded-mat IMU trials, MIT-BIH ECG proxy benchmarking, and model training
- [ ] Phase 3 (Weeks 7 to 9): On-device two-stage logic & dual-mode Flutter app integration (Team Sideline & Solo Runner)
- [ ] Phase 4 (Weeks 10 to 12): Scrimmage/jogging FPR/h tests, 20 to 40 m BLE range check, and validation write-up

## Limitations & Disclaimer

SCA-Guard is strictly a **non-diagnostic engineering research concept**, not a medical device. It cannot diagnose cardiac arrest or replace trained CPR/AED responders. Formal match usage remains subject to local referee equipment rules.

## References

- Hosokawa, Y., et al. (2021). Epidemiology of sudden death in organized school sports in Japan. *Injury Epidemiology* (PMC8273996).
- Kiyohara, K., et al. (2019). Sports activity and paediatric out-of-hospital cardiac arrest at schools in Japan. *Resuscitation* (PMID: 30953710).
- Kimura, T., et al. (2025). Characteristics of Sudden Cardiac Arrest in Young Athletes in Japanese College Sports. *PubMed Central* (PMC12534159).

## Author

**Robin Hermanto**  
D4 Computer Engineering Technology, Politeknik Negeri Samarinda, Indonesia  
ORCID: https://orcid.org/0009-0001-3545-493X  
Email: robinhermanto234@gmail.com
