## 1. Dataset Generation

The dataset consists of simulated strong gravitational lens images. Each image is a single-channel (grayscale) image with a resolution of \(96 \times 96\) pixels.

Three separate datasets were used:

| Dataset | Number of images | Random seed |
|---|---:|---:|
| Training | 20,000 | 1 |
| Validation | 5,000 | 2 |
| Testing | 5,000 | 3 |

The random seeds were set to ensure reproducibility of the generated datasets.

Each image is associated with seven target parameters:

1. Einstein radius ((\theta_E\))
2. Ellipticity components (\(e_1, e_2\))
3. External shear components (\(\gamma_1, \gamma_2\))
4. Lens centre coordinates ((x, y\))

The image arrays have the shape \((N, 1, 96, 96)\), while the corresponding label arrays have the shape \((N, 7)\), where \(N\) is the number of images in the respective dataset.


<img width="1247" height="182" alt="label_distributions" src="https://github.com/user-attachments/assets/b02cef31-8fb0-4dbc-964c-bd7988b912d7" />

For einstein ring = 3 arcsec Prediction will be incorrect because we have trained the network for Einstein radius of ramge 0.6 to 2 arcsec so the value it predicted can be biased towards the range it is trained on.

### 1.2 Effect of Changing Lens Parameters

The noise-free images show how changing individual parameters affects the appearance of a gravitational lens.

<img width="992" height="757" alt="parameter_effects" src="https://github.com/user-attachments/assets/0367805c-74d4-40fa-aa1e-b43d668fe6a1" />

- **Einstein radius (\(\theta_E\)):** Changing it changes the radius of the Einstein ring.
- **Ellipticity (\(e_1\)):** Changing it introduces distortions in the shape of the ring.
- **External shear (\(\gamma_1\)):** Changing it also distorts the ring and changes its appearance.
- **Source position (\(src_x\)):** Moving the source away from the centre changes the symmetry and brightness distribution of the resulting arcs.

The two parameters with the most similar effects are \(e_1\) and \(\gamma_1\). Both produce similar distortions in the Einstein ring. This suggests a degeneracy between ellipticity and external shear, making it difficult to measure their individual values independently from the image.

### 1.3 Effect of Image Boundaries on Large Einstein Radii

For a circular lens, the outer image forms at a distance of \(\theta_E+\beta\) from the lens centre, where \(\beta\) is the distance between the source and lens centres.

The fraction of test systems satisfying \(\theta_E+\beta>2.4\) arcsec was calculated to be **0.1408 (14.08%)**.

Since the images extend only 2.4 arcsec from the centre along each axis, the outer images of these systems may extend beyond the image boundaries and become partially cut off.

This can affect the measurement of large Einstein radii because the CNN may not see the complete Einstein ring. As a result, it may underestimate the Einstein radius.


## 3. My Own CNN

**Architecture:** My CNN consists of three convolutional layers without skip connections. Each layer is followed by Batch Normalisation and ReLU activation. The number of channels increases as:

`1 → 16 → 32 → 64`

All three convolutional layers use a stride of 2, reducing the image dimensions from \(96\times96\) to \(12\times12\). The final feature map of size \(64\times12\times12\) is flattened and passed through two fully connected layers:

`Linear(9216 → 128) → ReLU → Linear(128 → 1)`

The network predicts only the Einstein radius, \(\theta_E\).

**Training:** The network was trained for 10 epochs using the AdamW optimiser, a learning rate of \(10^{-3}\), batch size 128 and MSE loss on the scaled Einstein radius.

### Training and Validation Loss


<img width="667" height="485" alt="custom_cnn_loss" src="https://github.com/user-attachments/assets/e29de751-de55-4c5e-a960-ae33ee93bab8" />

### Predicted versus True Einstein Radius

<img width="672" height="517" alt="custom_cnn_predictions" src="https://github.com/user-attachments/assets/571fac35-d812-4137-84d0-a8be4f4e2b1d" />

The RMS error on the test set was **0.0606 arcsec**, compared with **0.4057 arcsec** when always predicting the training-set mean.
 Most predictions lie close to the diagonal reference line, indicating good agreement between predicted and true Einstein radii. The network performs considerably better than the mean-prediction baseline. Some scatter is still present, particularly towards larger Einstein radii.

 The training loss decreases continuously, showing that the network is learning from the training data. The validation loss decreases initially but then fluctuates and becomes relatively stable. The gap between the two curves suggests that the network may be beginning to overfit the training data.

## 4. Reference ResNet

**Architecture:** The reference network is a residual CNN (ResNet) that uses skip connections. These connections allow the input of a residual block to bypass its convolutional layers and be added to the block's output. This helps information and gradients flow through the network during training. Unlike my CNN, the reference network predicts all seven lens parameters: \(\theta_E\), \(e_1\), \(e_2\), \(\gamma_1\), \(\gamma_2\), \(x\) and \(y\).

### Training and Validation Loss

)
<img width="710" height="480" alt="resnet_loss" src="https://github.com/user-attachments/assets/38a4edb9-a516-46c1-bc7e-0135bd367c3e" />

### Predicted versus True Parameters

<img width="1736" height="232" alt="resnet_predictions" src="https://github.com/user-attachments/assets/bf539b38-39dd-4fd8-9833-30f1a48112d9" />

### Test Set RMS Errors

| Parameter | RMS error | Ratio |
|---|---:|---:|
| \(\theta_E\) | 0.0505 | 0.125 |
| \(e_1\) | 0.0659 | 0.441 |
| \(e_2\) | 0.0596 | 0.400 |
| \(\gamma_1\) | 0.0306 | 0.613 |
| \(\gamma_2\) | 0.0327 | 0.656 |
| \(center_x\) | 0.0245 | 0.850 |
| \(center_y\) | 0.0253 | 0.874 |

The training loss decreases steadily throughout the 30 epochs. However, the validation loss fluctuates considerably and does not show a consistent decrease. This indicates that the network continues to fit the training data, while its performance on unseen validation data does not improve correspondingly. This suggests overfitting.

The Einstein radius has the lowest error ratio (0.125), indicating the best relative prediction accuracy. The ellipticity components also show relatively good accuracy. The external shear components have higher error ratios, while the lens centre coordinates have the highest ratios (0.850 and 0.874). Therefore, the centre coordinates are the most difficult parameters to predict relative to their respective standard deviations.

## 5. Error Analysis

### 5.1 Error in Einstein Radius against Source Parameters

The reference ResNet was used to investigate how the prediction error in the Einstein radius varies with source brightness, the true Einstein radius and the distance between the source and lens centres.

<img width="1736" height="232" alt="resnet_predictions" src="https://github.com/user-attachments/assets/54136437-1685-44eb-a1e8-b0bfa454dc5f" />

These plots help examine whether the prediction error is related to the brightness of the source, the size of the Einstein radius or the source's position relative to the lens centre.

### 5.2 Test Images with the Largest Prediction Errors

The 12 test images with the largest errors in the Einstein radius were selected and displayed along with their true and predicted Einstein radii.

<img width="1552" height="566" alt="largest_errors" src="https://github.com/user-attachments/assets/960a2ce2-ae39-4846-b9ee-eda83a1052ce" />

The most difficult images for the network are those with faint, incomplete or poorly defined Einstein rings. Images with weak source brightness, blurred arcs or only small visible portions of the ring make it difficult to identify the lensing features and estimate the Einstein radius accurately.

For images with clear and well-defined Einstein rings or arcs, large prediction errors are more likely to be due to limitations of the network. However, for images with faint, incomplete or barely visible arcs, the errors are more likely to result from insufficient information in the images themselves. Since the lensing structure cannot be clearly identified, even a well-trained network may struggle to estimate the Einstein radius accurately.


## 6. Testing on Realistic Images

A new test dataset containing 2,000 images was generated using `lens_light=True` and `psf_moffat=True`, with a new random seed (4).

The already trained reference ResNet was applied to this dataset without retraining.

### 6.1 Predicted versus True Parameters

<img width="846" height="605" alt="realistic_test_predictions" src="https://github.com/user-attachments/assets/e2b55147-eaeb-4cef-976f-eaa50dc846b4" />

### 6.2Comparison of RMS Errors

| Parameter | Original test set | Realistic test set |
|---|---:|---:|
| \(\theta_E\) | 0.0505 | 0.4973 |
| \(e_1\) | 0.0659 | 0.1502 |
| \(e_2\) | 0.0596 | 0.1204 |
| \(\gamma_1\) | 0.0306 | 0.0654 |
| \(\gamma_2\) | 0.0327 | 0.0700 |
| \(center_x\) | 0.0245 | 0.0320 |
| \(center_y\) | 0.0253 | 0.0350 |

The RMS errors increase for all seven parameters when the network is tested on realistic images. The largest increase occurs for the Einstein radius, whose RMS error rises from 0.0505 to 0.4973.

1. **Lens light:** Light emitted by the lens galaxy can overlap with the Einstein ring, making it harder for the network to distinguish the ring and identify its structure accurately.
2. **Different PSF profiles:** The original dataset uses a Gaussian PSF, whereas the realistic dataset uses a Moffat PSF. These profiles spread light differently, changing the appearance of the images and making interpretation more difficult.

two ways to improve the performance of the network on realistic images.

1. Include lens light and different PSF profiles, such as Gaussian and Moffat, during training so the network learns from a wider variety of image conditions.
2. Fine-tune the existing network using a dataset containing realistic images with lens light and different PSF profiles.
    
