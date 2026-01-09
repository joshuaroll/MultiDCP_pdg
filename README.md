# MultiDCP_pdg

Clean project structure for running MultiDCP PDGrapher experiments.

## Project Structure

```
MultiDCP_pdg/
├── data/                      # Project data files
│   ├── all_drugs_pdg.csv
│   ├── pdg_brddrugfiltered.pkl
│   ├── pdg_diseased_brddrugfiltered.pkl
│   └── pdg_diseased_brddrugfiltered_avg_over_celltype_10x10717.csv
├── output/                    # Experiment outputs and logs
├── scripts/                   # Execution scripts
│   └── run_mdcp_pdg_12292025.sh
└── src/                       # Source code
    ├── multidcp_ae_de_pdg_12192025.py  # Main training script
    ├── models/                # Model implementations
    │   ├── drug_gene_attention.py
    │   ├── loss_utils.py
    │   ├── ltr_loss.py
    │   ├── multidcp_pdg.py
    │   └── neural_fingerprint.py
    └── utils/                 # Utility functions
        ├── datareader_pdg_12122025.py
        ├── data_utils_pdg.py
        ├── metric.py
        └── multidcp_ae_pdg_utils.py
```

## External Dependencies

The following data files are referenced from external locations and must be available:

- `/raid/home/joshua/data/MultiDCP/data/gene_vector.csv`
- `/raid/home/joshua/data/MultiDCP/data/teacher_student/teach_stu_perturbedGX_split1_03242023.csv`
- `/raid/home/joshua/data/MultiDCP/data/teacher_student/teach_stu_perturbedGX_hidden.csv`
- `/raid/home/joshua/data/MultiDCP/data/ccle_tcga_ad_cells.p`
- `/raid/home/public/chemoe_collab_102025/PDGrapher/data/processed/splits/chemical/`

## Usage

Run experiments from the scripts directory:

```bash
cd /raid/home/joshua/projects/MultiDCP_pdg/scripts

# Run a specific fold on a specific GPU
./run_mdcp_pdg_12292025.sh --fold 1 --gpu 0

# Run all folds on default GPU (4)
./run_mdcp_pdg_12292025.sh

# Run specific fold and GPU
./run_mdcp_pdg_12292025.sh --fold 3 --gpu 5
```

## Test Cells

The script runs experiments on the following cell lines:
- HT29
- PC3
- HELA
- MCF7
- A549
- A375
- VCAP
- MDAMB231
- BT20

## Outputs

Experiment outputs and logs are saved to `../output/` relative to the scripts directory (i.e., `/raid/home/joshua/projects/MultiDCP_pdg/output/`).

Log files follow the pattern: `cellwise_output_pdg_de_test_{CELL}_fold_{FOLD}_cuda_{GPU}.log`
