#Cell 1: Installing Dependencies
!pip install EpigeneticPacemaker
# -------
# Cell 2:
import pandas as pd

# Correct URL pointing directly to the GSE131706 gzipped series matrix file
url = "https://ftp.ncbi.nlm.nih.gov/geo/series/GSE131nnn/GSE131706/matrix/GSE131706_series_matrix.txt.gz"

# Skip the metadata header lines (which start with '!') to read just the beta values matrix
df = pd.read_csv(url, sep="\t", compression="gzip", comment="!", index_col=0)

print(df.shape)
display(df.head())
# -------
# Cell 3:
import gzip
import urllib.request

# Inspect the metadata rows to find the exact structure of characteristics for age, region, and diagnosis
with urllib.request.urlopen(url) as response:
    with gzip.GzipFile(fileobj=response) as f:
        for line in f:
            decoded = line.decode("utf-8")
            if decoded.startswith("!Sample_title") or decoded.startswith("!Sample_characteristics_ch1"):
                print(decoded[:200]) # preview each metadata row
            if decoded.startswith("!series_matrix_table_begin"):
                break
# -------
# Cell 4:

import gzip
import urllib.request
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import re
from EpigeneticPacemaker.EpigeneticPacemaker import EpigeneticPacemaker

# Initialize the Epigenetic Pacemaker
epm = EpigeneticPacemaker(iter_limit=100, error_tolerance=0.00001)

def parse_age_string(age_str):
    years = 0.0
    days = 0.0
    years_match = re.search(r'(\d+)\s*year', age_str)
    if years_match:
        years = float(years_match.group(1))
    days_match = re.search(r'(\d+)\s*day', age_str)
    if days_match:
        days = float(days_match.group(1))
    return years + (days / 365.25)

age_list, diagnosis_list, brain_region_list = [], [], []
characteristics_lines = []

with urllib.request.urlopen(url) as response:
    with gzip.GzipFile(fileobj=response) as f:
        for line in f:
            decoded = line.decode("utf-8").strip()
            if decoded.startswith("!Sample_characteristics_ch1"):
                characteristics_lines.append(decoded)
            if decoded.startswith("!series_matrix_table_begin"):
                break

for line in characteristics_lines:
    parts = [p.strip('"') for p in line.split("\t")[1:]]
    if len(parts) > 0:
        key = parts[0].split(": ")[0].strip().lower()
        if "age" in key:
            raw_ages = [p.split(": ")[1] for p in parts]
            age_list = [parse_age_string(a) for a in raw_ages]
        elif "diagnosis" in key or "disease state" in key or "group" in key:
            diagnosis_list = [p.split(": ")[1].strip().lower() for p in parts]
        elif "region" in key or "brain region" in key:
            brain_region_list = [p.split(": ")[1].strip().lower() for p in parts]

if not diagnosis_list:
    diagnosis_list = ["unknown"] * len(df.columns)
if not brain_region_list:
    brain_region_list = ["prefrontal cortex"] * len(df.columns)

meta = pd.DataFrame({
    "age": age_list,
    "diagnosis": diagnosis_list,
    "region": brain_region_list
}, index=df.columns)

print("Samples by region and diagnosis:")
print(meta.groupby(["region", "diagnosis"]).size(), "\n")

df_clean = df.dropna()
target_region = meta["region"].value_counts().index[0]
region_meta = meta[meta["region"] == target_region]

control_labels = [l for l in meta["diagnosis"].unique() if "control" in l or "con" in l]
case_labels = [l for l in meta["diagnosis"].unique() if l not in control_labels]

control_cols = region_meta[region_meta["diagnosis"].isin(control_labels)].index
case_cols = region_meta[region_meta["diagnosis"].isin(case_labels)].index

print(f"Using {len(control_cols)} control samples and {len(case_cols)} case samples from region: {target_region}")

X_ctrl_all = df_clean[control_cols]
ages_ctrl = region_meta.loc[control_cols, "age"].values

corrs = X_ctrl_all.corrwith(pd.Series(ages_ctrl, index=control_cols), axis=1).abs()
top_cpgs = corrs.nlargest(100).index

X_ctrl = df_clean.loc[top_cpgs, control_cols].values
X_case = df_clean.loc[top_cpgs, case_cols].values
ages_case = region_meta.loc[case_cols, "age"].values

epm.fit(X_ctrl, ages_ctrl)
state_ctrl = epm.predict(X_ctrl)
state_case = epm.predict(X_case)

plt.figure(figsize=(8, 5))
plt.scatter(ages_ctrl, state_ctrl, color="#1b5e20", label="Control", alpha=0.85, s=60)
plt.scatter(ages_case, state_case, color="#7b1fa2", label="Cases", alpha=0.85, s=60)

m, b = np.polyfit(ages_ctrl, state_ctrl, 1)
x_line = np.linspace(min(ages_ctrl), max(ages_ctrl), 100)
plt.plot(x_line, m * x_line + b, color="#1b5e20", linestyle="--", alpha=0.6, label="Control trend")

plt.title(f"Epigenetic Pacemaker: {target_region.title()} (GSE131706)")
plt.xlabel("Chronological Age (years)")
plt.ylabel("Predicted Epigenetic State")
plt.legend()
plt.grid(alpha=0.2)
plt.show()
