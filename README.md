# Custom Blocks

Custom blocks let you extend Edge Impulse Studio with your own transformation, synthetic data, labeling, processing, learning, and deployment steps. See the [custom blocks documentation](https://docs.edgeimpulse.com/docs/edge-impulse-studio/organizations/custom-blocks) to learn how they work.

This page lists the public custom block example repositories in this GitHub organization. Block collections bundle several related blocks in one repository, and individual blocks are grouped by type below.

<!-- Generated from blocks.json by scripts/generate-readme.py. Do not edit by hand. -->

## Block collections

| Block | Description |
| --- | --- |
| [custom-blocks-akida](https://github.com/edgeimpulse/custom-blocks-akida) | Collection of custom learning and deployment blocks that train AkidaNet image classifiers with BrainChip MetaTF for Akida hardware |
| [deployment-blocks-syntiant](https://github.com/edgeimpulse/deployment-blocks-syntiant) | Collection of custom deployment blocks that build firmware you can customize for Syntiant hardware, including the Arduino Nicla Voice |
| [learning-blocks-sklearn-linear-models](https://github.com/edgeimpulse/learning-blocks-sklearn-linear-models) | Collection of custom learning blocks that train scikit-learn linear, logistic, and ridge regression and classification models |
| [processing-blocks](https://github.com/edgeimpulse/processing-blocks) | Collection of the built-in processing blocks, for reference when building custom processing blocks |
| [transformation-blocks](https://github.com/edgeimpulse/transformation-blocks) | Collection of custom transformation blocks that import, merge, resample, split, and sync organization datasets |

## Individual blocks

### Deployment blocks

| Block | Description |
| --- | --- |
| [deployment-block-gradcam](https://github.com/edgeimpulse/deployment-block-gradcam) | Custom deployment block that exports your test dataset with Grad-CAM heatmap overlays for image models |
| [deployment-block-multi-impulse](https://github.com/edgeimpulse/deployment-block-multi-impulse) | Custom deployment block that merges impulses from multiple projects into a single deployment |
| [deployment-block-python](https://github.com/edgeimpulse/deployment-block-python) | Custom deployment block written in Python that builds a standalone Linux application |
| [deployment-block-ros2](https://github.com/edgeimpulse/deployment-block-ros2) | Custom deployment block that packages your model into a ROS 2 package ready to build with colcon |

### Labeling blocks

| Block | Description |
| --- | --- |
| [labeling-block-audio-spectrogram-transformer](https://github.com/edgeimpulse/labeling-block-audio-spectrogram-transformer) | Custom AI labeling block that labels audio samples with an Audio Spectrogram Transformer (AST) model trained on AudioSet |
| [labeling-block-bounding-box-relabeling-gpt4o](https://github.com/edgeimpulse/labeling-block-bounding-box-relabeling-gpt4o) | Custom AI labeling block that relabels or removes existing bounding boxes with GPT-4o |
| [labeling-block-bounding-box-validation-gpt4o](https://github.com/edgeimpulse/labeling-block-bounding-box-validation-gpt4o) | Custom AI labeling block that validates bounding boxes with GPT-4o and disables samples that fail your prompt |
| [labeling-block-existing-ei-project](https://github.com/edgeimpulse/labeling-block-existing-ei-project) | Custom AI labeling block that labels new images with the model from an existing Edge Impulse project |
| [labeling-block-images-gpt4o](https://github.com/edgeimpulse/labeling-block-images-gpt4o) | Custom AI labeling block that labels images for classification with GPT-4o |
| [labeling-block-zero-shot-object-detector-astra](https://github.com/edgeimpulse/labeling-block-zero-shot-object-detector-astra) | Custom AI labeling block that adds bounding boxes to images with GPT-6 Astra zero-shot object detection |
| [labeling-block-zero-shot-object-detector-owl-vit](https://github.com/edgeimpulse/labeling-block-zero-shot-object-detector-owl-vit) | Custom AI labeling block that adds bounding boxes to images with the OWL-ViT zero-shot object detector |

### Learning blocks

| Block | Description |
| --- | --- |
| [learning-block-autoencoder-ad](https://github.com/edgeimpulse/learning-block-autoencoder-ad) | Custom learning block that trains a 1D convolutional autoencoder for anomaly detection on raw time-series data |
| [learning-block-catboost](https://github.com/edgeimpulse/learning-block-catboost) | Custom learning block that trains CatBoost classification and regression models |
| [learning-block-efficientnet](https://github.com/edgeimpulse/learning-block-efficientnet) | Custom learning block that trains EfficientNet image classification models with transfer learning |
| [learning-block-keras](https://github.com/edgeimpulse/learning-block-keras) | Custom learning block that trains a small fully connected neural network in Keras |
| [learning-block-lgbm](https://github.com/edgeimpulse/learning-block-lgbm) | Custom learning block that trains LightGBM classification and regression models |
| [learning-block-mobilenet-ssd](https://github.com/edgeimpulse/learning-block-mobilenet-ssd) | Custom learning block that trains MobileNetV2 SSD FPN-Lite 320x320 object detection models |
| [learning-block-pytorch](https://github.com/edgeimpulse/learning-block-pytorch) | Custom learning block that trains a small fully connected neural network in PyTorch |
| [learning-block-rl-core](https://github.com/edgeimpulse/learning-block-rl-core) | Shared Python package that custom reinforcement learning blocks use to train robot policies in simulation |
| [learning-block-scikit](https://github.com/edgeimpulse/learning-block-scikit) | Custom learning block that trains a scikit-learn logistic regression model |
| [learning-block-sklearn-linear-models](https://github.com/edgeimpulse/learning-block-sklearn-linear-models) | Collection of custom learning blocks that train scikit-learn linear, logistic, and ridge regression and classification models |
| [learning-block-sklearn-random-forest](https://github.com/edgeimpulse/learning-block-sklearn-random-forest) | Custom learning block that trains scikit-learn random forest classification and regression models |
| [learning-block-svm](https://github.com/edgeimpulse/learning-block-svm) | Custom learning block that trains a scikit-learn support vector machine (SVM) classifier |
| [learning-block-tao-pyt](https://github.com/edgeimpulse/learning-block-tao-pyt) | Deprecated: Custom learning block for NVIDIA TAO PyTorch models |
| [learning-block-tao-tf1](https://github.com/edgeimpulse/learning-block-tao-tf1) | Deprecated: Custom learning block for NVIDIA TAO TensorFlow 1 models |
| [learning-block-xgboost](https://github.com/edgeimpulse/learning-block-xgboost) | Custom learning block that trains XGBoost classification and regression models |
| [learning-block-yolov5](https://github.com/edgeimpulse/learning-block-yolov5) | Custom learning block that trains Ultralytics YOLOv5 object detection models with transfer learning |
| [learning-block-yolov5-drpai](https://github.com/edgeimpulse/learning-block-yolov5-drpai) | Custom learning block that trains Ultralytics YOLOv5 object detection models for Renesas DRP-AI |

### Processing blocks

| Block | Description |
| --- | --- |
| [processing-block-c-cpp](https://github.com/edgeimpulse/processing-block-c-cpp) | Custom processing block written in C/C++ and called from Python with cppyy |
| [processing-block-cpp](https://github.com/edgeimpulse/processing-block-cpp) | Custom processing block written in C++ and exposed to Python with pybind11 |
| [processing-block-edge-detection](https://github.com/edgeimpulse/processing-block-edge-detection) | Custom processing block that extracts edge detection features from images |
| [processing-block-matlab](https://github.com/edgeimpulse/processing-block-matlab) | Custom processing block that runs MATLAB code through the MATLAB Engine for Python |
| [processing-block-octave](https://github.com/edgeimpulse/processing-block-octave) | Custom processing block that runs GNU Octave code through Oct2Py |
| [processing-block-posenet](https://github.com/edgeimpulse/processing-block-posenet) | Custom processing block that turns images into pose vectors with PoseNet |
| [processing-block-python](https://github.com/edgeimpulse/processing-block-python) | Custom processing block written in Python |
| [processing-block-spectral](https://github.com/edgeimpulse/processing-block-spectral) | Custom processing block that extracts spectral band features from time-series signals |

### Synthetic data blocks

| Block | Description |
| --- | --- |
| [synthetic-data-block-anglenorm](https://github.com/edgeimpulse/synthetic-data-block-anglenorm) | Custom synthetic data block that normalizes the camera angle of your images with Qwen-Image-Edit |
| [synthetic-data-block-astra](https://github.com/edgeimpulse/synthetic-data-block-astra) | Custom synthetic data block that generates images with GPT-6 Astra and GPT Image 2.5 |
| [synthetic-data-block-dall-e](https://github.com/edgeimpulse/synthetic-data-block-dall-e) | Custom synthetic data block that generates images with DALL-E 3 |
| [synthetic-data-block-flux-pro](https://github.com/edgeimpulse/synthetic-data-block-flux-pro) | Custom synthetic data block that generates images with Flux-pro through Replicate |
| [synthetic-data-block-mix-audio-noise-snr](https://github.com/edgeimpulse/synthetic-data-block-mix-audio-noise-snr) | Custom synthetic data block that mixes noise into audio files at target signal-to-noise ratios |
| [synthetic-data-block-whisper-keywords](https://github.com/edgeimpulse/synthetic-data-block-whisper-keywords) | Custom synthetic data block that generates keyword voice samples with OpenAI text-to-speech |

### Transformation blocks

| Block | Description |
| --- | --- |
| [transformation-block-image-resize](https://github.com/edgeimpulse/transformation-block-image-resize) | Custom transformation block that resizes every image in a project using the edge_impulse_linux methods |
| [transformation-block-mix-audio-noise-background](https://github.com/edgeimpulse/transformation-block-mix-audio-noise-background) | Custom transformation block that mixes random background noise into audio files |
| [transformation-block-python](https://github.com/edgeimpulse/transformation-block-python) | Custom transformation block written in Python |
| [transformation-block-text-to-speech](https://github.com/edgeimpulse/transformation-block-text-to-speech) | Custom transformation block that generates keyword audio samples with Google Cloud Text-to-Speech |
