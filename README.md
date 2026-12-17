<p align="center"><img src="assets/banner.svg" width="100%" alt="PyTorch Projects: From tensors and autograd to neural style transfer"></p>

My notes from learning PyTorch, kept as runnable notebooks. They go from the basics of tensors and automatic gradients up to painting one photo in the style of another.

### Learning path

```mermaid
flowchart LR
    A["Tensors<br/>NumPy bridge, GPU"] --> B["Autograd<br/>how gradients<br/>are recorded"]
    B --> C["torch.nn<br/>LeNet, loss,<br/>optimiser"]
    C --> D["CIFAR-10<br/>classifier"]
    D --> E(["Style transfer<br/>VGG features +<br/>Gram matrices"])
    D --> F(["U-Net<br/>segmentation"])
```

| Notebook | What it covers |
|---|---|
| [`Pytorch_2.ipynb`](Pytorch_2.ipynb) | Tensors, operations, moving between NumPy and CUDA |
| [`Pytorch_Basic.ipynb`](Pytorch_Basic.ipynb) | Autograd and loading images with torchvision |
| [`neural_networks.ipynb`](neural_networks.ipynb) | Building LeNet with `torch.nn`, loss, backprop and an optimiser |
| [`Style_Transfer.ipynb`](Style_Transfer.ipynb) | Gatys-style transfer: content from one image, style from another, using VGG features |
| [`U-net.py`](U-net.py) | A U-Net encoder-decoder for segmentation |
| [`Resources.md`](Resources.md) | Tutorials I found useful |

### How style transfer works

The picture is optimised directly. Its **content** should match the deep VGG features of the photo; its **style** should match the Gram matrices (correlations between feature channels) of the painting:

$$\mathcal{L} = \alpha\,\mathcal{L}_{content} + \beta\,\mathcal{L}_{style}, \qquad G^l_{ij} = \sum_k F^l_{ik}F^l_{jk}$$

### Run it

Each notebook opens in Google Colab from its "View in Colaboratory" link, or locally:

```bash
pip install torch torchvision matplotlib pillow jupyter
jupyter notebook
```

---

<sub>By <a href="https://github.com/sharathsrini">Sharath Srinivasan</a> · more work at <a href="https://sharathsrini.github.io">sharathsrini.github.io</a></sub>
