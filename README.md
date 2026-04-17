# MCID
Official respository for MCID.
<summary>
  <b>Mask Contrastive Information Decoupling for Multimodal Cancer Analysis</b>
</summary>

<img src="docs/MCID.png" width="1500px" align="center" />


### Prepare your data
#### WSIs
1. Download diagnostic WSIs from [TCGA](https://portal.gdc.cancer.gov/)
2. Use the WSI processing tool provided by [CLAM](https://github.com/mahmoodlab/CLAM) to extract resnet-50 pretrained 1024-dim feature for each 256 $\times$ 256 patch (20x), which we then save as `.h5` files for each WSI.

#### Genomics
In this work, we directly use the preprocessed genomic data provided by [MCAT](https://github.com/mahmoodlab/MCAT).

## Training-Validation Splits
For subtype classification, splits for each cancer type are found in the `splits/subtype ` folder, which are randomly partitioned each dataset using 5-fold cross-validation. Each one contains splits_{k}.csv for k = 1 to 5. 

For survival prediction, splits for each cancer type are found in the `splits/survival ` folder, which are randomly partitioned each dataset using 5-fold cross-validation. Each one contains splits_{k}.csv for k = 1 to 5. 

## Running Experiments
To train MCID for subtype classification, you use the following generic command-line and specify the arguments:
```bash
CUDA_VISIBLE_DEVICES=<DEVICE_ID> python subtype_train.py \
                                      --cancer_style BLCA \
                                      --backbone resnet50_trunc \
                                      --model_type MCID \
                                      --fusion concat \
                                      --mod path_and_geno \
                                      --num_epoch 20 \
                                      --batch_size 1 \
                                      --bag_loss nll_surv \
                                      --lr 2e-4 \
                                      --reg 1e-5 \
                                      --optimizer adam \
                                      --n_classes 4
```
To train MCID for survival prediction, you use the following generic command-line and specify the arguments:
```bash
CUDA_VISIBLE_DEVICES=<DEVICE_ID> python survival_train.py \
                                      --cancer_style BLCA \
                                      --backbone resnet50_trunc \
                                      --model_type MCID \
                                      --fusion concat \
                                      --mod path_and_geno \
                                      --num_epoch 20 \
                                      --batch_size 1 \
                                      --bag_loss nll_surv \
                                      --lr 2e-4 \
                                      --reg 1e-5 \
                                      --optimizer adam \
                                      --n_classes 4
```


## Acknowledgements
Huge thanks to the authors of following open-source projects:
- [MCAT](https://github.com/mahmoodlab/MCAT)
- [CLAM](https://github.com/mahmoodlab/CLAM)
- [PORPOISE](https://github.com/mahmoodlab/PORPOISE)
- [MCFN](https://github.com/dingsaisai/MCFN)