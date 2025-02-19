# Full Waveform Inversion Assessment

This repository contains all necessary files for the Full Waveform Inversion (FWI) assessment.

## Assessment Details

The full assessment specification is provided in **`assessment.ipynb`**. Please read this notebook carefully before starting your work.

- Your **final solutions** should be submitted in the provided notebooks:
  - **`part1.ipynb`** (for Part 1: Gradient-Based Optimization)
  - **`part2.ipynb`** (for Part 2: Full Waveform Inversion)
- While you should commit your final work to these notebooks, you are **encouraged to experiment in separate notebooks** before compiling your final submission.

## Additional Notes

- **Synthetic Model & Data:** You have been provided with a synthetic velocity model and shot data for FWI.
- **Notebook Freezing Issue:**  
  If you experience **freezing issues in Jupyter notebooks**, you may need to clear the Devito cache.  

  **To fix this:**
  1. **Save your work and close the notebook.**
  2. Run the following script from the command line:
     ```bash
     python clear_devito_cache.py
     ```
  3. Reopen your notebook, and things should work as normal.

If you encounter any issues, ensure your dependencies are correctly installed and restart your notebook kernel where necessary.

Good luck with the assessment!

