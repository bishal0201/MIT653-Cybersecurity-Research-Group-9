# AI and machine learning in cybersecurity

**Hemant Subedi**  
MIT653 Research Methods, Group 9  
Week 5 literature review draft

## Abstract

How well does detecting a threat translate into preventing harm? This review compares 12 studies on the use of artificial intelligence (AI) and machine learning (ML) in cybersecurity. The experimental studies provide direct evidence that models can classify network activity, malware and phishing emails in test datasets. Evidence for faster incident resolution is less direct. A model can classify a message correctly while a security team still takes hours to act. Evaluations should therefore measure the time taken to contain incidents and the workload created by false alarms alongside classification accuracy.

## Research question and scope

How are artificial intelligence and machine learning used to enhance cybersecurity measures, detect threats and mitigate cyberattacks?

My [Week 4 review and concept matrix](https://github.com/bishal0201/MIT653-Cybersecurity-Research-Group-9/blob/main/Hemant-S20250200LiteratureReview-Week-4.md) organised ten papers by the security tasks they addressed. The [literature map](https://github.com/bishal0201/MIT653-Cybersecurity-Research-Group-9/blob/main/Hemant-Literature-Map.png) linked these tasks to shared limitations. In this draft I look more closely at the distinction between detecting a threat and reducing its impact. Two further papers from our group report examine incident response simulations [11] and human oversight [12].

## Literature selection

I used Google Scholar to search for studies on AI in cybersecurity, intrusion detection, malware and phishing detection, automated incident response and cyberattack mitigation. I selected studies with clear methods and findings, excluded duplicates and unrelated work, and applied the nine-year publication limit used in Week 4. The twelve papers in this review appeared between 2022 and 2025. I compared what each study measured with the conclusions its design could support.

## What the studies measured

Mohamed [1] and Ozkan-Okay et al. [2] describe the range of security tasks that AI and ML can support. Dhanushkodi and Thejas [3] discuss how these approaches apply to settings such as connected devices and 5G networks. The experimental studies below answer more specific questions about how models performed on particular data.

| Application | Evidence from the studies | Question still open |
| --- | --- | --- |
| Network intrusions | Dini et al. [7] compared models across three network datasets. Decision trees and random forests were among the strongest performers. | How would the models cope with changes in normal network activity? |
| Malware detection | Alomari et al. [8] reduced the number of model inputs from 33 to 27 in one experiment without changing precision, recall or the F1 score. | Would the same inputs remain useful for a different collection of malware samples? |
| Phishing emails | Fares et al. [9] reported 97.61% accuracy for a support vector machine and 96.62% for XGBoost on the same dataset. | How many genuine messages would analysts have to investigate during a normal working day? |

The phishing study illustrates why the choice of measure matters. A genuine email flagged as phishing costs staff time. A phishing email allowed through may expose a user to harm. Overall accuracy counts both as errors, even though they have different consequences. Reporting the two error types separately would help an organisation decide how to handle flagged messages.

The malware studies raise a related issue. Tayyab et al. [10] review how deep learning models identify patterns in malware. Alomari et al. [8] show that the effect of removing input features varies across datasets. A change that saves processing time on one dataset may reduce detection performance on another.

## From detection to incident response

Manoharan and Sarker [4] and Rizvi [5] describe how automated analysis can help teams identify suspicious activity and respond sooner. Merlano’s review of 90 studies [6] identifies data quality, bias and integration with existing systems as barriers. These barriers matter because the usefulness of an alert depends on whether the team can interpret it and take an appropriate action.

The two additional studies address different parts of this process. Kampourakis et al. [11] examine digital twins, virtual models of critical infrastructure that teams can use to rehearse incident responses. A simulation can compare possible actions under controlled conditions. Al Amin [12] discusses the role of analysts in verifying alerts and interpreting their context. This helps explain why a faster model may still leave the overall response time unchanged.

## Research gap and conclusion

The strongest evidence in these papers concerns classification on test datasets. To assess mitigation in practice, a follow-up study could compare two approaches to reviewing the same incoming emails over time. One team would use the existing process and the other would receive ML-assisted alerts. The study would compare missed threats, false alarms, analyst review time and time to containment. It would also need to limit access to email content and check whether errors fall disproportionately on particular groups.

The key question for an organisation is whether a model helps people resolve genuine incidents sooner without creating an unmanageable queue of false alarms. Measuring both outcomes would connect progress in detection to the practical goal of reducing harm.

## References

[1] N. Mohamed, “[Artificial intelligence and machine learning in cybersecurity: A deep dive into state-of-the-art techniques and future paradigms](https://doi.org/10.1007/s10115-025-02429-y),” *Knowledge and Information Systems*, vol. 67, pp. 6969–7055, 2025.

[2] M. Ozkan-Okay, E. Akin, Ö. Aslan, S. Kosunalp, T. B. Iliev, I. S. Stoyanov and I. H. Beloev, “[A comprehensive survey: Evaluating the efficiency of artificial intelligence and machine learning techniques on cyber security solutions](https://doi.org/10.1109/ACCESS.2024.3355547),” *IEEE Access*, vol. 12, pp. 12229–12256, 2024.

[3] K. Dhanushkodi and S. Thejas, “[AI enabled threat detection: Leveraging artificial intelligence for advanced security and cyber threat mitigation](https://doi.org/10.1109/ACCESS.2024.3493957),” *IEEE Access*, vol. 12, pp. 173127–173136, 2024.

[4] A. Manoharan and M. Sarker, “[Revolutionizing cybersecurity: Unleashing the power of artificial intelligence and machine learning for next-generation threat detection](https://doi.org/10.56726/IRJMETS32644),” *International Research Journal of Modernization in Engineering Technology and Science*, vol. 4, no. 12, pp. 2151–2164, 2022.

[5] M. Rizvi, “[Enhancing cybersecurity: The power of artificial intelligence in threat detection and prevention](https://doi.org/10.22161/ijaers.105.8),” *International Journal of Advanced Engineering Research and Science*, vol. 10, no. 5, pp. 55–60, 2023.

[6] C. Merlano, “[Enhancing cyber security through artificial intelligence and machine learning: A literature review](https://doi.org/10.32604/jcs.2024.056164),” *Journal of Cyber Security*, vol. 6, no. 1, pp. 89–116, 2024.

[7] P. Dini, A. Elhanashi, A. Begni, S. Saponara, Q. Zheng and K. Gasmi, “[Overview on intrusion detection systems design exploiting machine learning for networking cybersecurity](https://doi.org/10.3390/app13137507),” *Applied Sciences*, vol. 13, no. 13, Art. no. 7507, 2023.

[8] E. S. Alomari, R. R. Nuiaa, Z. A. A. Alyasseri, H. J. Mohammed, N. S. Sani, M. I. Esa and B. A. Musawi, “[Malware detection using deep learning and correlation-based feature selection](https://doi.org/10.3390/sym15010123),” *Symmetry*, vol. 15, no. 1, Art. no. 123, 2023.

[9] H. Fares, J. Kilani, F. Fagroud, H. Toumi, F. Lakrami, Y. Baddi and N. Aknin, “[Machine learning approach for email phishing detection](https://doi.org/10.1016/j.procs.2024.11.179),” *Procedia Computer Science*, vol. 251, pp. 746–751, 2024.

[10] U.-e.-H. Tayyab, F. B. Khan, M. H. Durad, A. Khan and Y. S. Lee, “[A survey of the recent trends in deep learning based malware detection](https://doi.org/10.3390/jcp2040041),” *Journal of Cybersecurity and Privacy*, vol. 2, no. 4, pp. 800–829, 2022.

[11] K. E. Kampourakis, V. Gkioulos, G. Kavallieratos and J.-C. Lin, “[Digital twin-enabled incident detection and response: A systematic review of critical infrastructures applications](https://doi.org/10.1007/s10207-025-01113-0),” *International Journal of Information Security*, vol. 24, no. 5, Art. no. 194, 2025.

[12] Md Al Amin, “[Artificial intelligence and machine learning algorithms are used to detect and prevent cyber threats as well as their potential impact on the future of cybersecurity practices](https://doi.org/10.5121/ijcsit.2025.17101),” *International Journal of Computer Science & Information Technology*, vol. 17, no. 1, pp. 1–16, 2025.

## Use of AI

I used ChatGPT to reorganise my Week 4 analysis and the group report around detection and response, edit the comparison table, check the reported results and format the references with DOI links.

