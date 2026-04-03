# Example Screening Output

This is a sample output from running the reference-screening-skill on [`sample-references.md`](sample-references.md).

---

## Summary

| Metric | Count |
|--------|-------|
| Total references checked | 20 |
| 🟢 Green | 15 |
| 🟡 Yellow | 4 |
| 🔴 Red | 0 |
| Duplicates found | 1 |

---

## Detailed Screening Table

| # | Original Reference | Status | Verification Result | Problems Found | Best Matched Source | Corrected Reference | Confidence |
|---|---|---|---|---|---|---|---|
| 1 | N. Barton et al., "Engineering classification of rock masses…", Rock Mechanics, vol. 6, no. 4, pp. 189–236, 1974, doi: 10.1007/BF01239496 | 🟢 Green | Classic, highly cited paper. Verified via Springer. DOI resolves correctly. | None. | Barton et al., Rock Mechanics, 6(4):189–236, 1974. | Matches as cited. | High |
| 2 | K. He et al., "Deep residual learning for image recognition," CVPR 2016, pp. 770–778, doi: 10.1109/CVPR.2016.90 | 🟢 Green | Landmark ResNet paper. Verified via IEEE Xplore. DOI resolves correctly. | None. | He et al., CVPR 2016, pp. 770–778. | Matches as cited. | High |
| 3 | J. Jumper et al., "Highly accurate protein structure prediction with AlphaFold," Nature, vol. 596, no. 7873, pp. 583–589, 2021, doi: 10.1038/s41586-021-03819-2 | 🟢 Green | Landmark AlphaFold paper. Verified via Nature, PubMed. DOI resolves correctly. | None. | Jumper et al., Nature, 596:583–589, 2021. | Matches as cited. | High |
| 4 | D. P. Kingma and J. Ba, "Adam: A method for stochastic optimization," ICLR 2015 | 🟢 Green | Classic Adam optimizer paper. Verified via DBLP, arXiv, ICLR 2015 proceedings. | Missing page numbers and DOI/URL for completeness. | Kingma & Ba, ICLR 2015. arXiv:1412.6980. | D. P. Kingma and J. Ba, "Adam: A method for stochastic optimization," in ICLR 2015. arXiv:1412.6980. | Medium |
| 5 | N. V. Chawla et al., "SMOTE: Synthetic minority over-sampling technique," JAIR, vol. 16, pp. 321–357, 2002, doi: 10.1613/jair.953 | 🟢 Green | Classic SMOTE paper. Verified via JAIR. DOI resolves correctly. | None. | Chawla et al., JAIR, 16:321–357, 2002. | Matches as cited. | High |
| 6 | F. Pedregosa et al., "Scikit-learn: Machine Learning in Python," JMLR, vol. 12, pp. 2825–2830, 2011 | 🟢 Green | Landmark scikit-learn paper. Verified via JMLR, HAL. | None. | Pedregosa et al., JMLR, 12:2825–2830, 2011. | Matches as cited. | High |
| 7 | A. Paszke et al., "PyTorch: An Imperative Style, High-Performance Deep Learning Library," NeurIPS 32, 2019, pp. 8024–8035 | 🟢 Green | Verified via NeurIPS proceedings, arXiv (1912.01703). | None. | Paszke et al., NeurIPS 32, 2019, pp. 8024–8035. | Matches as cited. | High |
| 8 | T. Chen and C. Guestrin, "XGBoost: A scalable tree boosting system," KDD 2016, pp. 785–794, doi: 10.1145/2939672.2939785 | 🟢 Green | Landmark XGBoost paper. Verified via ACM DL. DOI resolves correctly. | None. | Chen & Guestrin, KDD 2016, pp. 785–794. | Matches as cited. | High |
| 9 | S. Kapoor and A. Narayanan, "Leakage and the reproducibility crisis…," Patterns, vol. 4, no. 9, p. 100804, 2023, doi: 10.1016/j.patter.2023.100804 | 🟢 Green | Verified via Cell.com/Patterns. DOI resolves correctly. | None. | Kapoor & Narayanan, Patterns, 4(9):100804, 2023. | Matches as cited. | High |
| 10 | G. Carleo et al., "Machine learning and the physical sciences," Rev. Mod. Phys., vol. 91, no. 4, 2019, doi: 10.1103/RevModPhys.91.045002 | 🟢 Green | Verified via APS, arXiv (1903.10563). DOI resolves correctly. | None. | Carleo et al., Rev. Mod. Phys., 91:045002, 2019. | Matches as cited. | High |
| 11 | J. K. Lee and S. S. Lee, "Predicting the geological condition beyond the tunnel excavation face…," IOP Conf. Ser., 2023, doi: 10.1088/1755-1315/1124/1/012007 | 🟢 Green | Verified via IOP Science. DOI resolves correctly. | None. | Lee & Lee, IOP Conf. Ser.: Earth Environ. Sci., 1124:012007, 2023. | Matches as cited. | High |
| 12 | H. He and E. A. Garcia, "Learning from imbalanced data," IEEE TKDE, vol. 21, no. 9, pp. 1263–1284, 2009, doi: 10.1109/TKDE.2008.239 | 🟢 Green | Classic survey paper. Verified via IEEE. DOI resolves correctly. | None. | He & Garcia, IEEE Trans. Knowl. Data Eng., 21(9):1263–1284, 2009. | Matches as cited. | High |
| 13 | N. Barton, R. Lien, and J. Lunde, "Engineering classification of rock masses…", Rock Mechanics, vol. 6, no. 4, pp. 189–236, 1974 | 🟢 Green | Same as item [1]. Verified and real. | **DUPLICATE** of reference [1]. Missing DOI. | Same as [1]. | Same as [1]. | High |
| 14 | J. Deng, W. Dong, R. Socher, L.-J. Li, "ImageNet: A Large-Scale Hierarchical Image Database," Archive, Nov. 2014 | 🟡 Yellow | The ImageNet paper is real — published at CVPR 2009, pp. 248–255, doi: 10.1109/CVPR.2009.5206848. | **Major metadata errors**: Listed as "Archive, Nov. 2014" — actual publication is CVPR 2009. Missing authors (Kai Li, Li Fei-Fei). Date is wrong (2014 vs 2009). Venue is wrong ("Archive" vs CVPR). | Deng et al., CVPR 2009, pp. 248–255, doi: 10.1109/CVPR.2009.5206848. | J. Deng, W. Dong, R. Socher, L.-J. Li, K. Li, and L. Fei-Fei, "ImageNet: A Large-Scale Hierarchical Image Database," in CVPR 2009, pp. 248–255. | High |
| 15 | T. Hastie, R. Tibshirani, and J. Friedman, The Elements of Statistical Learning, vol. 33, 2009 | 🟡 Yellow | Book is real and well-known. Published by Springer, 2nd edition, 2009, 763 pages. | "vol. 33" is incorrect — not a volume-numbered series in the way cited. Belongs to "Springer Series in Statistics." Missing subtitle and publisher. | Hastie, Tibshirani & Friedman, The Elements of Statistical Learning, 2nd ed., Springer, 2009. | T. Hastie, R. Tibshirani, and J. Friedman, *The Elements of Statistical Learning: Data Mining, Inference, and Prediction*, 2nd ed., Springer Series in Statistics, Springer, 2009. | High |
| 16 | S. He et al., "Combining Deep Learning with Traditional Features for Classification and Segmentation of Pathological Images of Breast Cancer," ISCID 2018, vol. 1, pp. 3–6, doi: 10.1109/ISCID.2018.00007 | 🟢 Green | Verified via IEEE Xplore. DOI resolves correctly. | **Off-topic** — breast cancer pathology paper, not relevant to most research contexts. May be a misplaced citation. | He et al., ISCID 2018, IEEE, vol. 1, pp. 3–6. | Matches as cited. Flagged as potentially misplaced. | High |
| 17 | F. M. Noori et al., "Human Activity Recognition from Multiple Sensors Data…," ACM TOMM, vol. 16, no. 2, 2020, doi: 10.1145/3377882 | 🟢 Green | Verified via ACM DL. DOI resolves correctly. | **Off-topic** — human activity recognition, not geomechanics/tunnelling. | Noori et al., ACM Trans. Multimedia Comput. Commun. Appl., 16(2), 2020. | Matches as cited. | High |
| 18 | T. Akiba et al., "Optuna: A Next-generation Hyperparameter Optimization Framework," arXiv, 2019, doi: 10.48550/arxiv.1907.10902 | 🟡 Yellow | Verified via arXiv (1907.10902), also published at KDD 2019. | Published at KDD 2019, not just arXiv. The peer-reviewed venue should be cited preferentially. | Akiba et al., KDD 2019; also arXiv:1907.10902. | T. Akiba, S. Sano, T. Yanase, T. Ohta, and M. Koyama, "Optuna: A Next-generation Hyperparameter Optimization Framework," in KDD 2019. | High |
| 19 | A. Vabalas et al., "Machine learning algorithm validation with a limited sample size," PLoS One, vol. 14, no. 11, 2019, doi: 10.1371/journal.pone.0224365 | 🟢 Green | Verified via PLOS ONE. DOI resolves correctly. | None. | Vabalas et al., PLoS One, 14(11):e0224365, 2019. | Matches as cited. | High |
| 20 | P. Geurts, D. Ernst, and L. Wehenkel, "Extremely randomized trees," Mach. Learn., vol. 63, no. 1, pp. 3–42, 2006, doi: 10.1007/s10994-006-6226-1 | 🟢 Green | Verified via Springer. DOI resolves correctly. | None. | Geurts, Ernst & Wehenkel, Mach. Learn., 63(1):3–42, 2006. | Matches as cited. | High |

---

## Key Observations

- **Zero hallucinated references** — all 20 items map to real, verifiable sources
- **1 duplicate** — reference [13] is identical to reference [1]
- **4 Yellow items** with fixable metadata problems:
  - #4: Missing DOI/pages for Adam optimizer paper
  - #14: Major venue/date errors for ImageNet paper
  - #15: Incorrect volume and missing publisher for ESL textbook
  - #18: Optuna should cite KDD 2019, not just arXiv
- **2 off-topic references** (#16, #17) — real papers but from unrelated domains
