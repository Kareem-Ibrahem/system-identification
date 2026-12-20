# Lab 1 · System identification

For this portfolio I use a [simulation notebook](lab1-simulation.ipynb) to study motor breakaway, steady-speed friction fitting, and pendulum free swings. It separates fitting runs from held-out runs, compares three friction models on held-out step runs, and separates measurements from estimates when describing velocity signals.

Start Jupyter in this folder and run all cells. The Python dependencies are NumPy, pandas, Matplotlib, and SciPy. With no input CSV present, the notebook generates deterministic synthetic inputs and writes its outputs to `lab1_outputs/`.

In the synthetic example, the smooth Coulomb-plus-viscous fit achieved a held-out RMSE of about 0.04581 A over six held-out step runs. A good single-step fit does not prove that the model works when motion reverses. These are simulated traces, not measurements from a lab cart or an approved parameter table.
