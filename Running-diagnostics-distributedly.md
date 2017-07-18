# Running diagnostics distributedly
ACME diagnostics can be ran distributedly on a cluster. This speeds up the diagnostics, making it run faster.

## Setup

### Setting up the head node
Go to the head node (`aims4` or `acme1`) and become root.
Then run the following three commands: 
```
export PATH=/p/cscratch/acme/shaheen2/anaconda2/bin:$PATH
source activate /p/cscratch/acme/shaheen2/acme_diags_env/
dask-scheduler
```

### Setting up the compute nodes
Go to each of the compute nodes and become root. Make sure that `/p/cscratch` is assessable to each node.
Then run the following three commands:
```
export PATH=/p/cscratch/acme/shaheen2/anaconda2/bin:$PATH
source activate /p/cscratch/acme/shaheen2/acme_diags_env/
srun dask-worker
```