# 🌍 Awesome Geospatial Embeddings

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](../../pulls)
[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg)](../../graphs/commit-activity)

A curated list of papers that **define, analyze, or evaluate geospatial embeddings** — how spatial, temporal, or semantic Earth data are represented in embedding space, and how those embeddings behave or are applied.

> This list intentionally excludes generic pretraining or downstream models where embeddings are incidental.

> **Note:** In this list, the *Dataset* column refers to publicly released **embedding datasets or products**, not the datasets used for model training or inference.

---

## 📖 1. Surveys and Concept Papers
*Reviews, taxonomies, and position papers discussing geospatial embeddings conceptually or systematically.*


| Abbr. | Title | Publication | Paper |
|-------|--------|-------------|--------|
| **LossyNeuralCompression** | **Lossy Neural Compression for Geospatial Analytics: A Review** | GRSM 2025 | [Lossy Neural Compression](https://ieeexplore.ieee.org/document/10934749) |
| **EarthEmbeddings** | **Earth Embeddings: Harnessing the Information in Earth Observation Data with Machine Learning** | SIGGRAPH Frontiers 2025 | [Earth Embeddings](https://dl.acm.org/doi/full/10.1145/3736539.3754446) |
| **EarthEmbeddings** | **Earth Embeddings:Towards AI-centric Representations of our Planet** | EarthArxiv 2025 | [Earth Embeddings](https://eartharxiv.org/repository/view/11083/) |
| **EarthEmbeddingsAsProducts** | **Earth Embeddings as Products: Taxonomy, Ecosystem, and Standardized Access** | IGARSS 2026 | [Earth Embeddings as Products](https://arxiv.org/abs/2601.13134) |
| **EarthEmbeddings** | **Earth Embeddings (book chapter)** | Arxiv 2026 | [Earth Embeddings](https://arxiv.org/abs/2608.03410) |
| **EarthEmbeddingsEnvironmentalRS** | **Earth Embeddings in Environmental Remote Sensing** | Arxiv 2026 | [Earth Embeddings Environmental RS](https://arxiv.org/abs/2611.13612) |

---

## 📡 2. Location Embeddings
*Methods that learn embeddings for coordinates, regions, or spatial contexts.*


| Abbr. | Title | Publication | Paper | Code | Dataset |
|-------|--------|-------------|--------|------|------|
| **GeoCLIP** | **GeoCLIP: Clip-Inspired Alignment between Locations and Images for Effective Worldwide Geo-localization** | NeurIPS 2023 | [GeoCLIP](https://arxiv.org/abs/2309.16020) | [Code](https://github.com/VicenteVivan/geo-clip) | null |
| **LocationEncoder** | **Geographic Location Encoding with Spherical Harmonics and Sinusoidal Representation Networks** | ICLR 2024 | [LocationEncoder](https://arxiv.org/abs/2310.06743) | [Code](https://github.com/marccoru/locationencoder) | null |
| **SatCLIP** | **SatCLIP: Global, General-Purpose Location Embeddings with Satellite Imagery** | AAAI 2025 | [SatCLIP](https://ojs.aaai.org/index.php/AAAI/article/view/32457) | [Code](https://github.com/microsoft/satclip) | null |
| **MoRA** | **MoRA: Mobility as the Backbone for Geospatial Representation Learning at Scale** | ICLR 2026 | [MoRA](https://arxiv.org/abs/2506.01297) | [Code](https://github.com/ylzhouchris/MoRA) | [Project Page](https://mora-embedding.github.io/) |
| **HybridSlepian** | **Localized, High-resolution Geographic Representations with Slepian Functions** | Arxiv 2026 | [HybridSlepian](https://arxiv.org/abs/2602.00392) | [Code](https://github.com/arjunarao619/SlepianPosEnc) | null |
| **LIANet** | **Location Is All You Need: Continuous Spatiotemporal Neural Representations of Earth Observation Data** | Arxiv 2026 | [LIANet](https://arxiv.org/abs/2604.07092) | [Code](https://github.com/mojganmadadi/LIANet) | [Dataset](https://drive.google.com/drive/folders/1YKtqOJsDsCeZ_k-cpG902H2V6FQdGkzr?usp=sharing) |
| **TTE** | **Tessellating The Earth** | ECCV 2026 | [TTE](https://arxiv.org/abs/2606.27514) | [Code](https://github.com/mvrl/TTE) | null |
| **MIND** | **MIND the Gap: A Geographic Implicit Neural Representation with Adjustable Spatial Scale** | Arxiv 2026 | [MIND](https://arxiv.org/abs/2609.25454) | [Code](https://github.com/taylor-geospatial/mind) | [Dataset](https://source.coop/tge-labs/mind) |
| **LoCA** | **LoCA: Enabling Multi-Modality in Geospatial Location Encoders** | Arxiv 2026 | [LoCA](https://arxiv.org/abs/2610.32894) | [Code](https://github.com/eleannavali/LoCA) | null |


---
## 🖼 3. Product Embeddings
*Methods that embed or represent individual data products into latent spaces suitable for geospatial analysis.*

| Abbr. | Title | Publication | Paper | Code | Dataset |
|-------|--------|-------------|--------|------|------|
| **CLAY Embeddings** | **Clay Model v0 Embeddings** | Source Cooperative 2024 | null | [Code](https://github.com/Clay-foundation) | [Dataset](https://source.coop/clay/clay-model-v0-embeddings) / [LGND Clay Embeddings - Sentinel2](https://source.coop/clay/lgnd-clay-v1-5-sentinel-2-l2a) |
| **Major TOM Embeddings** | **Global and Dense Embeddings of Earth: Major TOM Floating in the Latent Space** | Arxiv 2024 | [Arxiv Paper](https://arxiv.org/abs/2412.05600) | [Code](https://github.com/ESA-PhiLab/Major-TOM) | [Dataset](https://huggingface.co/Major-TOM) |
| **Earth Genome Embeddings** | **Embeddings for all** | null | [Medium 2025](https://medium.com/earthrisemedia/embeddings-for-all-0e0a29415b26) | null | [Dataset](https://source.coop/earthgenome/earthindexembeddings) |


<!-- ## ⏱️ 4. Temporal / Time-Series Embeddings
*Methods that embed or represent temporal sequences (e.g., satellite time-series) into latent spaces suitable for geospatial analysis.* -->

## 🧩 4. Aggregate / Multi-Observation Embeddings
*Methods that aggregate multiple observations — over time, sensors, or modalities — into a unified embedding representation (e.g., temporal sequences or multimodal stacks).*

| Abbr. | Title | Publication | Paper | Code | Dataset |
|-------|--------|-------------|--------|------|------|
| **PRESTO**| **Lightweight, Pre-trained Transformers for Remote Sensing Timeseries** | Arxiv 2023 | [PRESTO](https://arxiv.org/abs/2304.14065) | [Code](https://github.com/nasaharvest/presto) | null |
| **Copernicus-FM** | **Towards a Unified Copernicus Foundation Model for Earth Vision** | ICCV 2025 Oral | [Copernicus-FM](https://arxiv.org/abs/2503.11849) | [Code](https://github.com/zhu-xlab/Copernicus-FM) | [Copernicus-Embed-025deg](https://huggingface.co/datasets/wangyi111/Copernicus-Embed-025deg) |
| **TESSERA** | **TESSERA: Precomputed FAIR Global Pixel Embeddings for Earth Representation and Analysis** | Arxiv 2025 | [TESSERA](https://arxiv.org/abs/2506.20380) | [Code](https://github.com/ucam-eo/tessera) | [Python Library](https://github.com/ucam-eo/geotessera) |
| **AlphaEarth** | **AlphaEarth Foundations: An embedding field model for accurate and efficient global mapping from sparse label data** | Arxiv 2025 | [AlphaEarth](https://arxiv.org/abs/2507.22291) | null | [Google Satellite Embedding](https://developers.google.com/earth-engine/datasets/catalog/GOOGLE_SATELLITE_EMBEDDING_V1_ANNUAL) |
| **ESD** | **Democratizing planetary-scale analysis: An ultra-lightweight Earth embedding database for accurate and flexible global land monitoring** | Arxiv 2026 | [ESD](https://arxiv.org/abs/2601.11183) | [Code](https://github.com/shuangchencc/ESD) | [ESD Dataset](https://data-starcloud.pcl.ac.cn/iearthdata/64) |
| **TESSERAv2** | **TESSERA v2: Scaling Pixel-wise Earth Foundation Models** | Arxiv 2026 | [TESSERAv2](https://arxiv.org/abs/2607.03949) | [Code](https://github.com/ucam-eo/tessera) | null |
| **OlmoEarthv1.3** | **OlmoEarth v1.3: Embeddings** | Arxiv 2026 | [OlmoEarthv1.3](https://arxiv.org/abs/2610.32294) | [Code](https://github.com/allenai/olmoearth_pretrain) | [olmoearth-v1-3-embeddings](https://source.coop/olmoearth/olmoearth-v1-3-embeddings) |

---

## 🧠 5. Evaluation and Analysis of Embeddings
*Works that probe, benchmark, or visualize the behavior and quality of geospatial embeddings.*


| Abbr. | Title | Publication | Paper | Code / Benchmark |
|-------|--------|-------------|--------|------------------|
| **DCVA** | **Unsupervised Deep Change Vector Analysis for Multiple-Change Detection in VHR Images** | TGRS 2019 | [DCVA](https://ieeexplore.ieee.org/abstract/document/8608001) | null |
| **NeuCo-Bench** | **NeuCo-Bench: A Novel Benchmark Framework for Neural Embeddings in Earth Observation** | Arxiv 2025 | [NeuCo-Bench](https://arxiv.org/abs/2510.17914) | [Code](https://github.com/embed2scale/NeuCo-Bench) | null |
| **GeoINRID** | **Measuring the Intrinsic Dimension of Earth Representations** | Arxiv 2025 | [GeoINRID](https://arxiv.org/abs/2511.02101) | [Code](https://github.com/arjunarao619/GeoINRID) | [AlphaEarth on S2-100K dataset](https://drive.google.com/drive/folders/1USlgi7nRMqnsiJebLI4cplknVt9jWhpU?usp=sharing) |
| **NeurEO** | **NeurEO: dissecting Earth observation embeddings with computational neuroscience** | Eurips REO 2025 | [NeurEO](https://github.com/REO-workshop/2025-EurIPS-REO-workshop/blob/main/papers/NeurEO_Plas.pdf) | null |
| **Embed2ScaleWinner** | **Fused Foundation Model Embeddings for Earth Observation Compression: A Winning Solution to the Embed2Scale Challenge** | Eurips REO 2025 | [Embed2ScaleWinner](https://github.com/REO-workshop/2025-EurIPS-REO-workshop/blob/main/papers/Fused_Kerekes.pdf) | [Code](https://github.com/KerekesDavid/embed2scale-solution) |
| **PatchPooling** | **From Pixels to Patches: Pooling Strategies for Earth Embeddings** | Arxiv 2026 | [PatchPooling](https://arxiv.org/abs/2603.02080) | [Code](https://github.com/isaaccorley/geopool) |
| **EmbedEO** | **How To Embed Matters: Evaluation of EO Embedding Design Choices** | Arxiv 2026 | [EmbedEO](https://arxiv.org/abs/2603.10658) | null |
| **AlphaEarthInterpret** | **What on Earth is AlphaEarth? Hierarchical structure and functional interpretability for global land cover** | Arxiv 2026 | [AlphaEarthInterpret](https://arxiv.org/abs/2603.16911) | null |
| **EmbedUrban** | **Earth Embeddings Reveal Diverse Urban Signals from Space** | Arxiv 2026 | [EmbedUrban](https://arxiv.org/abs/2604.03456) | null |
| **EmbedComplementarity** | **Better Together: Evaluating the Complementarity of Earth Embedding Models** | Arxiv 2026 | [EmbedComplementarity](https://arxiv.org/abs/2605.18667) | [Code](https://github.com/vdplasthijs/better_together) |
| **LocEnc-XAI** | **What's in an Earth Embedding? An Explainability Analysis of Location Encoders** | Arxiv 2026 | [LocEnc-XAI](https://arxiv.org/abs/2606.24997) | [Code](https://github.com/sricke/explainable-earth-embeddings) |
| **TSA-Tessera** | **Temporal Sensitivity Analysis of Tessera Embeddings** | Arxiv 2026 | [TSA-Tessera](https://arxiv.org/abs/2608.27175) | null |
| **RGLE** | **Recoverable Geographic Location Information in Earth-Observation Embeddings** | Arxiv 2026 | [RGLE](https://arxiv.org/abs/2609.29151) | null |
| **PFFs** | **Planetary Feature Fields are Scalable Earth Representations** | Arxiv 2026 | [PFFs](https://arxiv.org/abs/2609.37784) | null |
| **E²Forecast** | **Forecasting Earth Surface Change in Embedding Space** | Arxiv 2026 | [E²Forecast](https://arxiv.org/abs/2611.02211) | [Code](https://github.com/ucam-eo/e2forecast) |
| **GEOSAE** | **Decomposing Earth Embeddings with Sparse Autoencoders** | Neurips 2026 Oral | [GEOSAE](https://arxiv.org/abs/2611.11398) | [Code](https://github.com/EarthyScience/geosae) |
| - | **Exploring complementarity towards enhanced remote sensing foundation models** | GIScience & Remote Sensing 2026 | [Paper](https://doi.org/10.1080/15481603.2026.2775164) | [Code](https://github.com/DavidePiccinini98/Complementarity_of_Remote_Sensing_Foundation_Models) |

---

## 🏆 6. Open Challenges and Competitions
*Active or past public challenges focused on geospatial embedding learning or evaluation.*


| Year | Challenge | Host / Platform | Link |
|------|------------|----------------|------|
| 2025 | **CVPR EARTHVISION: Embed2Scale Challenge** | CVPR EarthVision 2025 | [Embed2Scale](https://eval.ai/web/challenges/challenge-page/2465/overview) |
| 2025 | **TerraMind Blue-Sky Challenge Round 2: Team Urban Embeddings** | IBM & ESA Φ-lab | [TerraMind Challenge](https://huggingface.co/spaces/ibm-esa-geospatial/challenge) |
| 2026 | **Reaching new heights with GeoFM** | KTH & ITU & AI4Good & ESA Φ-lab | [GeoFM](https://challenges.philab.esa.int/portfolio/geoai/) |

---

## 🌎 7. Applications of Geospatial Embeddings
*Papers that use existing embeddings for mapping, retrieval, similarity search, or reasoning tasks.*


| Abbr. | Title | Publication | Paper | Code / Dataset |
|-------|--------|-------------|--------|----------------|
| - | **Cropland Mapping using Geospatial Embeddings** | Arxiv 2025 | [Paper](https://arxiv.org/abs/2511.02923) | [Code](https://nasaharvest.github.io/presto-embeddings/) |
| - | **Leveraging Compact Satellite Embeddings and Graph Neural Networks for Large-Scale Poverty Mapping** | Eurips REO 2025 | [Paper](https://arxiv.org/abs/2511.01408) | null |
| - | **Harvesting AlphaEarth: Benchmarking the Geospatial Foundation Model for Agricultural Downstream Tasks** | Arxiv 2025 | [Paper](https://arxiv.org/abs/2601.00857) | [Code](https://github.com/yuchima8/Harvest_AlphaEarth) |
| - | **From Landslide Conditioning Factors to Satellite Embeddings: Evaluating the Utilisation of Google AlphaEarth for Landslide Susceptibility Mapping using Deep Learning** | Arxiv 2026 | [Paper](https://arxiv.org/abs/2601.07268) | null |
| **EarthEmbeddingExplorer** | **EarthEmbeddingExplorer: A Web Application for Cross-Modal Retrieval of Global Satellite Images** | EGU26/ICLR26 ML4RS | [Paper](https://arxiv.org/abs/2603.29441) | [WebAPP](https://modelscope.ai/studios/Major-TOM/EarthEmbeddingExplorer/summary) |
| - | **Inferring Height from Earth Embeddings: First insights using Google AlphaEarth** | Arxiv 2026 | [Paper](https://arxiv.org/abs/2602.17250) | null |
| **RS-Embed** | **Any Model, Any Place, Any Time: Get Remote Sensing Foundation Model Embeddings On Demand** | SIGSPATIAL 2026 | [RS-Embed](https://arxiv.org/abs/2602.23678) | [Code](https://github.com/cybergis/rs-embed) |
| - | **Assessing the Effectiveness of Deep Embeddings for Tree Species Classification in the Dutch Forest Inventory** | Arxiv 2026 | [Paper](https://arxiv.org/abs/2508.18829) | [Code](https://github.com/wildflowers315/tree-species-classification-with-presto) |
| **SSDM** | **Structure-Semantic Decoupled Modulation of Global Geospatial Embeddings for High-Resolution Remote Sensing Mapping** | Arxiv 2026 | [SSDM](https://arxiv.org/abs/2604.19591) | null |
| - | **Characterizing Brazilian Atlantic Forest Restoration Outcomes with Geospatial AlphaEarth Embeddings** | ICLR ML4RS 2026 | [Paper](https://arxiv.org/abs/2605.05547) | null |
| - | **Do Foundation Model Embeddings Improve Cross-Country Crop Yield Generalisation? A Leave-One-Country-Out Evaluation in Sub-Saharan Africa** | Arxiv 2026 | [Paper](https://arxiv.org/abs/2605.08113) | [Code](https://github.com/yoadjei/yield-africa) |
| - | **Geospatial foundation-model embeddings improve population estimation unevenly across space and scale** | Arxiv 2026 | [Paper](https://arxiv.org/abs/2605.01650) | [Code](https://github.com/WB-zhang94/Benchmark-PDFM-in-population-modelling) |
| **DFR-Gemma** | **Enabling Intrinsic Reasoning over Dense Geospatial Embeddings with DFR-Gemma** | Arxiv 2026 | [Paper](https://arxiv.org/abs/2604.07490) | null |
| - | **Characterizing AlphaEarth Embedding Geometry for Agentic Environmental Reasoning** | Arxiv 2026 | [Paper](https://arxiv.org/abs/2604.18715) | null |
| - | **Continuous biome representations from Earth observation embeddings** | Arxiv 2026 | [Paper](https://arxiv.org/abs/2606.11510) | null |
| - | **Embeddings based Anomaly Detection for Cleaning Global Crop Type Reference Datasets** | ECCV Terrabytes II 2026 | [Paper](https://arxiv.org/abs/2607.23908) | [Code](https://github.com/WorldCereal/EBA_detector) |
| - | **Above-ground Biomass Estimation with Geospatial Foundation Models** | Arxiv 2026 | [Paper](https://arxiv.org/abs/2608.04792) | [Code](https://github.com/ghjuliasialelli/AGBD-GFMs) |
| - | **Earth observation embeddings are effective sub-grid descriptors for probabilistic weather downscaling** | Arxiv 2026 | [Paper](https://arxiv.org/abs/2608.12271) | null |
| - | **Planetary Prediction Engine: Autonomous Geospatial Prediction via Intelligent Data Selection and Foundation Model Embeddings** | Arxiv 2026 | [Paper](https://arxiv.org/abs/2608.26088) | [Blog](https://research.google/blog/planetary-prediction-engine-automating-global-models-via-earth-ai/) |
| - | **How Reliable Are Geospatial Foundation Model Embeddings for Cross-City Urban Mapping?** | GRSL 2026 | [Paper](https://ieeexplore.ieee.org/abstract/document/11684796) | null |
| - | **Annual geospatial foundation model embeddings for landslide susceptibility assessment in Taiwan** | npj Natural Hazards 2026 | [Paper](https://www.nature.com/articles/s44304-026-00268-7) | [Code](https://github.com/jcfang17/landslide-aef-taiwan) |
| - | **Beyond Standalone Geo-Embeddings: Weighted Multi-Model Ensemble Prediction for Tropical Land-Cover Mapping** | Remote Sensing 2026 | [Paper](https://www.mdpi.com/2072-4292/18/17/2952) | [Code](https://github.com/AlessHav/MapNorthMadagascar) |
| - | **Geospatial embeddings detect old-growth forests but buffered spatial validation narrows their advantage over Sentinel features** | Arxiv 2026 | [Paper](https://arxiv.org/abs/2609.28194) | [Code](https://github.com/ratsakatika/detecting-old-growth-forests) |
| - | **VegBench: Geospatial Foundation Model Embeddings Cannot Classify Fine-Scale Vegetation (Yet)** | ECCV CV4E 2026 | [Paper](https://openreview.net/forum?id=3SsmemKYL7) | null |
| - | **From Foundation Embeddings to Cropland Maps: Label Efficiency, Temporal Transferability and Independent Human Validation** | Arxiv 2026 | [Paper](https://arxiv.org/abs/2609.17138) | [Code](https://github.com/Black-Lights/alphaearth-cropland-maine) |
| - | **Geospatial foundation models enable data-efficient tree species mapping in temperate mountain forests** | Science of Remote Sensing 2026 | [Paper](https://www.sciencedirect.com/science/article/pii/S2666017226001045?__cf_chl_tk=rSL2hc9n6PD3KnKW21oaJz1VRasLbz8nKzhBiI4J90k-1790947108-1.0.1.1-jTideBfMqWVUsQdIWzpTSdH1JQwX4wjdEgdKwT_EXuA) | [Code](https://github.com/PatBall1/trentino-trees) |
| - | **Annual Earth-observation embeddings encode wildfire disturbance and support simplified burned area mapping** | Arxiv 2026 | [Paper](https://arxiv.org/abs/2609.25731) | null |
| - | **Extending Dynamic World Surface Water Mapping to Sentinel-1 with AlphaEarth Embeddings** | Arxiv 2026 | [Paper](https://arxiv.org/abs/2610.06704) | [Code](https://github.com/Rohit18/surfaceWaterMappingGlobal/tree/v1.0) |
| - | **High-resolution European soil property maps based on LUCAS and AlphaEarth Foundations satellite embeddings** | Scientific Data 2026 | [Paper](https://www.nature.com/articles/s41597-026-08273-1) | [Code](https://zenodo.org/records/21281853) |
| - | **Evaluating AlphaEarth Embeddings for Crop Classification: Separability, Temporal Dynamics, and Cross-Regional Transferability** | Arxiv 2026 | [Paper](https://arxiv.org/abs/2610.36857) | null |
| - | **National-scale mapping of tree species composition in Switzerland from high-resolution aerial imagery and multimodal data** | Arxiv 2026 | [Paper](https://arxiv.org/abs/2611.08095) | [Code](https://github.com/yixin-zhou/swiss-tree-species-mapping) |
| - | **National-Scale Crop Type Mapping in Morocco Using Google AlphaEarth Foundations Embeddings and the Fields of the World Field Boundary Map** | GeoAI4SD 2026 | [Paper](https://arxiv.org/abs/2611.12681) | null |
| - | **Shortcut Learning in Geospatial Foundation Model Embeddings for Cross-Disaster Damage Assessment** | 	NeurIPS REO 2026 | [Paper](https://arxiv.org/abs/2610.13766) | [Code](https://github.com/alishibli97/gfm-shortcut-learning) |
| - | **OCELOT: Planetary-Scale Species Distribution Modeling with Satellite Foundation Embeddings** | Arxiv 2026 | [Paper](https://arxiv.org/abs/2611.00284) | null |
| - | **Earth embeddings are decomposable records of the land surface** | Arxiv 2026 | [Paper](https://arxiv.org/abs/2610.32617) |null |

---

## 🌐 8. Related Works (for context)
<!-- *Representation learning or foundation model papers that produce embeddings but are not embedding-centric.* -->
*Broader studies on representation learning and multimodal embeddings that provide conceptual context for geospatial embedding research.*

### 🛰️ 8.1 Remote Sensing Representation Learning
<!-- *Selected examples of representation learning works in EO and remote sensing.* -->
*Representative works on large-scale or foundational representation learning in Earth observation — including early frameworks and recent foundation models.*

> For a more comprehensive collection of remote sensing foundation models, see
> **[Awesome Remote Sensing Foundation Models](https://github.com/Jack-bo1220/Awesome-Remote-Sensing-Foundation-Models)**.

| Abbr. | Title | Publication | Paper | Code |
|-------|--------|-------------|--------|------|
| **MOSAIKS** | **A generalizable and accessible approach to machine learning with global satellite imagery** | Nature Comm. 2021 | [MOSAIKS](https://www.nature.com/articles/s41467-021-24638-z) | [Code](https://github.com/Global-Policy-Lab/mosaiks-paper) |
| **SeCo** | **Seasonal Contrast: Unsupervised Pre-Training from Uncurated Remote Sensing Data** | ICCV 2021 | [SeCo](https://arxiv.org/abs/2103.16607) | [Code](https://github.com/ServiceNow/seasonal-contrast) |
| **SatMAE** | **SatMAE: Pre-training Transformers for Temporal and Multi-Spectral Satellite Imagery** | NeurIPS 2022 | [SatMAE](https://arxiv.org/abs/2207.08051) | [Code](https://github.com/sustainlab-group/SatMAE) |
| **Galileo** | **Galileo: Learning Global & Local Features of Many Remote Sensing Modalities** | ICML 2025 | [Galileo](https://arxiv.org/abs/2502.09356) | [Code](https://github.com/nasaharvest/galileo) |
| **GAIR** | **GAIR: Improving Multimodal Geo-Foundation Model with Geo-Aligned Implicit Representations** | Arxiv 2025 | [GAIR](https://arxiv.org/abs/2503.16683) | null |
| **OlmoEarth** | **OlmoEarth** | Arxiv 2025 | [OlmoEarth](https://arxiv.org/abs/2511.13655) / [Project Page](https://allenai.org/blog/olmoearth-embeddings) | [Code](https://github.com/allenai/olmoearth_pretrain) / [Python Library](https://github.com/allenai/rslearn/blob/master/docs/examples/OlmoEarthEmbeddings.md) |
| - | **How Much of a Model Do We Need? Redundancy and Slimmability in Remote Sensing Foundation Models** | NeurIPS 2026 | [Paper](https://arxiv.org/abs/2601.22841) | null |
| - | **LEPA: Learning Geometric Equivariance in Satellite Remote Sensing Data with a Predictive Architecture** | Arxiv 2026 | [Paper](https://arxiv.org/abs/2603.07246) | [Code](https://github.com/embed2scale/LEPA) |
| **TerraCodec** | **TerraCodec: Compressing Optical Earth Observation Data** | Arxiv 2025 | [Paper](https://arxiv.org/abs/2510.12670) | [Code](https://github.com/IBM/TerraCodec) |
| **HideAndSeek** | **Hide and Seek: Investigating Redundancy in Earth Observation Imagery** | Arxiv 2026 | [Paper](https://arxiv.org/abs/2603.13524) | null |
| - | **No One Knows the State of the Art in Geospatial Foundation Models** | NeurIPS 2026 Position | [Paper](https://arxiv.org/abs/2605.12678) | [Code](https://github.com/taylor-geospatial/gfm-leaderboard) |
| - | **Pretrain Where? Investigating How Pretraining Data Diversity Impacts Geospatial Foundation Model Performance** | CVPR EarthVision 2026 | [Paper](https://arxiv.org/abs/2604.21104) | [Code](https://github.com/kerner-lab/pretrain-where) |
| **Tempov** | **A satellite foundation model for improved wealth monitoring** | Arxiv 2026 | [Paper](https://arxiv.org/abs/2604.23166) | null |
| **EarthShift** | **EarthShift: a benchmark for measuring robustness to real-world distribution shifts in Earth observation** | Arxiv 2026 | [Paper](https://arxiv.org/abs/2605.29330) | [Code](https://earthshift.github.io/) |
| **BeyondAccuracy** | **Beyond Accuracy: Assessing Calibration of Geospatial Foundation Models and Their Sensitivity to Distribution Shifts** | Arxiv 2026 | [BeyondAccuracy](https://arxiv.org/abs/2608.16614) | null |
| - | **Operational HPC lessons learnt training the Tessera geospatial foundation model series** | Arxiv 2026 | [Paper](https://www.cl.cam.ac.uk/~avsm2/tessera-hpc-report-20260922.pdf) | null |


### 🔄 8.2 General Multimodal Embedding and Modality Gap Studies
*Works that investigate or analyze the latent space gap between visual and textual modalities — relevant for understanding cross-modal geospatial embeddings.*

| Abbr. | Title | Publication | Paper | Code |
|-------|--------|-------------|--------|------|
| **ModalityGap** | **Mind the Gap: Understanding the Modality Gap in Multi-modal Contrastive Representation Learning** | NeurIPS 2022 | [ModalityGap](https://openreview.net/forum?id=S7Evzt9uit3) | [Code](https://github.com/Weixin-Liang/Modality-Gap) |
| **DinoVision** | **Into the Rabbit Hull: From Task-Relevant Concepts in DINO to Minkowski Geometry** | Arxiv 2025 | [DinoVision](https://arxiv.org/abs/2510.08638) | [Code](https://github.com/KempnerInstitute/dinovision) |


### 🌋 8.3 Potentially Interesting Works
*Applied or thematic studies that are not embedding-centric but highlight promising directions or use cases for geospatial representation learning (e.g., disaster response, environmental monitoring, planetary mapping).*

| Abbr. | Title | Publication | Paper | Code |
|-------|--------|-------------|--------|------|
| - | **The Potential of Copernicus Satellites for Disaster Response: Retrieving Building Damage from Sentinel-1 and Sentinel-2** | Arxiv 2025 | [Paper](https://arxiv.org/abs/2511.05461) | [Code](https://github.com/olidietrich/xbd-s12) |
| - | **Landslide Hazard Mapping with Geospatial Foundation Models: Geographical Generalizability, Data Scarcity, and Band Adaptability** | Arxiv 2025 | [Paper](https://arxiv.org/abs/2511.04474) | null |
| - | **On the Generalizability of Foundation Models for Crop Type Mapping** | IGARSS 2025 | [Paper](https://arxiv.org/abs/2409.09451) | [Code](https://github.com/yichiac/crop-type-transfer-learning) |
| - | **Deploying Geospatial Foundation Models in the Real World: Lessons from WorldCereal** | ICML Terrabytes 2025 | [Paper](https://arxiv.org/abs/2508.00858) | null |
| **DORA** | **Can LLM Agents Respond to Disasters? Benchmarking Heterogeneous Geospatial Reasoning in Emergency Operations** | Neurips 2026 Oral | [DORA](https://arxiv.org/abs/2605.11633) | [Code](https://github.com/Junjue-Wang/DORA) |
| **RSI4EO** | **The Last Remote Sensing Model Built by Humans? Casting Any Earth Observation Task as Recursive Self-Improvement** | Arxiv 2026 | [RSI4EO](https://arxiv.org/abs/2610.18845) | [Code](https://github.com/Yokoya-Lab-UTokyo/RSI4EO) |

---

## 🤝 Contributing
Pull requests welcome!

Please add only works that **explicitly discuss or apply geospatial embeddings** — their definition, analysis, evaluation, or use.

## 🔖 Citation
If you use this list in your research, please consider citing our paper:
```bibtex
@unpublished{fang2026earth,
    author = {Heng Fang and Adam J. Stewart and Isaac Corley and Xiao Xiang Zhu and Hossein Azizpour},
    title = {Earth Embeddings as Products: Taxonomy, Ecosystem, and Standardized Access},
    note = {arXiv preprint arXiv:2601.13134},
    month = jan,
    year = {2026}
}
```

```bibtex
@unpublished{stewart2026earth,
  author = {Adam J. Stewart and Heng Fang and Isaac Corley and Xiao Xiang Zhu},
  title = {Earth Embeddings},
  note = {arXiv preprint arXiv:2608.03410},
  month = aug,
  year = {2026}
}
```
