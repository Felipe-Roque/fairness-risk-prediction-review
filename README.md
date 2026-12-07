# From Fairness Metrics to Fair Decisions: supplementary data

Coding of the 69 studies included in the systematic review *From Fairness Metrics to Fair Decisions: A Systematic Review of Student Risk Prediction in Learning Analytics* (Marcon, Queiroga, Ramos, Roque, Ochoa, Isotani, Bittencourt, Vieira and Cechinel).

## File

`coding_supplementary_material.csv` has one row per included study and 31 columns. The codes are the consensus values reached by the two reviewers (Section 3.3 of the paper).

## Conventions

| Value | Meaning |
|---|---|
| `;` | Separates multiple values in a field |
| `NR` | Not reported by the study |
| `UNC` | Unclear from the study |
| `NA` | Not applicable (e.g., mitigation fields in studies without mitigation) |
| `other:<value>` | Value outside the predefined categories |
| `\|` | Separates several values that belong to a single dataset (e.g., countries) |

In the dataset-level fields (`dataset_access`, `collection_level`, `geography`), values separated by `;` follow the order of `dataset_names`. `n_students` gives one value per dataset when separated by `;`, and otherwise the total reported by the study.

## Columns

| Column | Content |
|---|---|
| `id` | Study identifier in the review |
| `authors_short`, `year`, `title`, `venue`, `doi` | Bibliographic data |
| `risk_subtask` | Predicted outcome: dropout, failure or at-risk status, performance or grade |
| `task_formulation` | Binary classification, multiclass or regression |
| `education_level` | Educational level (based on ISCED 2011) |
| `delivery_mode` | On campus, distance/online, MOOC, blended, ITS platform |
| `dataset_names` | Datasets used |
| `dataset_access` | Public, proprietary or on request |
| `n_students` | Number of students (per dataset or total) |
| `sensitive_attrs` | Sensitive attributes analysed |
| `attr_operationalization` | How the attributes are encoded (binarized, multi-category, continuous) |
| `attr_as_input` | Whether the sensitive attribute is used as a model input (`both_tested`: with and without) |
| `attr_choice_justified` | Whether the study justifies its choice of sensitive attributes |
| `fairness_level` | Group, individual or intersectional fairness |
| `models` | Predictive models |
| `mitigation_stage` | Pre-, in- or post-processing, or none |
| `mitigation_technique` | Mitigation techniques |
| `mitigation_needs_attr` | Whether the mitigation requires the sensitive attribute |
| `fairness_toolkit` | Software toolkit used for the fairness computations |
| `fairness_framework` | Whether a framework organises the study |
| `framework_novelty` | Whether the framework is proposed by the study |
| `fairness_metrics` | Fairness metrics |
| `collection_level` | Level of data collection (institutional, platform, district, state, country) |
| `geography` | Country of the data (ISO 3166-1 alpha-2) |
| `dataset_bias_reported` | Whether the authors report bias in the data |
| `tradeoff_reported` | Whether a fairness–performance trade-off is reported |
| `tradeoff_result` | Effect of mitigation on predictive performance |

## License

The data are released under the [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/) license. Please cite the paper when using them.
