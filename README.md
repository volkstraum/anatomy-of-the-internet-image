# Anatomy of the Internet Image

An empirical and conceptual investigation into what constitutes an “image” on the contemporary web, examined through large-scale visual embeddings and clustering.

This project asks a deceptively simple question: **if we sample images from the internet at scale, what kinds of visual structures actually emerge?** This work surfaces the infrastructural and invisible images that quietly dominate the web.

The repository accompanies the paper *Anatomy of the Internet Image* and contains the full data processing, embedding, clustering, and visualization pipeline used in the analysis.

---

## Project Overview

Images are often treated as cultural artifacts: photographs, illustrations, artworks. However, much of the web is built on images that are rarely *seen* as images at all.

This project constructs a dataset of internet images by:
- Crawling external links from random Wikipedia pages
- Extracting `<img>` elements and metadata
- Embedding images using CLIP
- Analyzing the resulting embedding space through dimensionality reduction and clustering

As it is impossible for one to conjure distinct categories of the greater wide web, the project examines **what groupings emerge naturally** from the statistical structure of the data by using machine learning algorithms to process patterns and categories.

---

## Methodology

### 1. Data Collection
- Images are scraped from external links referenced by randomly selected Wikipedia articles.
- Approximately 9,000 images are collected.
- Metadata is stored in `metadata.jsonl`, including:
  - image dimensions
  - file size
  - captions (when available)
  - source URL
  - language tags (when available)

This sampling strategy intentionally inherits Wikipedia’s informational bias, foregrounding functional imagery over vernacular or affective content.

### 2. Representation: CLIP Embeddings
- Each image is embedded using **CLIP ViT-L/14**, producing a 768-dimensional vector.
- CLIP embeddings are treated as a *semantic coordinate system* rather than a neutral representation.
- No additional normalization is applied beyond CLIP’s native L2 normalization.

### 3. Dimensionality Reduction
- **PCA** is applied to reduce the embedding dimensionality (typically to 128 components).
- PCA serves two purposes:
  - Noise reduction
  - Computational feasibility for clustering and visualization

- **t-SNE** is used exclusively as a *visualization heuristic*, preserving local neighborhood structure while intentionally sacrificing global geometry.

---

### 4. Clustering
Two clustering approaches are explored:

- **K-Means**
  - Used as an initial baseline.
  - Evaluated across multiple values of *k* using silhouette scores.
  - Produces unstable and often arbitrary partitions due to the continuous nature of CLIP space.

- **HDBSCAN**
  - Density-based clustering that allows for noise.
  - Produces fewer, more coherent clusters.
  - Leaves a large portion of images unassigned, reflecting ambiguity rather than forcing categorization.

The contrast between these methods is itself part of the investigation.

---

### 5. Visualization
- A 2D t-SNE projection is rendered using **Bokeh**.
- Each point corresponds to an image embedding.
- Hover interactions display image thumbnails and cluster assignments.
- Color encodes cluster membership.

This visualization functions as an exploratory interface rather than a definitive map.

---

## Key Observations

- The most statistically dominant clusters consist of **low-complexity images**:
  - logos
  - icons
  - UI elements
  - blank or near-blank placeholders
- Many clusters are defined less by subject matter and more by:
  - resolution
  - aspect ratio
  - color uniformity
  - reuse across sites
- Expressive or aesthetic images appear as **outliers**, not the norm.
- The “average image” of the web is infrastructural rather than cultural.

These findings suggest that the ontology of digital images must account for the invisible systems that scaffold online interaction.


---

## Notes on Limitations

- The dataset is not representative of all internet imagery.
- Social media platforms were excluded due to API and scraping restrictions.
- CLIP introduces pretrained assumptions that shape the embedding geometry.
- Ethical and legal constraints necessarily limit what kinds of images can be collected.

These constraints are not incidental; they actively shape the results and are treated as part of the analysis.

---

## Future Directions

- Training a vision model directly on the collected dataset to remove CLIP priors
- Expanding data sources beyond Wikipedia-adjacent links
- Quantifying the divide between infrastructural and aesthetic images
- Introducing temporal analysis to examine how image ecologies evolve

---

## Citation

If you reference this work, please cite the accompanying paper:

> Chen, Raymond. *Anatomy of the Internet Image*. 2025.

---

## Author

**Sifan (Raymond) Chen**  
MA in Digital Studies: AI & Language  
University of Chicago  

GitHub: https://github.com/volkstraum

