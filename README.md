# Psychological Scale Dataset

This repository contains the dataset used in our paper *"FROM DESIGN TO INDUCTION: A NEW PARADIGM FOR RESPONDENT-CENTRIC PSYCHOLOGICAL SCALE GENERATION"* (under review).  

The dataset includes **19 psychological test scales**, covering three categories:  

- **Cognitive Attitude Scales (11)**  
- **Psychological Health Scales (6)**  
- **Behavior Scales (2)**  

Each scale entry consists of:  
- **Title** – full name of the scale.  
- **Abbreviation** – short form used throughout the paper.  
- **Type** – classification of the scale (Cognitive Attitude / Psychological Health / Behavior).  
- **Items** – the specific test items from the original scales.  

## Scale List

The relationship between scale type, title, and abbreviation is summarized below:

| Type | Title | Abbreviation |
|------|-------|--------------|
| Cognitive Attitude | Family Adaptability and Cohesion Scale, Second Edition, Chinese Version | FACESII-CV |
| Cognitive Attitude | Emotional-Social Loneliness Inventory | ESLI |
| Cognitive Attitude | Self-Rating Bipolar Disorder Scale | SBDS |
| Cognitive Attitude | Specific Interpersonal Trust Scale | SITS |
| Cognitive Attitude | General Perceived Self-efficacy Scale | GSES |
| Cognitive Attitude | General Well-Being Schedule | GWB |
| Cognitive Attitude | Risk Attitude Scale, Chinese Version | RAS-CV |
| Cognitive Attitude | Memorial Univ. of Newfoundland Scale of Happiness | MUNSH |
| Cognitive Attitude | Automatic Thoughts Questionnaire | ATQ |
| Cognitive Attitude | Self Consistency and Congruence Scale | SCCS |
| Cognitive Attitude | Suicide Attitude Questionnaire | QSA |
| Psychological Health | UCLA Loneliness Scale | LSUCLA |
| Psychological Health | Self-Rating Depression Scale | SDS |
| Psychological Health | Patient Health Questionnaire-9 | PHQ-9 |
| Psychological Health | Self-Rating Anxiety Scale | SAS |
| Psychological Health | Stress Adjustment and Psychological Quality Improvement | SAPQI |
| Psychological Health | State-Trait Anxiety Inventory | STAI |
| Behavior | Type A Behavior Pattern Scale | TABP |
| Behavior | Liebowitz Social Anxiety Scale | LSAS |

## Usage

- In the paper, scales are referred to using their **abbreviations** for clarity.  
- You can load the dataset files directly and map each abbreviation to its full title.  
- The dataset is structured for easy integration into psychological scale generation experiments.  

## Code Availability

Currently, this repository contains only the dataset.  
The code for **PySIG ** will be publicly available **after the paper is accepted**.  



