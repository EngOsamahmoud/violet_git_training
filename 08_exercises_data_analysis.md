# Git & GitLab Exercises - Data Analysis Track
## Hands-On Practice for Data Scientists and Analysts

---

# Exercise 1: Data Project Setup (15 minutes)

## Objective
Set up a professional data analysis project with proper Git configuration.

## Tasks

### Task 1.1: Create Project Structure
```bash
# Create project directory
mkdir data-analysis-project
cd data-analysis-project

# Initialize Git
git init

# Create folder structure
mkdir -p data/raw data/processed data/external
mkdir -p notebooks
mkdir -p src/data src/features src/models src/visualization
mkdir -p reports/figures
mkdir -p tests

# Create empty __init__.py files
touch src/__init__.py
touch src/data/__init__.py
touch src/features/__init__.py
touch src/models/__init__.py
touch src/visualization/__init__.py
```

### Task 1.2: Create .gitignore for Data Science
```bash
cat > .gitignore << 'EOF'
# Data files (track only small samples)
data/raw/*
data/processed/*
data/external/*
!data/raw/.gitkeep
!data/processed/.gitkeep
!data/external/.gitkeep
!data/**/*_sample.csv

# Jupyter Notebook checkpoints
.ipynb_checkpoints/
*/.ipynb_checkpoints/

# Python
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
env/
venv/
.venv/
*.egg-info/
dist/
build/

# IDE
.idea/
.vscode/
*.swp
*.swo

# Environment
.env
.env.local
*.local

# Model files (too large)
models/*.pkl
models/*.h5
models/*.pt
!models/.gitkeep

# Secrets
**/credentials.json
**/secrets.yaml

# OS
.DS_Store
Thumbs.db

# Logs
logs/
*.log

# Coverage
.coverage
htmlcov/
EOF

# Create .gitkeep files
touch data/raw/.gitkeep
touch data/processed/.gitkeep
touch data/external/.gitkeep
touch models/.gitkeep
```

### Task 1.3: Create Requirements Files
```bash
# Main requirements
cat > requirements.txt << 'EOF'
pandas>=2.0.0
numpy>=1.24.0
matplotlib>=3.7.0
seaborn>=0.12.0
scikit-learn>=1.3.0
jupyter>=1.0.0
jupyterlab>=4.0.0
EOF

# Development requirements
cat > requirements-dev.txt << 'EOF'
-r requirements.txt
pytest>=7.0.0
pytest-cov>=4.0.0
black>=23.0.0
flake8>=6.0.0
isort>=5.12.0
mypy>=1.0.0
pre-commit>=3.0.0
EOF
```

### Task 1.4: Create Initial Commit
```bash
git add .
git commit -m "chore: initialize data analysis project

- Set up standard data science folder structure
- Add comprehensive .gitignore for data/notebooks
- Configure requirements for analysis and development"
```

### Task 1.5: Push to GitLab
```bash
git remote add origin git@gitlab.com:your-username/data-analysis-project.git
git push -u origin main
```

## Verification
- [ ] Project structure follows best practices
- [ ] .gitignore excludes data files and checkpoints
- [ ] Requirements files created
- [ ] Pushed to GitLab

---

# Exercise 2: Notebook Version Control (25 minutes)

## Objective
Learn best practices for versioning Jupyter notebooks.

## The Challenge with Notebooks
Jupyter notebooks contain:
- Code cells
- Output (images, data, HTML)
- Metadata (execution counts, kernel info)

This makes diffs messy and merges difficult.

### Task 2.1: Set Up Notebook Cleaning
```bash
# Install nbstripout
pip install nbstripout

# Configure for this repo
nbstripout --install

# This automatically strips output before committing
```

### Task 2.2: Create Analysis Notebook

Create `notebooks/01_exploratory_analysis.ipynb`:

```python
# Cell 1 - Imports
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

# Set style
plt.style.use('seaborn-v0_8-whitegrid')
sns.set_palette('husl')

# Cell 2 - Load Data
def load_data(filepath: str) -> pd.DataFrame:
    """Load and perform initial data checks."""
    df = pd.read_csv(filepath)
    print(f"Shape: {df.shape}")
    print(f"Columns: {df.columns.tolist()}")
    return df

# Sample data for demonstration
np.random.seed(42)
df = pd.DataFrame({
    'date': pd.date_range('2024-01-01', periods=100),
    'sales': np.random.randint(100, 1000, 100),
    'category': np.random.choice(['A', 'B', 'C'], 100),
    'region': np.random.choice(['North', 'South', 'East', 'West'], 100),
})

# Cell 3 - Basic Statistics
df.describe()

# Cell 4 - Visualization
fig, axes = plt.subplots(1, 2, figsize=(12, 5))

# Sales distribution
axes[0].hist(df['sales'], bins=20, edgecolor='black')
axes[0].set_title('Sales Distribution')
axes[0].set_xlabel('Sales')
axes[0].set_ylabel('Frequency')

# Sales by category
df.groupby('category')['sales'].mean().plot(kind='bar', ax=axes[1])
axes[1].set_title('Average Sales by Category')
axes[1].set_ylabel('Average Sales')

plt.tight_layout()
plt.savefig('../reports/figures/sales_analysis.png', dpi=300)
plt.show()
```

```bash
git add notebooks/01_exploratory_analysis.ipynb
git commit -m "feat(analysis): add exploratory analysis notebook

- Load and explore sales data
- Calculate basic statistics
- Create distribution and category visualizations"
```

### Task 2.3: Create Paired Python Script

Best practice: Keep a .py version for easier diffs.

Create `src/analysis/exploratory.py`:
```python
"""Exploratory data analysis functions."""
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from pathlib import Path


def load_data(filepath: str) -> pd.DataFrame:
    """
    Load and perform initial data checks.
    
    Args:
        filepath: Path to CSV file
        
    Returns:
        DataFrame with loaded data
    """
    df = pd.read_csv(filepath)
    print(f"Shape: {df.shape}")
    print(f"Columns: {df.columns.tolist()}")
    print(f"Missing values:\n{df.isnull().sum()}")
    return df


def create_summary_stats(df: pd.DataFrame) -> pd.DataFrame:
    """Generate summary statistics for numeric columns."""
    return df.describe()


def plot_distribution(
    df: pd.DataFrame,
    column: str,
    output_path: Path | None = None,
) -> None:
    """
    Plot distribution of a numeric column.
    
    Args:
        df: Input DataFrame
        column: Column name to plot
        output_path: Optional path to save figure
    """
    fig, ax = plt.subplots(figsize=(10, 6))
    
    ax.hist(df[column], bins=30, edgecolor='black', alpha=0.7)
    ax.set_title(f'Distribution of {column}')
    ax.set_xlabel(column)
    ax.set_ylabel('Frequency')
    
    if output_path:
        plt.savefig(output_path, dpi=300, bbox_inches='tight')
    
    plt.show()


def plot_category_comparison(
    df: pd.DataFrame,
    category_col: str,
    value_col: str,
    output_path: Path | None = None,
) -> None:
    """
    Plot comparison of values across categories.
    
    Args:
        df: Input DataFrame
        category_col: Column with categories
        value_col: Column with values to compare
        output_path: Optional path to save figure
    """
    fig, ax = plt.subplots(figsize=(10, 6))
    
    summary = df.groupby(category_col)[value_col].agg(['mean', 'std'])
    summary['mean'].plot(kind='bar', yerr=summary['std'], ax=ax, capsize=4)
    
    ax.set_title(f'{value_col} by {category_col}')
    ax.set_ylabel(value_col)
    ax.set_xlabel(category_col)
    plt.xticks(rotation=45)
    
    if output_path:
        plt.savefig(output_path, dpi=300, bbox_inches='tight')
    
    plt.show()


if __name__ == '__main__':
    # Example usage
    import numpy as np
    
    # Create sample data
    np.random.seed(42)
    df = pd.DataFrame({
        'sales': np.random.randint(100, 1000, 100),
        'category': np.random.choice(['A', 'B', 'C'], 100),
    })
    
    print(create_summary_stats(df))
    plot_distribution(df, 'sales')
    plot_category_comparison(df, 'category', 'sales')
```

```bash
git add src/analysis/exploratory.py
git commit -m "refactor(analysis): extract notebook code to Python module

- Create reusable analysis functions
- Add proper docstrings and type hints
- Enable easier code review and testing"
```

### Task 2.4: Compare Notebook vs Script Diffs

Make a change to both files and compare:

```bash
# View notebook diff (messy with output)
git diff notebooks/01_exploratory_analysis.ipynb

# View script diff (clean)
git diff src/analysis/exploratory.py
```

## Verification
- [ ] nbstripout configured
- [ ] Notebook created and committed
- [ ] Paired Python script created
- [ ] Understand diff differences

---

# Exercise 3: Feature Branch for Analysis (20 minutes)

## Objective
Practice branching workflow for data analysis tasks.

## Scenario
Add a new customer segmentation analysis.

### Task 3.1: Create Feature Branch
```bash
git checkout main
git pull
git checkout -b feature/customer-segmentation
```

### Task 3.2: Create Segmentation Module

Create `src/features/segmentation.py`:
```python
"""Customer segmentation using RFM analysis."""
import pandas as pd
import numpy as np
from typing import Tuple


def calculate_rfm(
    df: pd.DataFrame,
    customer_col: str,
    date_col: str,
    amount_col: str,
    reference_date: pd.Timestamp | None = None,
) -> pd.DataFrame:
    """
    Calculate RFM (Recency, Frequency, Monetary) metrics.
    
    Args:
        df: Transaction DataFrame
        customer_col: Column with customer identifiers
        date_col: Column with transaction dates
        amount_col: Column with transaction amounts
        reference_date: Reference date for recency calculation
        
    Returns:
        DataFrame with RFM metrics per customer
    """
    if reference_date is None:
        reference_date = df[date_col].max() + pd.Timedelta(days=1)
    
    rfm = df.groupby(customer_col).agg({
        date_col: lambda x: (reference_date - x.max()).days,  # Recency
        customer_col: 'count',  # Frequency (using customer_col as proxy)
        amount_col: 'sum',  # Monetary
    })
    
    rfm.columns = ['recency', 'frequency', 'monetary']
    
    return rfm


def assign_rfm_scores(
    rfm: pd.DataFrame,
    n_bins: int = 5,
) -> pd.DataFrame:
    """
    Assign RFM scores (1-5) based on quantiles.
    
    Args:
        rfm: DataFrame with RFM metrics
        n_bins: Number of bins (default 5)
        
    Returns:
        DataFrame with RFM scores
    """
    rfm_scored = rfm.copy()
    
    # Recency: lower is better (reverse scoring)
    rfm_scored['r_score'] = pd.qcut(
        rfm['recency'], q=n_bins, labels=range(n_bins, 0, -1)
    )
    
    # Frequency: higher is better
    rfm_scored['f_score'] = pd.qcut(
        rfm['frequency'].rank(method='first'), q=n_bins, labels=range(1, n_bins + 1)
    )
    
    # Monetary: higher is better
    rfm_scored['m_score'] = pd.qcut(
        rfm['monetary'].rank(method='first'), q=n_bins, labels=range(1, n_bins + 1)
    )
    
    # Combined RFM score
    rfm_scored['rfm_score'] = (
        rfm_scored['r_score'].astype(str) +
        rfm_scored['f_score'].astype(str) +
        rfm_scored['m_score'].astype(str)
    )
    
    return rfm_scored


def assign_segments(rfm_scored: pd.DataFrame) -> pd.DataFrame:
    """
    Assign customer segments based on RFM scores.
    
    Args:
        rfm_scored: DataFrame with RFM scores
        
    Returns:
        DataFrame with segment labels
    """
    def get_segment(row) -> str:
        r, f, m = int(row['r_score']), int(row['f_score']), int(row['m_score'])
        
        if r >= 4 and f >= 4 and m >= 4:
            return 'Champions'
        elif r >= 3 and f >= 3 and m >= 3:
            return 'Loyal Customers'
        elif r >= 4 and f <= 2:
            return 'New Customers'
        elif r >= 3 and f >= 1 and m >= 2:
            return 'Potential Loyalists'
        elif r <= 2 and f >= 3 and m >= 3:
            return 'At Risk'
        elif r <= 2 and f <= 2 and m <= 2:
            return 'Lost'
        else:
            return 'Other'
    
    result = rfm_scored.copy()
    result['segment'] = result.apply(get_segment, axis=1)
    
    return result


def get_segment_summary(segmented_df: pd.DataFrame) -> pd.DataFrame:
    """Generate summary statistics per segment."""
    return segmented_df.groupby('segment').agg({
        'recency': 'mean',
        'frequency': 'mean',
        'monetary': ['mean', 'sum'],
        'segment': 'count',
    }).round(2)
```

```bash
git add src/features/segmentation.py
git commit -m "feat(segmentation): implement RFM customer segmentation

- Calculate RFM metrics from transaction data
- Assign 1-5 scores based on quantiles
- Create customer segments (Champions, At Risk, etc.)
- Generate segment summary statistics"
```

### Task 3.3: Add Tests

Create `tests/test_segmentation.py`:
```python
"""Tests for customer segmentation module."""
import pytest
import pandas as pd
import numpy as np
from src.features.segmentation import (
    calculate_rfm,
    assign_rfm_scores,
    assign_segments,
)


@pytest.fixture
def sample_transactions():
    """Create sample transaction data."""
    np.random.seed(42)
    return pd.DataFrame({
        'customer_id': np.repeat(range(1, 101), 5),
        'date': pd.date_range('2024-01-01', periods=500, freq='D')[:500],
        'amount': np.random.randint(10, 500, 500),
    })


def test_calculate_rfm(sample_transactions):
    """Test RFM calculation."""
    rfm = calculate_rfm(
        sample_transactions,
        customer_col='customer_id',
        date_col='date',
        amount_col='amount',
    )
    
    assert len(rfm) == 100  # 100 unique customers
    assert all(col in rfm.columns for col in ['recency', 'frequency', 'monetary'])
    assert rfm['recency'].min() >= 0
    assert rfm['frequency'].min() >= 1
    assert rfm['monetary'].min() > 0


def test_assign_rfm_scores(sample_transactions):
    """Test RFM scoring."""
    rfm = calculate_rfm(
        sample_transactions,
        customer_col='customer_id',
        date_col='date',
        amount_col='amount',
    )
    
    scored = assign_rfm_scores(rfm)
    
    assert all(col in scored.columns for col in ['r_score', 'f_score', 'm_score'])
    assert scored['r_score'].astype(int).between(1, 5).all()
    assert scored['f_score'].astype(int).between(1, 5).all()
    assert scored['m_score'].astype(int).between(1, 5).all()


def test_assign_segments(sample_transactions):
    """Test segment assignment."""
    rfm = calculate_rfm(
        sample_transactions,
        customer_col='customer_id',
        date_col='date',
        amount_col='amount',
    )
    scored = assign_rfm_scores(rfm)
    segmented = assign_segments(scored)
    
    assert 'segment' in segmented.columns
    assert segmented['segment'].notna().all()
```

```bash
git add tests/test_segmentation.py
git commit -m "test(segmentation): add unit tests for RFM segmentation

- Test RFM metric calculation
- Test score assignment
- Test segment labeling"
```

### Task 3.4: Create Analysis Notebook

Create `notebooks/02_customer_segmentation.ipynb` demonstrating usage:

```python
# Cell 1 - Setup
import sys
sys.path.insert(0, '..')

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

from src.features.segmentation import (
    calculate_rfm,
    assign_rfm_scores,
    assign_segments,
    get_segment_summary,
)

# Cell 2 - Generate Sample Data
np.random.seed(42)
transactions = pd.DataFrame({
    'customer_id': np.random.randint(1, 1001, 5000),
    'date': pd.to_datetime(
        np.random.choice(pd.date_range('2023-01-01', '2024-01-31'), 5000)
    ),
    'amount': np.random.exponential(100, 5000),
})

print(f"Transactions: {len(transactions)}")
print(f"Unique customers: {transactions['customer_id'].nunique()}")

# Cell 3 - Calculate RFM
rfm = calculate_rfm(
    transactions,
    customer_col='customer_id',
    date_col='date',
    amount_col='amount',
)
rfm.head(10)

# Cell 4 - Score and Segment
rfm_scored = assign_rfm_scores(rfm)
rfm_segmented = assign_segments(rfm_scored)
rfm_segmented.head(10)

# Cell 5 - Visualize Segments
fig, axes = plt.subplots(1, 2, figsize=(14, 5))

# Segment distribution
segment_counts = rfm_segmented['segment'].value_counts()
segment_counts.plot(kind='bar', ax=axes[0], color='steelblue')
axes[0].set_title('Customer Segments Distribution')
axes[0].set_ylabel('Number of Customers')
plt.xticks(rotation=45, ha='right')

# Segment value
segment_value = rfm_segmented.groupby('segment')['monetary'].sum().sort_values()
segment_value.plot(kind='barh', ax=axes[1], color='coral')
axes[1].set_title('Revenue by Segment')
axes[1].set_xlabel('Total Revenue')

plt.tight_layout()
plt.savefig('../reports/figures/customer_segments.png', dpi=300, bbox_inches='tight')
plt.show()
```

```bash
git add notebooks/02_customer_segmentation.ipynb
git commit -m "docs(notebook): add customer segmentation analysis notebook

- Demonstrate RFM segmentation workflow
- Visualize segment distribution and value"
```

### Task 3.5: Push and Create MR
```bash
git push -u origin feature/customer-segmentation
```

Create MR with description:
```markdown
## Summary
Implements RFM-based customer segmentation for marketing analysis.

## Changes
- Added `src/features/segmentation.py` with RFM functions
- Added comprehensive unit tests
- Created demonstration notebook

## Methodology
- **Recency**: Days since last purchase (lower is better)
- **Frequency**: Number of transactions (higher is better)
- **Monetary**: Total spend (higher is better)

## Segments Created
| Segment | Criteria |
|---------|----------|
| Champions | High R, F, M |
| Loyal Customers | Medium-High all |
| At Risk | Low R, High F, M |
| Lost | Low all |

## Testing
- [x] Unit tests pass
- [x] Notebook runs end-to-end
```

## Verification
- [ ] Feature branch created
- [ ] Segmentation module implemented
- [ ] Tests written and passing
- [ ] Notebook demonstrates usage
- [ ] MR created with methodology documentation

---

# Exercise 4: Experiment Tracking with Tags (15 minutes)

## Objective
Learn to track analysis versions and experiments with Git tags.

### Task 4.1: Version Your Analysis

```bash
# Ensure all work is committed
git status
git add .
git commit -m "chore: prepare for experiment v1"

# Create analysis version tag
git tag -a analysis-v1.0 -m "Customer Segmentation Analysis v1.0

Methodology: RFM Analysis
- 5 bins for scoring
- 6 customer segments
- Reference date: 2024-02-01

Results:
- Champions: 12% of customers, 45% of revenue
- At Risk: 8% of customers, need re-engagement"
```

### Task 4.2: Make Experimental Changes

```bash
# Create experiment branch
git checkout -b experiment/kmeans-segmentation
```

Update `src/features/segmentation.py` to add K-means:
```python
from sklearn.cluster import KMeans
from sklearn.preprocessing import StandardScaler

def segment_with_kmeans(
    rfm: pd.DataFrame,
    n_clusters: int = 5,
) -> pd.DataFrame:
    """
    Segment customers using K-means clustering.
    
    Args:
        rfm: DataFrame with RFM metrics
        n_clusters: Number of clusters
        
    Returns:
        DataFrame with cluster assignments
    """
    # Scale features
    scaler = StandardScaler()
    rfm_scaled = scaler.fit_transform(rfm[['recency', 'frequency', 'monetary']])
    
    # Fit K-means
    kmeans = KMeans(n_clusters=n_clusters, random_state=42, n_init=10)
    clusters = kmeans.fit_predict(rfm_scaled)
    
    result = rfm.copy()
    result['cluster'] = clusters
    
    return result
```

```bash
git add src/features/segmentation.py
git commit -m "experiment: add K-means clustering alternative

- Add StandardScaler preprocessing
- Implement K-means with configurable clusters
- Compare with RFM-based segmentation"
```

### Task 4.3: Tag Experiment

```bash
git tag -a experiment-kmeans-v1 -m "Experiment: K-means Segmentation

Approach: K-means clustering on scaled RFM features
Parameters:
- n_clusters: 5
- scaler: StandardScaler

Comparison with RFM:
- More data-driven segments
- May not have business interpretability
- Requires choosing optimal k"
```

### Task 4.4: Compare Experiments

```bash
# List all tags
git tag -l

# Show tag details
git show analysis-v1.0
git show experiment-kmeans-v1

# Diff between experiments
git diff analysis-v1.0 experiment-kmeans-v1 -- src/

# Go back to baseline
git checkout analysis-v1.0

# Return to experiment
git checkout experiment/kmeans-segmentation
```

### Task 4.5: Document Experiment Results

Create `reports/experiment_log.md`:
```markdown
# Experiment Log

## Experiment 1: RFM Segmentation (analysis-v1.0)

**Date**: 2024-02-15
**Branch**: main
**Tag**: analysis-v1.0

### Methodology
- Traditional RFM scoring (1-5 quintiles)
- Rule-based segment assignment

### Results
- 6 distinct segments
- Clear business interpretation
- Champions drive 45% revenue

### Conclusion
Baseline approach. Good interpretability.

---

## Experiment 2: K-means Clustering (experiment-kmeans-v1)

**Date**: 2024-02-16
**Branch**: experiment/kmeans-segmentation
**Tag**: experiment-kmeans-v1

### Methodology
- StandardScaler normalization
- K-means with k=5

### Results
- Elbow method suggests k=4-6
- Clusters less interpretable
- Better statistical separation

### Conclusion
Consider hybrid approach: K-means for discovery, 
RFM for business communication.
```

```bash
git add reports/experiment_log.md
git commit -m "docs: add experiment log

- Document RFM baseline results
- Document K-means experiment results
- Include conclusions and recommendations"
```

## Verification
- [ ] Analysis version tagged
- [ ] Experiment branch created
- [ ] Experiment tagged
- [ ] Experiment log documented
- [ ] Can switch between versions

---

# Exercise 5: Collaborative Review (15 minutes)

## Objective
Practice peer review for data analysis code.

### Task 5.1: Review Checklist for Data Code

Create `.gitlab/merge_request_templates/DataAnalysis.md`:
```markdown
## Analysis Summary
<!-- Brief description of the analysis -->

## Data Sources
- [ ] Data source documented
- [ ] Data dictionary available
- [ ] Sample data provided (if possible)

## Methodology
<!-- Describe the approach -->
- [ ] Methodology documented
- [ ] Assumptions stated
- [ ] Limitations acknowledged

## Code Quality
- [ ] Functions have docstrings
- [ ] Type hints used
- [ ] No hardcoded paths
- [ ] Configuration externalized

## Reproducibility
- [ ] Random seeds set
- [ ] Requirements.txt updated
- [ ] Environment documented
- [ ] Step-by-step instructions provided

## Testing
- [ ] Unit tests for functions
- [ ] Edge cases handled
- [ ] Output validation

## Results
- [ ] Results documented
- [ ] Visualizations clear and labeled
- [ ] Statistical significance noted (if applicable)

## Security
- [ ] No credentials in code
- [ ] No PII in committed data
- [ ] Data anonymized if needed
```

```bash
git add .gitlab/merge_request_templates/DataAnalysis.md
git commit -m "chore: add data analysis MR template

- Include data source documentation
- Require reproducibility checklist
- Add security considerations"
```

### Task 5.2: Practice Review Comments

When reviewing data analysis code, provide feedback on:

**Statistical Validity:**
```markdown
🔵 **question:** What test was used to determine statistical significance?
The p-value threshold should be stated explicitly.

📊 **statistics:** Consider using a non-parametric test here since 
the data appears non-normal based on the histogram.
```

**Reproducibility:**
```markdown
🔴 **issue:** This analysis uses `datetime.now()` which makes it 
non-reproducible. Consider using a fixed reference date:
\`\`\`python
reference_date = pd.Timestamp('2024-02-01')
\`\`\`

⚠️ **suggestion:** Add the random seed to the notebook parameters 
so it's visible when reviewing results.
```

**Code Quality:**
```markdown
🟡 **suggestion:** Extract this data transformation into a 
separate function for reusability:
\`\`\`python
def preprocess_sales_data(df: pd.DataFrame) -> pd.DataFrame:
    """Clean and transform raw sales data."""
    ...
\`\`\`

✅ **praise:** Excellent documentation of the methodology!
The assumptions section is particularly clear.
```

## Verification
- [ ] MR template created
- [ ] Understand review focus areas for data code
- [ ] Can provide constructive feedback

---

# Quick Reference: Data Analysis Git Patterns

## Branch Naming
```
feature/customer-segmentation-analysis
feature/JIRA-789-churn-prediction
experiment/new-clustering-approach
bugfix/fix-missing-data-handling
refactor/optimize-feature-engineering
```

## Commit Messages
```
feat(analysis): add customer lifetime value calculation
fix(data): handle missing values in transaction data
refactor(pipeline): optimize data loading for large files
test(segmentation): add tests for edge cases
docs(methodology): document statistical approach
experiment: try gradient boosting for churn prediction
```

## Tagging Strategy
```bash
# Analysis versions
git tag -a analysis-v1.0 -m "First stable analysis"
git tag -a analysis-v2.0 -m "Added new features"

# Experiments
git tag -a experiment-rf-v1 -m "Random Forest baseline"
git tag -a experiment-xgb-v1 -m "XGBoost comparison"

# Data snapshots
git tag -a data-2024-02 -m "February 2024 data snapshot"
```

## Large File Handling
```bash
# Install Git LFS
git lfs install

# Track large files
git lfs track "*.pkl"
git lfs track "*.h5"
git lfs track "data/raw/*.csv"

# Commit .gitattributes
git add .gitattributes
git commit -m "chore: configure Git LFS for large files"
```

---

**Congratulations!** You've completed the Data Analysis track exercises. Apply these workflows to your real analysis projects!
