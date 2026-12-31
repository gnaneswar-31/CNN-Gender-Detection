# CNN Gender Detection — Dataset

This project uses face images grouped into two classes: **female** and **male**.

## Dataset download links

### Recommended dataset
- [Gender Classification Dataset — Kaggle (Cashutosh)](https://www.kaggle.com/datasets/cashutosh/gender-classification-dataset)

This dataset is referenced by other gender-classification projects that organize the images into separate `female` and `male` folders. Sign in to Kaggle if required, download the dataset, and check its licence and terms before reuse or redistribution.

### Alternative dataset
- [Gender Detection — 20K CelebA Images (Kaggle)](https://www.kaggle.com/datasets/ashishjangra27/gender-detection-20k-images-celeba)

This is an alternative image dataset. Its directory structure may differ, so you may need to reorganize or adapt the notebook's paths before using it.

## Required folder structure for this notebook

The notebook currently uses these Windows paths:

```python
path_female = "D:/Gender Detection/female/"
path_male = "D:/Gender Detection/male/"
```

After downloading and extracting the recommended dataset, arrange the image files like this:

```text
Gender Detection/
├── female/
│   ├── image_001.jpg
│   ├── image_002.jpg
│   └── ...
└── male/
    ├── image_001.jpg
    ├── image_002.jpg
    └── ...
```

Update `path_female` and `path_male` in the notebook if you store the folders in a different location.

## Important notes

- This GitHub folder contains dataset download references and setup instructions; the image files themselves have **not** been uploaded.
- Do not commit large dataset archives or image collections unless you have permission and the dataset licence allows redistribution.
- Respect the dataset provider's licence, attribution requirements, and privacy terms.
- The notebook labels female images as `0` and male images as `1`; keep the class folders consistent with that mapping.
