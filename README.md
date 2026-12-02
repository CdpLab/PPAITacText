<h1 align="center">
Lightweight Tactile Texture Modeling based on Physical Priors and Adaptive Inference
</h1>

<p align="center">
Tianyu Fan, Zhangjia Deng, Xincheng Xia, and Dapeng Chen*<br>
Nanjing University of Information Science and Technology
</p>

---

<h2 align="center">ABSTRACT</h2>
Vibrations generated during sliding depend on both the surface and the way it is scanned. We developed a compact model that predicts the next 20 ms of three-axis vibration from 160 ms of measured vibration history, a texture image, and the scanning speed, direction, and normal force. A learned gate combines visual and physical information, which each Transformer layer uses to modulate its features. On held-out textures from the Cluster Haptic Texture Dataset, the full model reduced median root mean square error by approximately 3.6\% relative to a baseline Transformer across three training seeds. In a playback study, 24 participants compared predicted vibrations with recorded references. On a 0--9 similarity scale, they rated the full model 0.73 points higher on average than the baseline Transformer and 0.57 points higher than single-layer modulation. These results show that the model improved short-term prediction on unseen textures and produced playback that participants judged closer to the recorded vibrations.

---

# Lightweight tactile texture modeling

Companion repository for *A Study on Lightweight Tactile Texture Modeling with Physical Priors and Adaptive Inference* by Tianyu Fan, Zhangjia Deng, Xincheng Xia, and Dapeng Chen.

The model uses 160 ms of measured three-axis vibration history together with scanning velocity, motion direction, normal force, and texture image features to predict the next 20 ms of vibration at 8 kHz. A Transformer encodes the vibration history. Layer-specific FiLM parameters condition its temporal representations on the physical and visual inputs.

## Release status

This revision includes 11 Python source files covering preprocessing, training, and evaluation. Environment specifications and model weights are pending. End-to-end reproduction from a clean checkout has yet to be verified.

## Verified artifact paths

Paths below are relative to the experiment project root. Run the original scripts from that directory when reproducing these paths.

- `build_cluster_H1_leakage_safe_manifest.py` writes `cluster_H1_results/H1_protocol_A_manifest.csv`, the manifest read by the 8 kHz cache builder. The original manifest builder contains a machine-specific output path.
- `build_cluster_swin_multistage_features.py` writes `cluster_visual_features/swin_t_multistage_cropmean_features.npz`.
- `run_FINAL_TEST_visual.py` reads the evaluation-window index at `cluster_FINAL_TEST_results/final_test_eval_index.csv` and loads `cluster_I8_gated_visual_residual_results/logmag/lambda_0.01/seed_42_full/best_frequency.pt`.

The generator `build_final_test_index.py` writes the final evaluation index. The verified experiment index contains 9,440 distinct records from repeat 1 of the test split, with three windows per record (28,320 windows). All 28,320 window keys are unique. The index includes window boundaries and source/cache paths. The paths document the verified experiment layout; the artifacts themselves are not included in this revision.
