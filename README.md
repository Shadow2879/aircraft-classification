# Fine tunes a CNN model on the aircraft dataset

The model is able to natively ingest images of various sizes.
After the training of the model, it starts a gradio server which can then be used to test the goodness of the model.

#### Getting Started

You can get started with the repo by running pip install -e .

This project uses pytorch for downloading the model and the dataset, lightning for augmeting the training, gradio for the webserver and mlflow for storing the run details
