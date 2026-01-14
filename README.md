# Neural Network Visualizer

<img width="2879" height="1535" alt="image" src="https://github.com/user-attachments/assets/23a9e440-4178-4a0e-8f0f-9a45cae187d5" />


Interactive web visualisation for a compact multi-layer perceptron trained on the MNIST handwritten digit dataset.



## File Directory

- `index.html` / `assets/` – Static Three.js visualiser and UI assets.
- `exports/mlp_weights.json` – Default weights with timeline snapshots (generated from the latest training run).
- `training/mlp_train.py` – PyTorch helper to train the MLP (with Apple Metal acceleration when available) and export weights for the front-end.

## Start

1. **Install Python dependencies** (if want to train new model):

   ```bash
   python3 -m pip install torch torchvision
   ```

2. **Launch a static file server** from the repository root:

   ```bash
   python3 -m http.server 8000
   ```

3. Open `http://localhost:8000` in your browser. Draw on the 28×28 grid.

## Training & Exporting Your Own Model
Run 
`training/mlp_train.py` trains a small MLP on MNIST and writes a JSON export the front-end consumes. Metal (MPS) is used automatically when available on Apple Silicon; otherwise the script falls back to CUDA or CPU.

Typical usage:

```bash
python training/mlp_train.py --epochs 10 --hidden-dims 256 128 --batch-size 512 --export-path exports/my_custom_model.json
```
This command will train a network with two hidden layers of 256 and 128 neurons for 10 epochs, using a batch size of 512. The final model will be saved in exports/my_custom_model.json.

Key options:

- `--hidden-dims`: Defines the size and number of hidden layers. For example, to create a network with three hidden layers of 100, 50, and 20 neurons respectively, you would use --hidden-dims 100 50 20.
- `--epochs`: Sets the number of times the training will go through the entire dataset. For example, --epochs 10.
- `--batch-size`: The number of training samples used in one iteration. For example, --batch-size 256.
- `--device`: Force `mps`, `cuda`, or `cpu`. By default the script picks the best available backend.
- '--export-path': Specifies where to save the trained model. For example, --export-path exports/my_model.json.

Use Your Trained Model

After the training is complete, you need to tell the visualization to load your new model.
Open the assets/main.js file.
Find the VISUALIZER_CONFIG object at the top of the file.
Change the weightUrl property to the path of your new model file.
For example, if you exported your model to exports/my_custom_model.json, you would change the code to:

```bash
const VISUALIZER_CONFIG = {
  weightUrl: "./exports/my_custom_model.json",
  maxConnectionsPerNeuron: 24,
  // ... other settings
```
