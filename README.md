## UAV_GridMM

This repository is a lightweight, Git-friendly discrete-environment VLN fork derived from **[GridMM: Grid Memory Map for Vision-and-Language Navigation](https://arxiv.org/abs/2307.12907)**.

It currently focuses on the discrete VLN pipeline and keeps the main code needed for:

- `R2R`
- `REVERIE`
- `SOON`
- `RXR`

The repository mainly includes:

- `map_nav_src/` for navigation training and evaluation
- `pretrain_src/` for pretraining
- `preprocess/` for feature and metadata preprocessing

To keep the repository suitable for Git hosting, large datasets, pretrained weights, logs, and other bulky assets are not included in version control.

![image](https://github.com/MrZihan/GridMM/blob/main/demo.gif)

## Origin

The original GridMM paper and implementation were proposed by:

`Zihan Wang, Xiangyang Li, Jiahao Yang, Yeqi Liu and Shuqiang Jiang`

If you use the GridMM method in research, please cite the original paper.

## Requirements

1. Install Matterport3D Simulator for discrete-environment tasks such as `R2R`, `REVERIE`, and `SOON` by following the instructions from [Matterport3DSimulator](https://github.com/peteanderson80/Matterport3DSimulator).

```bash
export PYTHONPATH=Matterport3DSimulator/build:$PYTHONPATH
```

2. Install Python dependencies:

```bash
conda create --name gridmm python=3.8.0
conda activate gridmm
pip install -r requirements.txt
```

3. Prepare the required annotations, features, pretrained weights, and simulator assets separately. This repository does not bundle datasets.

## Pretraining

```bash
cd pretrain_src
bash run_r2r.sh
```

You can switch to other task scripts such as `run_reverie.sh`, `run_soon.sh`, or `run_rxr.sh` as needed.

## Fine-tuning and Evaluation

```bash
cd map_nav_src
bash scripts/run_r2r.sh
```

You can similarly use:

- `scripts/run_reverie.sh`
- `scripts/run_soon.sh`
- `scripts/run_rxr.sh`

## Notes

- This repository is organized around the discrete VLN workflow.
- Continuous-environment code such as `VLN_CE` is intentionally not included in this copy.
- If you need to run experiments locally, make sure your dataset and feature paths are prepared outside the Git repository.

## Citation

```bibtex
@inproceedings{wang2023gridmm,
  title={Gridmm: Grid memory map for vision-and-language navigation},
  author={Wang, Zihan and Li, Xiangyang and Yang, Jiahao and Liu, Yeqi and Jiang, Shuqiang},
  booktitle={Proceedings of the IEEE/CVF International Conference on Computer Vision},
  pages={15625--15636},
  year={2023}
}
```

## Acknowledgments

This codebase is derived from the original GridMM project and builds on prior open-source VLN efforts, especially [VLN-DUET](https://github.com/cshizhe/VLN-DUET).
