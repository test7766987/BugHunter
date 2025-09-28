# Experimental Data

## Overview

The dataset of this study contains 71 applications, with a total of 121 crash bugs. These applications are sourced from two primary datasets: 20 applications from the Themis benchmark, containing 34 bugs, and an additional 51 applications collected from F-Droid, containing 87 bugs.

You can download the additional dataset at [Google Drive](https://drive.google.com/drive/folders/1vjCY1Tr6Tp_QctP_KpbeCb7-erTJn_-N?usp=sharing).

## Data Details

### `Bugtobetest`

It includes the APK installation packages of the tested applications, along with corresponding information related to the bugs.

### `readme`

README files for all applications. The filenames are hashed GitHub links.

### `selected_data`

Contains all issues, including the following information:

`app_name,category,github_link,issue_title,issue_description,issue_link,level,comments,bug_steps`

### `app_activities.csv`

This file contains the following application-level information:

`app_name,github_link,github_xml_link,activities,ATG`

### `app2package.csv`

Records the starting activities for launching various applications.

### `manual_bugs.csv`

Contains bug-related information used as test data.

## Hash Calculation

To prevent naming conflicts for software with the same name but different categories, we use the hash value of the GitHub link as the filename for application-level information. For example, README files are named using this hashing method. The algorithm is as follows:

```python
import hashlib

def hash_github_link(github_link: str):
    """
    github_link example: https://github.com/izivkov/CasioGShockPhoneSync 
    """
    repo_name = github_link.split('github.com/')[-1].rstrip('/')
    hash_name = hashlib.md5(repo_name.encode()).hexdigest()[:32]
    return hash_name
```

Please note that due to network issues, I was unable to successfully resolve the provided Google Drive link. This could be due to problems with the link itself or network connectivity. Please check the validity of the link and retry at an appropriate time. If you need further assistance, please let me know.
