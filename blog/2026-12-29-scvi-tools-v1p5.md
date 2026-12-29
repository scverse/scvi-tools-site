---
slug: scvi-tools-v1-5
title: "scvi-tools 1.5 release"
description: "scvi-tools 1.5 adds the DRVI, JointEmbeddingSCVI and VIVS models, out-of-core training with annbatch, faster GPU and Apple silicon paths, and fixes that change some earlier results."
date: 2026-12-29
author: Ori Kronfeld
tags: [scvi-tools, release]
---

import useBaseUrl from '@docusaurus/useBaseUrl';

## Introduction

The scvi-tools 1.5 series adds three models: DRVI for disentangled representations, JointEmbeddingSCVI for low-count cells, and VIVS for testing which genes depend on a response such as niche composition. It also adds out-of-core training from AnnData files through annbatch, and speeds up several training and analysis steps.

This post covers releases 1.5.0 (July 2026) to 1.5.3 (December 2026) and notes when a feature arrived in a patch release. Some fixes change results from earlier versions, and MultiVI models with protein data saved before 1.5.2 can no longer be loaded. If you use MultiVI, CytoVI, MethylVI or totalVI, please read the section on fixes before upgrading. The spatial package scVIVA-Tools and the scvi-tools MCP server, released alongside 1.5.0, were covered in an earlier post.

<!--truncate-->

## 1. New models

### DRVI: latent dimensions that can be linked to genes

DRVI[^1] (`scvi.external.DRVI`) is an unsupervised model that learns a disentangled latent representation of single-cell omics data. In a standard scVI model, a single latent dimension is generally hard to interpret on its own. DRVI splits the latent space into groups, decodes each group separately and then combines the outputs. This encourages different dimensions to capture different factors of variation, such as cell identity, a signaling pathway or a stress response.

Because the decoder is additive over these groups, the effect of each dimension on each gene can be measured directly. The model provides interpretability scores that rank genes per dimension.

DRVI subclasses `SCVI` and changes only the decoder, so covariates, size factors, scArches transfer learning and training arguments work as they do for scVI:

```python
import anndata as ad
from scvi.external import DRVI

DRVI.setup_anndata(adata, layer="counts", batch_key="batch")
model = DRVI(adata, n_latent=128, n_hidden=128, n_layers=2)
model.train(max_epochs=400, plan_kwargs={"n_epochs_kl_warmup": 400})

embed = ad.AnnData(model.get_latent_representation(), obs=adata.obs.copy())
model.set_latent_dimension_stats(embed, vanished_threshold=0.5)
model.calculate_interpretability_scores(embed, "OOD")
gene_scores = model.get_interpretability_scores(embed, adata)
```

The tutorial applies this to an immune dataset with nine batches from four human blood and bone marrow studies. The cell type annotations are used only to inspect the result, not to train the model.

<img alt="Heatmap of DRVI latent dimensions against 16 annotated immune cell types. Many dimensions have strong values in only one or a few cell types." width="100%" src={useBaseUrl('img/blog-post-scvi-tools-v1p5/scrna-drvi-pipeline-6.png')} />

Figure 1: Values of the non-vanished DRVI latent dimensions (columns) in cells grouped by annotated type (rows), with dimensions sorted by the cell type they are most relevant to. Some dimensions are largely specific to one type, for example DR 27 in plasma cells and DR 16 in plasmacytoid dendritic cells, while others vary across several types.

<img alt="Four UMAPs colored by expression of FCER2, VPREB3, COL19A1 and TCL1A, each highest in part of the B cell cluster." width="100%" src={useBaseUrl('img/blog-post-scvi-tools-v1p5/scrna-drvi-pipeline-11.png')} />

Figure 2: Expression of the four top-scoring genes for the negative direction of latent dimension DR 2, shown on the UMAP of the DRVI latent space. Expression is concentrated in part of the CD20+ B cell cluster. VPREB3 and TCL1A are also expressed in some other populations.

Dimension numbers and signs vary between runs, so interpret them for each trained model. The plotting helpers used in the tutorial are in the separate [drvi-py](https://github.com/theislab/drvi) package. Release 1.5.2 added a `residual` option that turns on skip connections in the encoder and decoder.

Read more in the [DRVI tutorial](https://docs.scvi-tools.org/en/stable/tutorials/notebooks/scrna/DRVI_pipeline.html) and [user guide](https://docs.scvi-tools.org/en/stable/user_guide/models/drvi.html).

### JointEmbeddingSCVI: better embeddings for low-count cells

Cells with few UMIs are usually removed during quality control because their scVI representations carry little biological signal. In samples of poor quality, this can mean discarding a large part of the data.

JointEmbeddingSCVI[^2] (`scvi.external.JointEmbeddingSCVI`) adds a self-supervised objective to scVI. During training, each cell is also randomly thinned to a lower depth. Both versions are encoded, and a cross-correlation loss ties the embedding of the thinned cell to that of the original.

The interface is that of `SCVI`, plus a weight for the new objective:

```python
import scvi

scvi.external.JointEmbeddingSCVI.setup_anndata(
    adata, layer="counts", batch_key="sample_id"
)
model = scvi.external.JointEmbeddingSCVI(
    adata,
    n_latent=32,
    gene_likelihood="nb",
    joint_embedding_weight=100.0,
)
model.train(max_epochs=25, batch_size=512, plan_kwargs={"lr": 0.004})
```

The default weight of 100 is a good starting point. The tutorial suggests trying 1000 if low-count cells still collapse into one cluster, and 10 if the effect is too strong.

To test the model, the tutorial thins a PBMC dataset so that many cells have low depth, then trains scVI and JointEmbeddingSCVI on the same cells.

<img alt="Two t-SNE plots with low-UMI cells colored by cell type over grey high-UMI cells. In the scVI plot many low-UMI cells form a separate band; in the JointEmbeddingSCVI plot more of them overlap the grey cells." width="100%" src={useBaseUrl('img/blog-post-scvi-tools-v1p5/scrna-jointembeddingscvi-tutorial-4.png')} />

Figure 3: t-SNE of the scVI (left) and JointEmbeddingSCVI (right) latent spaces for a sample of the thinned PBMC data. Cells with fewer than 1,000 UMIs are colored by the cell type assigned at full depth; the other cells are grey. More low-UMI cells mix with high-UMI cells under JointEmbeddingSCVI.

<img alt="Bar chart comparing the fraction of low-UMI cells assigned to the correct cell type by scVI and JointEmbeddingSCVI for 18 cell types." width="100%" src={useBaseUrl('img/blog-post-scvi-tools-v1p5/scrna-jointembeddingscvi-tutorial-7.png')} />

Figure 4: Fraction of low-UMI cells assigned to the correct type by a nearest-neighbor classifier fitted on the high-UMI cells in each latent space. JointEmbeddingSCVI is higher for 12 of the 18 cell types, including macrophages and CD4 memory T cells. It is lower for the other six, including naive CD4 T cells.

The method does not replace good data. It needs high-UMI cells to learn from, works better with many cells, and will not work well if all cells have extremely low counts. See the [JointEmbeddingSCVI tutorial](https://docs.scvi-tools.org/en/stable/tutorials/notebooks/scrna/JointEmbeddingSCVI_tutorial.html).

### VIVS: which genes depend on a response, given all other genes

We introduced VIVS[^3] in the 1.4 post, with a tutorial still to come. Release 1.5.1 adds `scvi.external.VIVS`, ported from the original JAX implementation, and there is now a tutorial.

VIVS tests whether each gene is associated with a response, such as protein expression or the cell type composition of a cell's neighborhood, after accounting for the rest of the transcriptome. This differs from testing genes one at a time, where a gene can appear relevant only because it is correlated with another. VIVS replaces each gene with samples from a generative model of expression and measures how much worse the response is predicted. It returns p-values that are corrected for multiple testing.

To use it:

- Store the response in `adata.obsm` and pass its key as `y_obsm_key` to `VIVS.setup_anndata`.
- Optionally pass a trained `SCVI` model as `x_model`, so that VIVS does not fit its own expression model.
- After training, call `get_importance` to test individual genes, or `get_hier_importance` to also test clusters of correlated genes. Testing clusters can improve power for co-regulated genes.

The tutorial tests which genes depend on niche composition in a Xenium breast cancer section. It also checks calibration on the same cells, using a simulated response that depends on five known genes.

<img alt="Histogram of VIVS p-values for null genes, roughly flat between 0 and 1 around a dashed line marking the uniform distribution." width="100%" src={useBaseUrl('img/blog-post-scvi-tools-v1p5/use-cases-vivs-niche-gene-selection-3.png')} />

Figure 5: VIVS p-values for genes that do not influence a simulated response, computed on held-out cells of the Xenium dataset. For a calibrated test these should follow the uniform distribution (dashed line). The histogram is roughly flat, with no excess of small p-values.

Calibration depends on how well the generative model fits the expression data: a poor fit can inflate the false discovery rate. Runtime grows with the number of genes, so the user guide recommends filtering to a smaller set above a few thousand genes. We suggest using 1.5.3, because in earlier versions `get_hier_importance` failed unless the optional `fastcluster` package was installed.

Read more in the [VIVS tutorial](https://docs.scvi-tools.org/en/stable/tutorials/notebooks/use_cases/VIVS_niche_gene_selection.html) and [user guide](https://docs.scvi-tools.org/en/stable/user_guide/models/vivs.html), which lists the models that can be passed as `x_model`.

## 2. Training on data larger than memory with annbatch

Release 1.4 introduced dataloaders for LaminDB, Census and AnnCollection. Release 1.5.0 adds one based on [annbatch](https://github.com/scverse/annbatch)[^4], which streams minibatches from sharded Zarr collections on disk instead of loading the full dataset into memory. It is a good fit if your data is already in one or more AnnData files.

`setup_annbatch` takes file paths and otherwise follows `setup_anndata`. It returns a data module, which is used to create and train the model and to compute its outputs:

```python
import scvi

dm = scvi.model.SCVI.setup_annbatch(
    paths=["hca_subsampled_20k_filtered.h5ad"],
    layer="counts",
    labels_key="cell_type",
    categorical_covariate_keys=["cell_source", "donor"],
    continuous_covariate_keys=["percent_mito", "percent_ribo"],
)
model = scvi.model.SCVI(registry=dm.registry)
model.train(datamodule=dm)

latent = model.get_latent_representation(dataloader=dm.inference_dataloader())
```

<img alt="Two UMAPs of heart cells from an scVI model, colored by donor and by cell source. Donors and sources overlap within most clusters." width="100%" src={useBaseUrl('img/blog-post-scvi-tools-v1p5/custom-dl-api-overview-annbatch-4.png')} />

Figure 6: UMAP of the latent space of an scVI model trained through annbatch on a subsampled heart cell atlas, colored by donor (left) and cell source (right). Both were registered as covariates to correct for. The UMAP was computed with rapids-singlecell.

The [annbatch tutorial](https://docs.scvi-tools.org/en/stable/tutorials/notebooks/custom_dl/api_overview_annbatch.html) runs the full workflow, including differential expression. Custom dataloaders are still experimental and model support varies. The [dataloader guide](https://docs.scvi-tools.org/en/stable/user_guide/use_case/custom_dataloaders.html) compares the options and explains how to install them. If you use anndata 0.13 or later with pandas 3, you need 1.5.1 or later, which fixes a crash in `setup_annbatch`.

## 3. Performance and hardware support

- **NVIDIA GPUs.** Release 1.5.0 adds support for [rapids-singlecell](https://rapids-singlecell.readthedocs.io/en/latest/), which runs steps such as neighbor search, UMAP and Leiden clustering on the GPU. Install it with the `scvi-tools[rapids]` extra. CytoVI can also use cuML for its nearest-neighbor imputation.
- **Apple silicon.** Release 1.5.1 extends native `mps` support to the remaining gamma, Poisson, Dirichlet and binomial sampling in scvi-tools, in addition to the negative binomial distributions.
- **Optimizer.** Since 1.5.1, training uses the fused implementation of Adam and AdamW where the backend supports it. To restore the previous behavior, pass `plan_kwargs={"fused_optimizer": False}` to `train`.
- **Downstream analysis.** Release 1.5.2 speeds up `differential_expression` and `differential_abundance` with identical outputs. It also fixes `get_likelihood_parameters` for models with a `zinb` likelihood, whose runtime grew quadratically with the number of cells.
- **JAX removed.** Release 1.5.0 removes JAX support, including `JaxSCVI`. Tangram now runs on PyTorch. Code that relies on the JAX implementations has to move to the PyTorch models.

## 4. Fixes that change results

### Retraining required

- **MultiVI with protein data (1.5.2).** The protein decoder ignored `deeply_inject_covariates` and always injected covariates into its hidden layers. With the default setting, the corrected decoder has fewer parameters. As a result, [MultiVI](https://docs.scvi-tools.org/en/stable/user_guide/models/multivi.html) models with protein data saved with earlier versions cannot be loaded and must be retrained. Keep an environment with your earlier version if you still need a saved model.

### Analyses to rerun

- **CytoVI differential abundance (1.5.2).** The aggregated posterior used the variance where the standard deviation was needed. This changes the results of `get_aggregated_posterior`, `get_sample_logprobs` and `differential_abundance`. In addition, `differential_abundance` matched conditions to samples by position instead of by sample identifier. Rerun these analyses if you used [CytoVI](https://docs.scvi-tools.org/en/stable/user_guide/models/cytovi.html) before 1.5.2.
- **MethylVI differential methylation (1.5.3).** `get_specific_normalized_methylation` ignored `transform_batch`, so batch correction in differential methylation had no effect. Rerun batch-corrected comparisons made with [MethylVI](https://docs.scvi-tools.org/en/stable/user_guide/models/methylvi.html).
- **totalVI normalized expression (1.5.3).** `get_normalized_expression` applied `library_size` once per transform batch instead of once. Recompute values obtained from [totalVI](https://docs.scvi-tools.org/en/stable/user_guide/models/totalvi.html) with a `library_size` and several transform batches.
- **Model criticism (1.5.3).** In `PosteriorPredictiveCheck`, `calibration_error` used the first model's quantiles for every model. Recompute any comparison of several models that relied on it.
- **PBMC example data (1.5.2).** `scvi.data.pbmc_dataset` paired the labels and metadata of 48 cells with the counts of unrelated cells, and dropped 49 cells. It now returns the documented 12,039 cells instead of 11,990, so benchmarks based on it may change.

### Training with very large counts

Release 1.5.3 corrects a loss of precision in the gradient of the negative binomial likelihoods, including the zero-inflated and mixture versions. The error depended on the ratio of the count to the inverse dispersion: the gradient was 6% off at a ratio of 100,000, 28% off at 1,000,000, and exactly zero beyond that. Models trained on data with such extreme ratios may give different results when retrained.

## Summary

- **New models:** DRVI and JointEmbeddingSCVI (1.5.0), and VIVS (1.5.1).
- **Scale and speed:** out-of-core training with annbatch, rapids-singlecell support, wider Apple silicon support and faster differential analyses.
- **Corrected results:** MultiVI models with protein data need retraining, and some CytoVI, MethylVI and totalVI analyses should be rerun.

We recommend upgrading directly to 1.5.3, which includes all of the fixes above. Questions and feedback are welcome on [Discourse](https://discourse.scvi-tools.org/).

## References

[^1]: Moinfar and Theis. Disentangling cellular heterogeneity into interpretable biological factors through structured latent representations. bioRxiv, 2024. [doi:10.1101/2024.11.06.622266](https://doi.org/10.1101/2024.11.06.622266)

[^2]: Svensson. Improving SCVI for low-count cells through self-supervised augmentation. bioRxiv, 2026. [doi:10.64898/2026.02.11.705441](https://www.biorxiv.org/content/10.64898/2026.02.11.705441v1)

[^3]: Boyeau et al. VI-VS: calibrated identification of feature dependencies in single-cell multiomics. Genome Biology, 2024. [doi:10.1186/s13059-024-03419-z](https://doi.org/10.1186/s13059-024-03419-z)

[^4]: Gold et al. annbatch unlocks terabyte-scale training of biological data in anndata. arXiv, 2026. doi:10.48550/arxiv.2604.01949
