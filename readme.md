# Uncovering Inequities and Abuses in the H-1B Lottery System

## Team Information

- **Team Number:** 10 
- **Team Members:**  
  - Qiyue GU
  - Binghui Ni
  - Jiaqi Wei
  - Yiqin Zhou

## Executive Summary

The H-1B visa program enables U.S. companies to hire highly skilled foreign workers. However, due to limited availability, a lottery system is used to determine which applications are considered. Recent trends suggest that some companies may be exploiting this system by submitting multiple applications for the same individual, thereby gaining an unfair advantage.

This project investigates such potential *red flag companies* using H-1B submission and adjudication data from 2021 to 2024. After filing a lawsuit under the Freedom of Information Act, <a href="https://github.com/BloombergGraphics/2024-h1b-immigration-data/tree/main">**Bloomberg GitHub**</a> obtained the dataset from the Department of Homeland Security. The dataset includes all H-1B lottery submissions, selections, and application outcomes during this period. We used the version provided via the Bloomberg GitHub repository.  

A red flag company is defined as one where more than 50% of its sponsored applicants had multiple submissions (indicated by a value of 1).

### Key Findings:
- The number of multiple submissions has significantly increased since 2023.
- Red flag companies tend to:
  - Offer lower wages
  - Have smaller company sizes
  - Submit disproportionately high numbers of applications
  - Be geographically clustered (e.g., Texas, Wyoming)
- These patterns suggest that some of these firms may be shell companies created to exploit the lottery-based H-1B system.

Our findings aim to support policy efforts in enhancing transparency and fairness in the H-1B visa application process.

## Repository Structure

```bash

├── README.md
├── instructions.md        
├── requirements.txt       
│
├── code/                  
│   ├── Data Cleaning.ipynb
│   ├── Overview.ipynb
│   ├── YZ_part.ipynb
│   ├── bubble.qmd
│   └── geo code.ipynb
│
├── data/                 
│   ├── raw/              
│   └── cleaned/         
│
├── img/                  
│   ├── bubble_bar.html
│   ├── line_plot.html
│   ├── map1.html
│   ├── map2.html
│   └── stacked_bar.html
│
├── website/           
│   ├── data/            
│   ├── embed/           
│   ├── index.qmd        
│   ├── index.html       
│   └── style.css       

```

## Environment Setup

To ensure reproducibility, this project includes a `requirements.txt` file listing all necessary Python packages.

If you haven't installed the required packages yet:
- `pandas`
- `numpy`
- `plotly`
- `altair`
- `matplotlib`

### Install Packages from `requirements.txt`

```bash
pip install -r requirements.txt
```

### Already Have the Packages?

If you already have the required packages (e.g., through Anaconda or another environment), you can skip this step. 

You can check by running:

```bash
pip show pandas numpy plotly altair matplotlib
```

If any are missing, install individually using:

```bash
pip install <package_name>
```

**Note:** Make sure to unzip the data files in the `data/` directory before running any notebook or Quarto file.
