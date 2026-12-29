# Missing-valued-Imputation
Examine dirty datasets,evaluate standard deviation, and execute forward/backward fill strategy 

import pandas as pd

def impute_missing_values(df: pd.DataFrame, method: str = "ffill") -> pd.DataFrame:
    # 1. Input validation (Level 2 requirement)
    if not isinstance(df, pd.DataFrame) or df.empty:
        raise ValueError("Invalid input: Please provide a non-empty pandas DataFrame.")
    if method not in ["ffill", "bfill"]:
        raise ValueError("Invalid method: Choose 'ffill' (forward fill) or 'bfill' (backward fill).")

    # 2. Evaluate standard deviation before imputation
    print("Standard Deviation (Before):\n", df.std(numeric_only=True))

    # 3. Execute forward or backward fill
    cleaned_df = df.ffill() if method == "ffill" else df.bfill()

    # 4. Evaluate standard deviation after imputation
    print("\nStandard Deviation (After):\n", cleaned_df.std(numeric_only=True))

    return cleaned_df
