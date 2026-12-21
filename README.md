# AI-Based Vehicle Fault Diagnosis & Cost Estimation

A web app that reads vehicle sensor telemetry and turns it into a likely fault, a plain-language explanation, and an estimated repair cost range.

**Status:** Part 1 of a final-year graduation project (course TM471). The proposal, the requirements and the system design are finished. The implementation and the dataset come in Part 2. There are no results, no accuracy figures and no chosen dataset yet.

## What it does

A driver or technician enters sensor readings by hand, or uploads a batch CSV. The app validates and cleans the input, classifies the fault, maps that class to a parts-and-labour cost range, and shows the diagnosis with guidance, a confidence score and the expected cost. Results can be exported as a CSV.

## Pipeline

1. **Input** — sensor telemetry entered manually, or a batch CSV upload.
2. **Validation and preprocessing** — schema checks, cleaning, feature preparation.
3. **Fault classification** — a machine-learning model returns a fault class with a confidence score.
4. **Cost estimation** — the fault class is looked up in a fault-to-parts-and-labour table and returns a cost range.
5. **Output** — diagnosis, plain-language guidance, confidence and cost range, with an optional CSV export.

## Planned stack

- Python
- Streamlit (interface)
- pandas (data handling)
- scikit-learn, XGBoost (classifier)

## System design

**Use case diagram**

![Use case diagram](diagrams/use-case-diagram.png)

**Sequence diagram**

![Sequence diagram](diagrams/sequence-diagram.png)

**Data flow diagram (level 1)**

![Data flow diagram](diagrams/dfd-level-1.png)

**Entity-relationship diagram**

![Entity-relationship diagram](diagrams/erd.png)

**Class diagram**

![Class diagram](diagrams/class-diagram.png)

## Roadmap

- **Part 1 (done):** proposal, requirements and system design — use case, sequence, data flow, ERD and class diagrams.
- **Part 2 (next):** choose the telemetry dataset, train and evaluate the classifier, fill the cost table with real part and labour prices, and build the Streamlit app.

---

Jana Mahmoud — final-year AI graduation project, TM471.
