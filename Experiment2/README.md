
# Test copy of IaC Cost Patterns (Test 2)

This is a copy from IaC Cost Patterns dataset used for testing only. This is a DEMO and a TEST dataset for an experiment. Please don't use it or Cite it. You can use the original dataset. 

This dataset is derived from IaC Cost Patterns (https://zenodo.org/records/14786480), licensed under the [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0) License. The original authors are: 
- Koen Bolhuis 
- Neamt, Allia
- Daniel Feitosa1
- Vasilios Andrikopoulos

This is a collection of patterns and antipatterns that support managing cost in Infrastructure as Code artifacts of cloud software deployments. It is intended to be a living catalog, open to community contributions.

The catalog is available at [search-rug.github.io/iac-cost-patterns](https://search-rug.github.io/iac-cost-patterns/) and is based on the [`patterns.yml`](./thematic-analysis/patterns.yml) file in this repository. The catalog includes references and occurrences in commits.

## Catalog

| Type | Name | Description |
| --- | --- | --- |
| Pattern | [Budget](https://search-rug.github.io/iac-cost-patterns/budget/) | Use budgets to receive alerts about charged and forecasted costs and control spending. |
| Pattern | [Spot instances](https://search-rug.github.io/iac-cost-patterns/spot-instances/) | Use spot instances to run interruptible workloads for significant cost savings compared to regular instances. |
| Pattern | [Object storage lifecycle rules](https://search-rug.github.io/iac-cost-patterns/object-storage-lifecycle-rules/) | Define lifecycle rules for object storage to move objects to cheaper storage or drop them entirely. |
| Pattern     | [Cost report](https://search-rug.github.io/iac-cost-patterns/cost-report/)                                       | Cost report elements can be used to obtain information on the actual spendings over a period of time.                            |
| Pattern     | [Preventative Template](https://search-rug.github.io/iac-cost-patterns/preventative-template/)                   | Templates with predefined configurations that enforce cost-optimizing methods can proactively manage and reduce future expenses. |
| Antipattern | [Expensive instance](https://search-rug.github.io/iac-cost-patterns/expensive-instance/) | Compute instances are often overprovisioned even when a cheaper instance would suffice. |
| Antipattern | [Old generation](https://search-rug.github.io/iac-cost-patterns/old-generation/) | Using newer resource generations gives similar performance for lower cost. |
| Antipattern | [Expensive storage type](https://search-rug.github.io/iac-cost-patterns/expensive-storage-type/) | More expensive storage types are often used even when cheaper storage types would be sufficient. |
| Antipattern | [Expensive network resource](https://search-rug.github.io/iac-cost-patterns/expensive-network-resource/) | Network resources like NAT gateways, elastic IP addresses and subnets tend to be expensive while not being strictly needed. |
| Antipattern | [Overprovisioned resources](https://search-rug.github.io/iac-cost-patterns/overprovisioned-resources/) | Resources like RAM, storage and CPU utilization are often overprovisioned even when lower values are acceptable. |
| Antipattern | [AWS - Expensive DynamoDB](https://search-rug.github.io/iac-cost-patterns/aws-expensive-dynamodb/) | AWS DynamoDB tables often use features that carry cost but are not required,especially for infrequently accessed tables. |
| Antipattern | [Expensive monitoring](https://search-rug.github.io/iac-cost-patterns/expensive-monitoring/) | Monitoring solutions are expensive and might not be needed. |

## Complete Dataset

The patterns and antipatterns were discovered through thematic analyses, as documented under [Dataset History](#dataset-history). The dataset (in its most recent version) is available in the [thematic-analysis](./thematic-analysis) directory and consists of:
* [`patterns.yml`](./thematic-analysis/patterns.yml) - The final set of patterns and antipatterns.
* [`codes.yml`](./thematic-analysis/codes.yml) - The complete set of codes used in the analysis.
* [`indicators.yml`](./thematic-analysis/indicators.yml) - The complete set of analyzed commits.

![IaC Cost Patterns](./thematic-analysis/data-model.png?raw=true)


## Licenses

The data compiled in this repository is licensed under the [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0) License.

The software in this repository is licensed under the [MIT License](LICENSE).