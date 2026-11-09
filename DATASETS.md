# Datasets

## FairFace (External Test Set)

- **Source:** Hugging Face copy, 0.25 padding version: https://huggingface.co/datasets/MJZU/UTKFace-Cropped?utm_source=chatgpt.com
- **License:** CC BY 4.0 (Creative Commons Attribution 4.0 International).
- **Downloaded:** 1 November 2026
- **Size:** 97,698 images (train: 86,744; validation: 10,954).
- **Columns used:** `image`, `age`, `gender`, `race` (`service_test` is not used).
- **Use:** External testing only (validation split). Never used for training or model tuning.
- **Age mapping:** 0–9: child; 20–59: adult; 60+: senior. The 10–19 age group is excluded (1,181 validation images).
- **Usable validation images:** 9,773 (child: 1,555; adult: 7,779; senior: 439).
- **Image specifications:** 224 × 224 pixels, RGB.
- **Label table:** `ml/metadata/fairface_metadata.csv`

### Reference

Karkkainen, K., & Joo, J. (2021). *FairFace: Face Attribute Dataset for Balanced Race, Gender, and Age for Bias Measurement and Mitigation.* Proceedings of the IEEE/CVF Winter Conference on Applications of Computer Vision (WACV).
