# Project 01 — ResNet-50 + Cosine Similarity

## Objective

Build a basic object re-identification system using a pretrained
ResNet-50 for feature extraction and cosine similarity for identity
matching, without additional model training.

## Step 1 — Dataset Preparation

- [x] Download the Market-1501 dataset.
- [x] Understand the dataset structure.
- [x] Understand identity IDs and camera IDs.
- [x] Understand the training, query and gallery sets.
- [x] Load and visualize sample images.

## Step 2 — Image Preprocessing

- [x] Resize images to a consistent size (256 × 128).
- [x] Convert images into tensors.
- [x] Apply ImageNet normalization.
- [x] Implement a custom Dataset.
- [x] Implement a DataLoader for batch processing.

## Step 3 — Feature Extraction

- [x] Study the ResNet-50 architecture.
- [x] Load ImageNet-pretrained ResNet-50.
- [x] Remove the final classification layer.
- [x] Set the model to evaluation mode.
- [x] Extract 2048-dimensional feature embeddings.
- [x] Extract embeddings for all query and gallery images.
- [ ] Apply L2 normalization to the embeddings.
- [ ] Store embeddings with their corresponding image paths,
      identity IDs and camera IDs.

## Step 4 — Similarity Matching

- [ ] Understand cosine similarity mathematically.
- [ ] Calculate cosine similarity between two image embeddings.
- [ ] Calculate similarity between a query and all gallery embeddings.
- [ ] Construct a query-gallery similarity matrix.
- [ ] Rank gallery images by similarity scores.
- [ ] Retrieve the top-K most similar images.

## Step 5 — Visualization

- [ ] Display the query image.
- [ ] Display the top 10 retrieved gallery images.
- [ ] Display similarity scores.
- [ ] Highlight correct and incorrect identity matches.
- [ ] Visualize feature distributions using t-SNE.

## Step 6 — Performance Evaluation

- [ ] Understand Cumulative Matching Characteristics (CMC).
- [ ] Understand Average Precision (AP).
- [ ] Follow the Market-1501 evaluation protocol.
- [ ] Exclude invalid gallery matches according to the protocol.
- [ ] Calculate Rank-1 accuracy.
- [ ] Calculate Rank-5 accuracy.
- [ ] Calculate Rank-10 accuracy.
- [ ] Calculate mean Average Precision (mAP).

## Step 7 — Experiments

- [ ] Compare cosine similarity with Euclidean distance.
- [ ] Compare normalized and non-normalized embeddings.
- [ ] Compare pretrained and randomly initialized ResNet-50.
- [ ] Investigate incorrect retrieval results.
- [ ] Investigate the impact of viewpoint changes.
- [ ] Document experimental results and observations.

## Expected Outcomes

- Understand the fundamental ReID pipeline.
- Understand feature extraction and embeddings.
- Understand similarity-based image retrieval.
- Understand ReID evaluation metrics.
- Establish a pretrained, non-adapted baseline for future experiments.

## Constraints

- No additional model training.
- No identity classification loss.
- No triplet loss.
- No domain adaptation.
- No target identity labels used for feature learning or matching.

## Next Project

Supervised Person ReID using ResNet-50 with cross-entropy
loss and triplet loss.