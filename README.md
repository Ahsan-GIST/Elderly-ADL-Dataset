# 🧓 Elderly ADL Dataset

This repository hosts the **Elderly ADL (Activities of Daily Living) Dataset**, a publicly available dataset collected to support research on **human activity recognition (HAR)** and **health monitoring for elderly individuals** using smartphone inertial sensors. The dataset enables location-aware and subject-independent modeling across multiple smartphone placements.

---

## 📋 Overview

The dataset contains **raw and segmented accelerometer and gyroscope recordings** from elderly participants performing various daily activities.  
Recordings were collected using standard Android smartphones equipped with a triaxial accelerometer and gyroscope.

The participants carried four smartphones while performing ADLs. Thus, each activity session was recorded across **four smartphone locations**:

- 👜 Bag (handbag/shoulder purse)
- 👕 Belly (waist pouch)
- ✋ Hand (hand-held)
- 🦵 Thigh (pant/trouser pocket)

---

## 🧾 Ethical Approval

All experimental protocols were reviewed and approved by the  
**Ministry of Health and Welfare Designated Public Institution Life Ethics Committee (보건복지 부지정 공용기관생명윤리위원)**  
under approval reference number **P01-202401-01-012**.  
Details of the review process can be verified at [https://public.irb.or.kr/](https://public.irb.or.kr/).

---

## ⚙️ Data Organization

- **Raw_ADL_Files/** — Each location-based file contains *continuous sensor recordings* covering multiple activities for a single participant.  
  Example: `ADL_BAG_SE06_T01_220907D_112234T.csv` includes full-session data with all ADLs performed sequentially by elderly subject 06 recorded by smartphone in the shoulder bag.
.

- **Segmented_ADL_Files/** — Each location-based dataset folder comprises activity-wise folders (D01–D15).  
  Inside each folder (D01–D15), files contain *isolated activity segments* from each subject.  
  Example: `D01a_ADL_BAG_SE06_T01_220907D_112234T.csv` includes only a single walking instance of elderly subject 06 extracted or segmented from the file `ADL_BAG_SE06_T01_220907D_112234T.csv`.


