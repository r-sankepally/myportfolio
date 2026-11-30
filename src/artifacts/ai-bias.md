# AI bias: sources, evidence and mitigation

*A review of documented cases, with an interactive simulation*

*November 29, 2026*

## Abstract

AI systems can be less accurate or less fair for some groups of people than for others. This article summarizes where such bias comes from, reviews four documented cases, and explains why removing a sensitive attribute from a model does not by itself remove bias. An interactive simulation shows how biased training labels and proxy variables change hiring rates between two groups. The article closes with mitigation practices and a note that common definitions of fairness cannot all be satisfied at once.

**Keywords:** algorithmic bias · fairness · proxy variables · training data · AI governance

---

## Introduction

AI bias is the tendency of a system to produce results that are systematically less accurate or less fair for some people than for others. It is rarely a bug that someone typed in. It comes from the data, the goals and the way the system is used, and it can repeat or amplify patterns that already existed in the world. NIST groups the sources into three kinds: statistical and computational bias in data and models, human bias in how people design and use systems, and systemic bias built into institutions [[2]](#ref2). It notes that these biases can cause harm regardless of anyone’s intent [[2]](#ref2).

## Sources of bias

**Table 1.** Stages at which bias can enter an AI system (simplified summary).

| Stage | What goes wrong |
| --- | --- |
| **Data collection** | Some groups are under-represented, so the model sees too few examples of them |
| **Labels** | Past human decisions, which may have been biased, become the “right answers” |
| **Proxies** | A harmless-looking feature such as postcode stands in for a protected one |
| **Objective** | The system optimizes something easy to measure, such as cost, instead of what matters, such as need |
| **Deployment** | A tool built for one setting gets used in another |
| **Feedback loops** | The model’s outputs shape the next round of training data |

## Documented cases

- **Hiring:** Reuters reported in 2018 that Amazon had built an experimental résumé-screening tool, trained on about a decade of résumés that came mostly from men, which learned to penalize résumés containing the word “women’s” [[3]](#ref3). Amazon said recruiters never used it to evaluate candidates, while Reuters’ sources said recruiters looked at its recommendations but never relied on them alone [[3]](#ref3).
- **Face analysis:** Buolamwini and Gebru [[4]](#ref4) tested three commercial gender-classification systems. Error rates for darker-skinned women reached 34.7%, while the highest error rate for lighter-skinned men was 0.8%.
- **Criminal justice:** ProPublica’s analysis of the COMPAS risk score in Broward County, Florida, found that Black defendants who did not reoffend within two years were nearly twice as likely as white defendants to be labeled higher risk (45% versus 23%), even though predictions were about equally accurate for both groups [[5]](#ref5), [[6]](#ref6). The tool’s vendor and other researchers disputed the analysis [[7]](#ref7).
- **Healthcare:** Obermeyer et al. [[8]](#ref8) examined a widely used algorithm that predicted health care costs as a stand-in for health needs. Less money is spent on Black patients with the same needs, so at a given risk score Black patients were considerably sicker than white patients. The authors estimated that correcting the disparity would raise the share of Black patients flagged for extra help from 17.7% to 46.5%.

## Why removing the sensitive attribute is not enough

Removing race, gender or age from the data seems sensible. But if the labels carry past bias, a model can rebuild the same pattern from proxies such as postcode, school or career gaps. In the simulation, hiding the group attribute shrinks the gap only slightly, while training on a skills test closes it. These outcomes follow from the stated assumptions and are illustrative. The healthcare case [[8]](#ref8) shows the same mechanism in practice, with cost acting as a proxy for need.

## Mitigation

- **Test by group,** not just overall accuracy. A good average can hide a poor result for one group.
- **Choose the target carefully.** Ask whether the label measures what you actually care about.
- **Improve the data.** Cover the people the system will serve, and remember that more data from the same biased process will not fix biased labels.
- **Keep people accountable.** Use human review for high-stakes decisions, and give affected people a way to challenge a result.
- **Monitor after launch.** Bias can appear when the population or the use changes.
- **Document the system.** Record what data was used, what was tested and what the known limits are.

## Limits of fairness metrics

There is no single definition of fairness. Kleinberg, Mullainathan and Raghavan [[9]](#ref9) proved that three common fairness conditions for risk scores cannot all hold at once unless the groups have equal base rates or the predictions are perfect, and Chouldechova [[10]](#ref10) reached a related result using the COMPAS data. The choice of measure is therefore a decision for people, not a setting for the model.

## Conclusion

Bias in AI often reflects human and institutional bias carried forward at scale. Measuring it, designing against it and keeping people accountable for outcomes are complementary responses.

## References

1. U.S. federal agencies. (1978). Uniform Guidelines on Employee Selection Procedures, 29 C.F.R. § 1607.4(D). [law.cornell.edu/cfr/text/29/1607.4](https://www.law.cornell.edu/cfr/text/29/1607.4)
2. Schwartz, R., Vassilev, A., Greene, K., Perine, L., Burt, A., & Hall, P. (2022). *Towards a standard for identifying and managing bias in artificial intelligence* (NIST Special Publication 1270). National Institute of Standards and Technology. [doi:10.6028/NIST.SP.1270](https://doi.org/10.6028/NIST.SP.1270)
3. Dastin, J. (2018, October 10). Amazon scraps secret AI recruiting tool that showed bias against women. *Reuters*. [Republished by Euronews](https://www.euronews.com/business/2018/10/10/amazon-scraps-secret-ai-recruiting-tool-that-showed-bias-against-women)
4. Buolamwini, J., & Gebru, T. (2018). Gender Shades: Intersectional accuracy disparities in commercial gender classification. *Proceedings of Machine Learning Research, 81*, 1–15. [media.mit.edu](https://www.media.mit.edu/publications/gender-shades-intersectional-accuracy-disparities-in-commercial-gender-classification/)
5. Angwin, J., Larson, J., Mattu, S., & Kirchner, L. (2016, May 23). Machine bias. *ProPublica*. [propublica.org](https://www.propublica.org/article/machine-bias-risk-assessments-in-criminal-sentencing)
6. Larson, J., Mattu, S., Kirchner, L., & Angwin, J. (2016). How we analyzed the COMPAS recidivism algorithm. *ProPublica*. [propublica.org](https://www.propublica.org/article/how-we-analyzed-the-compas-recidivism-algorithm)
7. Flores, A. W., Bechtel, K., & Lowenkamp, C. T. (2016). False positives, false negatives, and false analyses: A rejoinder to “Machine Bias.” *Federal Probation, 80*(2). [uscourts.gov](https://www.uscourts.gov/sites/default/files/80_2_6_0.pdf)
8. Obermeyer, Z., Powers, B., Vogeli, C., & Mullainathan, S. (2019). Dissecting racial bias in an algorithm used to manage the health of populations. *Science, 366*(6464), 447–453. [doi:10.1126/science.aax2342](https://doi.org/10.1126/science.aax2342)
9. Kleinberg, J., Mullainathan, S., & Raghavan, M. (2017). Inherent trade-offs in the fair determination of risk scores. *8th Innovations in Theoretical Computer Science Conference (ITCS 2017)*. [arXiv:1609.05807](https://arxiv.org/abs/1609.05807)
10. Chouldechova, A. (2017). Fair prediction with disparate impact: A study of bias in recidivism prediction instruments. [arXiv:1703.00056](https://arxiv.org/pdf/1703.00056)
