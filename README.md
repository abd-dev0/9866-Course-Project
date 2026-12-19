# 9866-Course-Project

### This repo hosts the code and data for the three experiments and a folder that has the results for my F-UJI analysis on 9 datasets.

### Folders
In each folder, I created a test copy from the original dataset with the index.html page which hosts the test copy of the dataset.

Experiment 1 (PIPr dataset dataset) test copy URL:
[https://abd-dev0.github.io/9866-Course-Project/Experiment1/](https://abd-dev0.github.io/9866-Course-Project/Experiment1/)

Experiment 2 (IaC Cost Patterns dataset) test copy URL:
[https://abd-dev0.github.io/9866-Course-Project/Experiment2/](https://abd-dev0.github.io/9866-Course-Project/Experiment2/)

Experiment 3 (GHACompliance dataset) test copy URL:
[https://abd-dev0.github.io/9866-Course-Project/Experiment3/](https://abd-dev0.github.io/9866-Course-Project/Experiment3/)

You can provide this link to the F-UJI tool for FAIRness assessment.

In Experiment 1, I excluded two large files as I stated in the report because of an error occurs in F-UJI, but i tested the results and it didn't get affected. In Experiment 3, I embeded links to the original dataset which is also hosted on GitHub.

In each experiment folder, I stored the results from F-UJI from original dataset and my test copy.

### Here is an example of an json-ld that I use in the test copy
```
<script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "Dataset",
    "@id": "",
    "url": "",
    "name": "Test Copy of GHACompliance-EASE2026 Dataset",
    "description": "This is a test .....",
    "creator": {
      "@type": "Person",
      "name": "Tester"
    },
    "publisher": {
      "@type": "Organization",
      "name": "GitHub Pages"
    },
    "dateCreated" : "2026-12-11",
    "creditText" : "",
    "datePublished": "2026-12-12",
    "dateModified": "2026-12-14",
    "educationalUse": "assignment",
    "version": "v1",
    "license": "https://creativecommons.org/licenses/by/4.0/",
    "isAccessibleForFree": true,
    "conditionsOfAccess": "Open access",
    "keywords": ["", ""],
    "distribution": [
      {
        "@type": "DataDownload",
        "name": "README.md",
        "encodingFormat": "text/markdown",
        "contentUrl": "/README.md",
        "contentSize": ""
      }
    ],
    "isBasedOn": [
      {
        "@type": "Dataset",
        "name": "",
        "@id": "",
        "url": ""
      }
    ]
  }
  </script>
```


## Note
This repo is part of course project, please don't use it or cite it. For any information about the datasets, you can read the README file inside any experiment folder which refers to original datasets.
